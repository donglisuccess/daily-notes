## 一、实现接口
现在将`RunnableWithMessageHistory`和现有项目接口相结合，此时载体不能为内存，因为如果出现服务重启的情况时，就会出现历史消息丢失。
所以结合之前学习的`api`，使用`langchain-community` 中的`FileChatMessageHistory` 将消息数据保存在文件载体中。

## 二、代码
```py
    # 2、有历史记忆能力的接口
    def debug(self, app_id: UUID):
        print("app_id:", app_id)
        # 1 获取请求参数query
        req = CompletionsReq()
        if not req.validate():
            return valid_json(req.errors)
        query = request.json.get("question")
        # 1、创建提示词模板
        template = ChatPromptTemplate.from_messages([
            ("system", "你是一个AI助手,可以准确无误的回答用户提出的问题。"),
            MessagesPlaceholder("history"),
            ("human", "{query}")
        ])

        # 2、创建llm
        llm = ChatOpenAI(
            model="deepseek-flash",
            openai_api_key=os.getenv("DEEPSEEK_API_KEY"),
            openai_api_base=os.getenv("DEEPSEEK_BASE_URL")
        )

        # 3、创建链
        chain = template | llm | StrOutputParser()

        # 4、缓存
        store = {}

        def get_session_history(session_id: str) -> BaseChatMessageHistory:
            if session_id not in store:
                store[session_id] = FileChatMessageHistory(f"../storage/session/{session_id}.txt")
            return store[session_id]

        # 5、引用RunnableWithMessageHistory
        chain_with_memory = RunnableWithMessageHistory(
            chain,
            get_session_history,
            input_messages_key="query",
            history_messages_key="history"
        )
        resp = chain_with_memory.invoke({"query": query}, config={"session_id": app_id})
        return success_json({"content": resp})

```