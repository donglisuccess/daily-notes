## 一、用途
`configurable_alternatives`区别于`bind`和`configurable_fields`的区别是一个针对于`runnable`组件层面上的替换，一个是针对于`runnable`组件中的属性的替换。

## 二、案例
下面比如说，想要对`runnable`组件中的模型组件进行替换。
```py
import os

from langchain_core.prompts import PromptTemplate
from dotenv import load_dotenv
from langchain_openai import ChatOpenAI
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import ConfigurableField

load_dotenv()

# 1、提示词模板
template = PromptTemplate.from_template("你是AI助手，帮我回答如下内容：{query}")

# 2、llm模型
llm = ChatOpenAI(
    openai_api_key=os.getenv("DEEPSEEK_API_KEY"),
    openai_api_base=os.getenv("DEEPSEEK_BASE_URL"),
    model="deepseek-v4-pro"
).configurable_alternatives(
    ConfigurableField(id="llm"),
    default="deepseek",
    baiying=ChatOpenAI(
        openai_api_key=os.getenv("BAIYING_API_KEY"),
        openai_api_base=os.getenv("BAIYING_BASE_URL"),
        model="MiniMax/MiniMax-M2.7"
    )
)

# 3、链
chain = template | llm | StrOutputParser()

resp = chain.with_config(
    configurable={"llm": "baiying"}).invoke({"query": "你是什么模型？"})

print(resp)
```