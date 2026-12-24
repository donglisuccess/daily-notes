## 一、原来逻辑
原来存在`memory`组件是融合在链结构中的，现在实现`runnable`记忆自动管理，可以将`memory`单独抽离出来。
**实现的思想是：**
- 在`chain`调用`invoke`、`stream`时可以对齐配置`config`，将`memory`通过配置传递过去，这样就可以在`RunnableLambda`中获取我们通过`invoke`、`stream`传递过去的`config`。
- 保存用户消息和`AI`消息可以通过对链的`with_listener`进行监听，拿到`on_end`回调函数，将`inputs`和`outputs`消息保存到`memory`中。

## 二、完整的代码逻辑实现
```py
"""
基于runnable实现记忆自动管理
"""
import os
from operator import itemgetter
from dotenv import load_dotenv
from langchain_core.memory import BaseMemory
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain_core.output_parsers import StrOutputParser
from langchain.memory import ConversationBufferMemory
from langchain_core.runnables import RunnablePassthrough,RunnableLambda, RunnableConfig
from typing import Dict, Any
from langchain_core.tracers.schemas import Run

load_dotenv()

# new 加载历史消息
def load_memory_variables(input: Dict[str, Any], config: RunnableConfig) -> Dict[str, Any]:
    """加载记忆变量信息"""
    # 1、从config中获取configurable
    configurable = config.get("configurable", {})
    configurable_memory = configurable.get("memory", None)
    if configurable_memory is not None and isinstance(configurable_memory, BaseMemory):
        return configurable_memory.load_memory_variables(input)
    return {"history": []}

# new 保存消息
def save_context(runobj: Run, config: RunnableConfig):
    # 1、从config中获取configurable
    configurable = config.get("configurable", {})
    configurable_memory = configurable.get("memory", None)
    if configurable_memory is not None and isinstance(configurable_memory, BaseMemory):
        memory.save_context(inputs={"user_input": runobj.inputs.get("query")}, outputs={"ai_output": runobj.outputs.get("output")})

# 1、模板
template = ChatPromptTemplate([
    ("system", "你是一个AI助手，可以回答用户一些问题。"),
    MessagesPlaceholder("history"),
    ("human", "{query}")
])
# 2、模型
llm = ChatOpenAI(
    openai_api_base=os.getenv("DEEPSEEK_BASE_URL"),
    openai_api_key=os.getenv("DEEPSEEK_API_KEY"),
    model="deepseek-flash"
)
# 3、记忆
memory = ConversationBufferMemory(input_key="user_input", output_key="ai_output", return_messages=True)

# 4、链
chain =  (RunnablePassthrough.assign(
    history=RunnableLambda(load_memory_variables) | itemgetter("history")
) | template | llm | StrOutputParser()).with_listeners(on_end=save_context)

while True:
    user_input = input("👨: ")
    response = chain.stream({"query": user_input},
                            config={"configurable": {"memory": memory}})
    ai_output = ""
    print("🤖: ", flush=True, end="")
    for chunk in response:
        if chunk:
            print(chunk, flush=True, end="")
            ai_output = ai_output + chunk
    print("\n")
```