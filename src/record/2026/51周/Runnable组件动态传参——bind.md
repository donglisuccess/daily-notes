## 一、场景分析
思考下：之前遇到一种场景。之前在做`langchain`缓冲记忆的时候，在链式结构中，如果一些参数缺失，可以通过
```py
chain =  RunnablePassthrough.assign(
    history=RunnableLambda(memory.load_memory_variables) | itemgetter("history")
) | template | llm | StrOutputParser()
```
将数据传入，但是如果想要针对于`Runnable`对象传入其内置的一些方法，`RunnablePassthrogh.assign`就不行了，此时就需要使用`bind`来对
`runnable`对象所需要的传参进行动态传入。

## 二、案例一：llm 
```py
import os
from langchain_core.prompts import PromptTemplate
from dotenv import load_dotenv
from langchain_openai import ChatOpenAI
from langchain_core.output_parsers import StrOutputParser

load_dotenv()

# 1、提示词
template = PromptTemplate.from_template("{query}")

# 2、llm模型
llm = ChatOpenAI(
    openai_api_key=os.getenv("DEEPSEEK_API_KEY"),
    openai_api_base=os.getenv("DEEPSEEK_BASE_URL")
)

# 3、链
chain = template | llm.bind(model="deepseek-flash", extra_body={"max_tokens": 20}) | StrOutputParser()
chain2 = template | llm.bind(model="deepseek-v4-pro") | StrOutputParser()

resp = chain.invoke({"query": "你是什么模型？"})

resp2 = chain2.invoke({"query": "你是什么模型？"})

print(resp)

print("=======")

print(resp2)
```

