# 06 · 用 DAG 调度 PDF 分析任务

如果标题只依赖摘要，为什么还要等关键词提取完成？先用图把真正的等待关系画出来。DAG 是有向无环图。这里节点代表任务，箭头 `A → B` 表示 B 必须等 A 成功。若 B 需要 A 的输出，就是数据依赖。若只要求审批通过后再执行，就是控制依赖。

```mermaid
flowchart LR
    A["A 提取文本 2 秒"] --> B["B 摘要 5 秒"]
    A --> C["C 关键词 3 秒"]
    A --> D["D 引用 4 秒"]
    B --> E["E 标题 2 秒"]
    C --> F["F 汇总 JSON 1 秒"]
    D --> F
    E --> F
```

图中有顺序、分叉和汇合。若根据文档类型决定是否 OCR，还会出现条件分支，要明确定义未选分支如何影响汇合。

## 手算关键路径

全部串行需要 `2 + 5 + 3 + 4 + 2 + 1 = 17` 秒。假设资源够用，忽略调度开销，每个节点最早完成时间等于前置节点完成时间的最大值加上自身耗时。

| 时刻 | 刚完成 | 新启动 |
| --- | --- | --- |
| 0 | 无 | A |
| 2 | A | B、C、D |
| 5 | C | 无 |
| 6 | D | 无 |
| 7 | B | E |
| 9 | E | F |
| 10 | F | 结束 |

最长路径 A → B → E → F 决定理论下限 10 秒。把 C 从 3 秒缩到 1 秒，F 仍要等 E。若 D 延长到 9 秒，D 在第 11 秒完成，总时间变为 12 秒。

## 从拓扑排序到动态调度

入度是指向节点的边数，出度是从节点出发的边数。Kahn 算法先选入度为零的节点，移除其出边并更新后继入度，重复直到没有可选节点。若还有节点未处理，就存在环。使用邻接表和队列时耗时为 `O(V + E)`，V 和 E 分别是节点数和边数。

拓扑排序只给出合法次序，可能有多种答案。动态调度还要跟踪任务何时完成。下面用 `graphlib` 管依赖，用事件循环执行已就绪任务。注意字典写的是“节点 → 前置节点集合”。

```python
import asyncio
from graphlib import TopologicalSorter

deps = {"A": set(), "B": {"A"}, "C": {"A"}, "D": {"A"},
        "E": {"B"}, "F": {"C", "D", "E"}}
seconds = dict(A=2, B=5, C=3, D=4, E=2, F=1)

async def execute(node, inputs):
    print("启动", node, "使用", sorted(inputs))
    await asyncio.sleep(seconds[node] / 100)
    return f"{node} 的结果"

async def run():
    graph = TopologicalSorter(deps)
    graph.prepare()
    running, results = {}, {}
    async with asyncio.TaskGroup() as group:
        while graph.is_active():
            for node in graph.get_ready():
                inputs = {p: results[p] for p in deps[node]}
                task = group.create_task(execute(node, inputs))
                running[task] = node
            finished, _ = await asyncio.wait(
                running, return_when=asyncio.FIRST_COMPLETED
            )
            for task in finished:
                node = running.pop(task)
                results[node] = task.result()
                graph.done(node)
    assert results["F"] == "F 的结果"
    return results

print(asyncio.run(run())["F"])
```

`prepare()` 检测环。`get_ready()` 取出新就绪的节点，`FIRST_COMPLETED` 让调度器在至少一项完成后重新判断。只有取到成功结果才调用 `done()`。普通任务异常会触发 `TaskGroup` 取消同组剩余任务并传播错误。示例只模拟耗时与数据传递，不解析真实 PDF。

**面试题**　为什么字典没有加锁？只有调度协程修改 `running` 和 `results`，工作协程只接收各自的输入。若改成多个任务共同修改共享状态，就要重新分析读写顺序。

**练习**　把 `deps["A"]` 改为 `{"F"}`，会在哪里失败？`prepare()` 抛出 `CycleError`，因为汇总要等文本，文本又要等汇总。再恢复依赖，把 D 改为 9 秒，观察 E 是否能在 D 结束前启动。

[返回目录](../README.md)
