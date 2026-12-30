# 05 · 最后一张票为什么卖给了两个人？

本章根据分享对话中的锁与异步语法问题补写。假设两位同学同时抢最后一张票。两人都查到余票为 1，接着等待确认，回来后都写入 0。最后库存看起来正常，成功订单却有两笔。

## 让错误稳定出现

```python
import asyncio

async def sell(use_lock):
    stock = 1
    lock = asyncio.Lock()

    async def reserve():
        nonlocal stock
        seen = stock
        if seen == 0:
            return False
        await asyncio.sleep(0)  # 故意在读和写之间让出执行权
        stock = seen - 1
        return True

    async def buy():
        if use_lock:
            async with lock:
                return await reserve()
        return await reserve()

    orders = await asyncio.gather(buy(), buy())
    return sum(orders), stock

async def main():
    unsafe, safe = await sell(False), await sell(True)
    print(unsafe, safe)
    assert unsafe == (2, 0)
    assert safe == (1, 0)

asyncio.run(main())
```

**临界区**是必须一起保护的“读取、判断、扣减”。只锁最后一行赋值，两人仍可能读到相同的旧值。把锁建在 `buy()` 内部也无效，因为每位顾客拿到了不同的锁。

`async with lock` 进入时等待获取锁，离开时释放锁，包括异常退出。等待的协程可以挂起，事件循环仍能执行别的任务。示例故意把等待放进临界区来展示竞态，生产中应尽量缩短持锁时间，避免持锁等待慢速外部服务。

## 根据问题选择工具

| 场景 | 工具 | 作用范围 |
| --- | --- | --- |
| 同一事件循环内一次只更新一份库存 | `asyncio.Lock()` | 共享这把锁的任务 |
| 最多同时发起 10 次请求 | `asyncio.Semaphore(10)` | 共享该信号量的请求，无法直接限制每分钟次数 |
| 等待配置加载完毕 | `asyncio.Event()` | 设置标志后唤醒等待者 |
| 生产速度超过消费速度 | `asyncio.Queue(maxsize=100)` | 队列满时挂起生产者，形成背压 |
| 多个服务进程扣减同一库存 | 数据库条件更新和事务 | 以受影响行数判断是否抢到票，配合订单唯一键处理重复提交 |

**面试题**　有 GIL 为什么还会超卖？这里一次只执行一个协程，但读写之间发生了切换，GIL 无法保证整个业务步骤的原子性。`asyncio.Lock` 也不负责跨线程或跨进程互斥。

**练习**　甲持有库存锁等订单锁，乙持有订单锁等库存锁，会怎样？双方都不能继续，形成死锁。让所有路径按相同顺序获取锁可以消除这种循环等待。超时可以暴露卡住的请求，仍需释放已获取的资源并处理业务回滚。

[返回目录](../README.md)
