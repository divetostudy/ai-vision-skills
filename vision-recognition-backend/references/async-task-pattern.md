# 异步批量任务编排模式

本文展开 SKILL.md「异步批量任务编排」的完整模式，附最小可运行 Java 骨架。

## 1. 并发限流（Semaphore）

用信号量控制「同时调模型 API」的数量，避免打爆配额：

```java
private final Semaphore semaphore = new Semaphore(concurrencyLimit); // 例如 5

boolean acquired = false;
try {
    semaphore.acquire();          // 拿不到就排队等
    acquired = true;
    callModel(image);             // 耗许可证的关键段
} finally {
    if (acquired) semaphore.release();   // 只在拿到时才释放
}
```

**要点**：用 `acquired` 标志位保证「拿到才释放」，避免 `acquire` 抛 `InterruptedException` 时误释放，导致 permit 超发。

## 2. 重试退避（区分普通失败与限流）

```java
for (int attempt = 1; attempt <= MAX_ATTEMPTS; attempt++) {
    try {
        return callModel(image);
    } catch (Exception e) {
        long delay = isRateLimit(e) ? 35_000L : 1_500L * attempt;
        if (attempt == MAX_ATTEMPTS) throw e;
        Thread.sleep(delay);
    }
}
```

判定限流：异常类名含 `TooManyRequests` / `CallNotPermittedException`，或消息含 `429` / `CircuitBreaker ... is OPEN`。
模型客户端层可叠加 Resilience4j `@Retry(name="modelApi")` 做接口级重试。

## 3. 熔断（Resilience4j CircuitBreaker）

用 `@CircuitBreaker(name="modelApi")` 注解包裹模型调用，连续失败达阈值后电路 OPEN，后续请求快速失败而非堆积；定时半开探测恢复。配合 Bucket4j 做接口级限流。

## 4. 协作式取消

取消必须是「协作式」——线程不能被强杀，而是主动检查：

```java
// 取消时：置标志 + 中断线程
context.cancelled.set(true);
future.cancel(true);

// 处理流程在每个关键步骤前检查
private void ensureActive(UUID taskId) {
    if (Thread.currentThread().isInterrupted())      throw new CancellationException();
    if (context.cancelled.get())                     throw new CancellationException();
    // 还要查库，防止跨进程 / 重启后取消丢失
    if ("cancelled".equals(task.status))             throw new CancellationException();
}
```

已取消的任务：抛 `CancellationException`，标记该记录为 `cancelled`，**跳过落库**。

## 5. 重启恢复（僵尸任务）

进程重启后，之前 `processing` 的任务会永远卡住。启动时扫描：

```java
@PostConstruct
void recover() {
    var zombies = taskRepo.findZombieTasks(now().minusMinutes(ZOMBIE_MINUTES));
    zombies.forEach(t -> { t.setStatus("failed"); t.setError("服务重启超时"); taskRepo.save(t); });
}
```

`findZombieTasks` 查 `status = processing AND updatedAt < 阈值`。

## 6. 进度与成功率判定

每处理完一张（成功或失败）更新 Task 进度：`progress = (processed + failed) / total`。
全部完成时按成功率判定：`successRate >= 阈值 ? completed : failed`。
被取消则直接 `cancelled`。

## 完整骨架（精简）

```java
@Async("taskExecutor")
public CompletableFuture<Void> processTask(UUID taskId, List<Img> images) {
    markProcessing(taskId);
    var processed = new AtomicInteger(); var failed = new AtomicInteger();
    var ctx = new Context(); executions.put(taskId, ctx);
    try {
        for (Img img : images) {
            ctx.futures.add(executor.submit(() -> {
                boolean acquired = false;
                try {
                    ensureActive(taskId);
                    semaphore.acquire(); acquired = true;
                    ensureActive(taskId);
                    recognizeOne(img);              // 两阶段识别
                    processed.incrementAndGet();
                } catch (CancellationException e) { markCancelled(img); /* 不落库 */ }
                catch (Exception e) { failed.incrementAndGet(); saveFailed(img, e); }
                finally { if (acquired) semaphore.release(); updateProgress(taskId, ...); }
            }));
        }
        ctx.futures.forEach(Future::get);           // 等全部完成
    } finally {
        finalizeTask(taskId, total, processed.get(), failed.get(), ctx.cancelled.get());
        executions.remove(taskId);
    }
    return CompletableFuture.completedFuture(null);
}
```

## 常见坑

- ❌ `finally` 里无条件 `release()` → permit 超发（acquire 失败也释放）。
- ❌ 只检查内存标志位、不查库 → 重启后取消状态丢失。
- ❌ 重试用统一退避 → 限流时退避太短，反复撞 429。
- ❌ 一张图异常未捕获 → 整批任务中断。
