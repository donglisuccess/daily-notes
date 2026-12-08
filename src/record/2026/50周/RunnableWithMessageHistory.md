## 一、RunableWithMessageHistory
```py
import os

from dotenv import load_dotenv
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables.history import RunnableWithMessageHistory
from langchain_core.chat_history import InMemoryChatMessageHistory, BaseChatMessageHistory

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

# 3、链
chain =  template | llm | StrOutputParser()

store = {}

def get_by_session_id(session_id: str)-> BaseChatMessageHistory:
    if session_id not in store:
        store[session_id] = InMemoryChatMessageHistory()
    return store[session_id]

# 4、
chain_with_history = RunnableWithMessageHistory(
    chain,
    get_by_session_id,
    input_messages_key="query",
    history_messages_key="history"
)

while True:
    user_input = input("👨: ")
    response = chain_with_history.stream(
        {"query": user_input}, config={"session_id": "dongli"})
    ai_output = ""
    print("🤖: ", flush=True, end="")
    for chunk in response:
        if chunk:
            print(chunk, flush=True, end="")
            ai_output = ai_output + chunk
    print("\n")
```
参考源码中给的示例：
```py
            from typing import Optional

            from langchain_community.chat_models import ChatAnthropic
            from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
            from langchain_core.runnables.history import RunnableWithMessageHistory


            prompt = ChatPromptTemplate.from_messages([
                ("system", "You're an assistant who's good at {ability}"),
                MessagesPlaceholder(variable_name="history"),
                ("human", "{question}"),
            ])

            chain = prompt | ChatAnthropic(model="claude-2")

            chain_with_history = RunnableWithMessageHistory(
                chain,
                # Uses the get_by_session_id function defined in the example
                # above.
                get_by_session_id,
                input_messages_key="question",
                history_messages_key="history",
            )

            print(chain_with_history.invoke(  # noqa: T201
                {"ability": "math", "question": "What does cosine mean?"},
                config={"configurable": {"session_id": "foo"}}
            ))

            # Uses the store defined in the example above.
            print(store)  # noqa: T201

            print(chain_with_history.invoke(  # noqa: T201
                {"ability": "math", "question": "What's its inverse"},
                config={"configurable": {"session_id": "foo"}}
            ))

            print(store)  # noqa: T201

```
