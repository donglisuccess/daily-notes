## 一、文档地址
https://reference.langchain.com/python/langchain-classic/memory/buffer/ConversationBufferMemory
`ConversationBufferMemory` 早就已经废弃了，但是为啥要学习呢？
- 可以通过学习`ConversationBufferMemory` 让自己对于 `python`代码更了解。
- 可以对`langchain`的记忆组件原来更加了解。

## 二、ConversationBufferMemory实现案例
```py
import os
from operator import itemgetter

from dotenv import load_dotenv
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain_core.output_parsers import StrOutputParser
from langchain.memory import ConversationBufferMemory
from langchain_core.runnables import RunnablePassthrough,RunnableLambda


load_dotenv()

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
chain =  RunnablePassthrough.assign(
    history=RunnableLambda(memory.load_memory_variables) | itemgetter("history")
) | template | llm | StrOutputParser()

while True:
    user_input = input("👨: ")
    response = chain.stream({"query": user_input})
    ai_output = ""
    print("🤖: ", flush=True, end="")
    for chunk in response:
        if chunk:
            print(chunk, flush=True, end="")
            ai_output = ai_output + chunk
    memory.save_context(inputs={"user_input": user_input}, outputs={"ai_output": ai_output})
    print("\n")
```
代码解析：
**RunnablePassthrough.assign：** 将调用`stream`传入的参数增加一个`history`属性。
**RunnableLambda：** 主要作用就是将包裹的内容转化为`runnable`对象。
**itemgetter：** 可以从字典中获取属性值。
**return_messages：** 表示是否返回消息列表。

## 三、源码
```py
from typing import Any, Dict, List, Optional

from langchain_core.messages import BaseMessage, get_buffer_string
from langchain_core.pydantic_v1 import root_validator

from langchain.memory.chat_memory import BaseChatMemory, BaseMemory
from langchain.memory.utils import get_prompt_input_key


class ConversationBufferMemory(BaseChatMemory):
    """Buffer for storing conversation memory."""

    human_prefix: str = "Human"
    ai_prefix: str = "AI"
    memory_key: str = "history"  #: :meta private:

    @property
    def buffer(self) -> Any:
        """String buffer of memory."""
        return self.buffer_as_messages if self.return_messages else self.buffer_as_str

    async def abuffer(self) -> Any:
        """String buffer of memory."""
        return (
            await self.abuffer_as_messages()
            if self.return_messages
            else await self.abuffer_as_str()
        )

    def _buffer_as_str(self, messages: List[BaseMessage]) -> str:
        return get_buffer_string(
            messages,
            human_prefix=self.human_prefix,
            ai_prefix=self.ai_prefix,
        )

    @property
    def buffer_as_str(self) -> str:
        """Exposes the buffer as a string in case return_messages is True."""
        return self._buffer_as_str(self.chat_memory.messages)

    async def abuffer_as_str(self) -> str:
        """Exposes the buffer as a string in case return_messages is True."""
        messages = await self.chat_memory.aget_messages()
        return self._buffer_as_str(messages)

    @property
    def buffer_as_messages(self) -> List[BaseMessage]:
        """Exposes the buffer as a list of messages in case return_messages is False."""
        return self.chat_memory.messages

    async def abuffer_as_messages(self) -> List[BaseMessage]:
        """Exposes the buffer as a list of messages in case return_messages is False."""
        return await self.chat_memory.aget_messages()

    @property
    def memory_variables(self) -> List[str]:
        """Will always return list of memory variables.

        :meta private:
        """
        return [self.memory_key]

    def load_memory_variables(self, inputs: Dict[str, Any]) -> Dict[str, Any]:
        """Return history buffer."""
        return {self.memory_key: self.buffer}

    async def aload_memory_variables(self, inputs: Dict[str, Any]) -> Dict[str, Any]:
        """Return key-value pairs given the text input to the chain."""
        buffer = await self.abuffer()
        return {self.memory_key: buffer}
```
上述为源码：
- 存在三个属性：`human_prefix`（表示人类会话前缀，用来拼接字符串的）、`ai_prefix`（表示ai会话前缀，用来拼接字符串的）、`memory_key`（表示历史消息返回的字符串，一般为history）。
- `buffer方法：`根据`return_messages`为True/False来判断返回字符串还是消息列表。
- `memory_variables方法：` 返回历史消息变量。
- `load_memory_variables方法：`返回一个字典，值为消息内容。
