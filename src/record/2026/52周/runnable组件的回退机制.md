## 一、用途
试想下，如果在运行一个`runnable`组件时，不知道什么原因，导致的其运行失败了，此时重试大概率还是失败。如果存在回退机制进行兜底，就会增强代码的健壮性。

## 二、代码
```py
import os
from langchain_core.prompts import PromptTemplate
from dotenv import load_dotenv
from langchain_openai import ChatOpenAI
from langchain_core.output_parsers import StrOutputParser

load_dotenv()

# 1、提示词
template = PromptTemplate.from_template("你是AI助手，帮我回答如下内容：{query}")

# 2、llm模型
llm = ChatOpenAI(
    openai_api_key=os.getenv("DEEPSEEK_API_KEY"),
    openai_api_base=os.getenv("DEEPSEEK_BASE_URL"),
    model="deepseek-v4-pro"
).with_fallbacks([
    ChatOpenAI(
        openai_api_key=os.getenv("BAIYING_API_KEY"),
        openai_api_base=os.getenv("BAIYING_BASE_URL"),
        model="MiniMax/MiniMax-M2.7"
    )
])
# 3、链
chain = template | llm | StrOutputParser()

resp = chain.invoke({"query": "你是什么模型？"})

print(resp)
```
如果`deepseek`的`apikey`失效了，此时就可以走`with_fallbacks`方法中的备选方案。