## 一、类比
相比于`bind`来说，`configurable_fields`就是在运行时动态的修改`runnable`对象的参数。

## 二、实战
下面的实战例子以`llm`组件为例，在配置的时候设置模型为`deepseek-flash`，在执行的时候，将模型改为`deepseek-v4-pro`。
```py
import os
from langchain_core.prompts import PromptTemplate
from dotenv import load_dotenv
from langchain_openai import ChatOpenAI
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import ConfigurableField

load_dotenv()

# 1、提示词
template = PromptTemplate.from_template("你是一个AI助理，请回答用户问题：{query}")

# 2、大模型
llm = ChatOpenAI(
    openai_api_key=os.getenv("DEEPSEEK_API_KEY"),
    openai_api_base=os.getenv("DEEPSEEK_BASE_URL"),
    model="deepseek-v4-pro"
).configurable_fields(
    model_name=ConfigurableField(
        id="model",
        name="llm model",
        description="The model of llm"
    )
)

# 3、链
chain = template | llm | StrOutputParser()

resp = chain.invoke({"query": "你是什么模型？"},
                    config={"configurable": {"model": "deepseek-flash"}})

print(resp)
```
如上代码所示，在运行时修改了模型配置，将`deepseek-v4-pro`改为了`deepseek-flash`。