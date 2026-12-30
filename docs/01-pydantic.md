# 01 · 用 Pydantic 检查带引用的回答

学生登记表上写着“年龄”，填表人可能写 `"18"`、`-1` 或留空。普通 Python 函数参数上的 `age: int` 主要给人和类型检查器看。继承 `BaseModel` 后，Pydantic 会在创建模型时按字段定义解析并检查输入。`Field` 为单个字段补充规则。

| 表达式 | 实际含义 |
| --- | --- |
| `age: int = Field(ge=0, le=150)` | 必填，包含两个边界。`gt` 和 `lt` 排除边界 |
| `age: int = Field(default=18, strict=True)` | 缺省取 18，传入字符串 `"18"` 会被拒绝 |
| `note: str \| None` | Pydantic v2 中必须提供，可显式传 `None`。加上 `= None` 才能省略 |
| `courses: list[str] = Field(default_factory=list)` | 缺省时调用 `list()`，每位学生得到自己的列表 |
| `name: str = Field(description="姓名", min_length=1)` | 描述供文档和模型参考，长度约束负责拒绝空串 |

## 从一行数据到嵌套模型

沿用课件中的 `AnswerInfo.reference`。一个回答可以引用多篇网页，所以字段类型为 `list[Reference]`。这里把原例的普通字符串网址加强为 `HttpUrl`，以便演示格式错误。

```python
from pydantic import BaseModel, Field, HttpUrl, ValidationError

class Reference(BaseModel):
    title: str = Field(min_length=1, description="引用网页的标题")
    url: HttpUrl

class AnswerInfo(BaseModel):
    answer: str = Field(min_length=1, description="给学生的最终回答")
    reference: list[Reference] = Field(min_length=1)

source = {"title": "Python 文档", "url": "https://docs.python.org/3/"}
data = {"answer": "使用 asyncio。", "reference": [source]}
result = AnswerInfo.model_validate(data)
assert result.reference[0].title == "Python 文档"
print(result.model_dump(mode="json"))
assert AnswerInfo.model_validate_json(result.model_dump_json()) == result
assert "reference" in AnswerInfo.model_json_schema()["required"]

try:
    AnswerInfo.model_validate({
        **data, "reference": [source, {"title": "第二篇", "url": "无效地址"}]
    })
except ValidationError as exc:
    path = exc.errors()[0]["loc"]
    print(path)
    assert path == ("reference", 1, "url")
else:
    raise AssertionError("错误网址未被拦截")
```

第二次输出的 `1` 是列表下标，定位到第二条引用。沿着这个路径就能在界面上标出需要修改的输入框。

## 结构化输出的边界

`model_json_schema()` 描述期望的结构，`model_dump()` 导出实例数据，`model_dump_json()` 生成 JSON 文本。支持结构化输出的聊天模型可以用 `llm.with_structured_output(AnswerInfo)` 构建调用对象，再执行 `await structured.ainvoke(question)`，其中 `structured` 指前一步返回的对象。具体支持取决于模型集成。

**自测**　能通过模型校验的引用一定真实吗？不能。`HttpUrl` 检查格式，不能确认网址可达、内容可信或支持结论。检索问答系统还应比对实际检索结果，并核对证据。

[返回目录](../README.md)
