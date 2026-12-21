## 一、用途
针对于`runnable`生命周期进行监听，`with_listeners`中待传递三个参数`on_start`、`on_end`、`on_error`这个三个回调方法分别表示`runnable`组件运行的不同阶段。

## 二、使用案例：
```py
import os
from langchain_core.prompts import PromptTemplate
from dotenv import load_dotenv
from langchain_openai import ChatOpenAI
from langchain_core.output_parsers import StrOutputParser
from langchain_core.tracers.schemas import Run
from langchain_core.runnables import RunnableConfig


load_dotenv()

def on_start(runobj: Run, config: RunnableConfig):
    print("on_start：")
    print("runobj：", runobj)
    print("config：", config)
    return

def on_end(runobj: Run, config: RunnableConfig):
    print("on_end：")
    print("runobj：", runobj)
    print("config：", config)
    return

def on_error(runobj: Run, config: RunnableConfig):
    print("on_error：")
    print("runobj：", runobj)
    print("config：", config)
    return

# 1、提示词
template = PromptTemplate.from_template("你是AI助手，帮我回答如下内容：{query}")

# 2、llm模型
llm = ChatOpenAI(
    openai_api_key=os.getenv("DEEPSEEK_API_KEY"),
    openai_api_base=os.getenv("DEEPSEEK_BASE_URL"),
    model="deepseek-v4-pro"
).with_listeners(
    on_start=on_start,
    on_end=on_end,
    on_error=on_error
)

# 3、链
chain = template | llm | StrOutputParser()

resp = chain.invoke({"query": "你是什么模型？"})

print(resp)
```
打印结果：
```py
on_start：
runobj： id=UUID('01a297ca-aaab-7620-8399-851993e7cc2d') name='ChatOpenAI' start_time=datetime.datetime(2026, 12, 21, 8, 49, 31, 307473, tzinfo=datetime.timezone.utc) run_type='chat_model' end_time=None extra={'invocation_params': {'model': 'deepseek-v4-pro', 'model_name': 'deepseek-v4-pro', 'stream': False, '_type': 'openai-chat', 'stop': None}, 'options': {'stop': None}, 'batch_size': 1, 'metadata': {'ls_provider': 'openai', 'ls_model_name': 'deepseek-v4-pro', 'ls_model_type': 'chat', 'ls_temperature': None, 'ls_integration': 'langchain_chat_model', 'lc_versions': {'langchain-core': '1.7.6', 'langchain': '1.4.6', 'langchain-openai': '1.7.4'}}} error=None serialized={'lc': 1, 'type': 'constructor', 'id': ['langchain', 'chat_models', 'openai', 'ChatOpenAI'], 'kwargs': {'model_name': 'deepseek-v4-pro', 'openai_api_key': {'lc': 1, 'type': 'secret', 'id': ['OPENAI_API_KEY']}, 'openai_api_base': 'https://api.deepseek.com'}, 'name': 'ChatOpenAI'} events=[{'name': 'start', 'time': datetime.datetime(2026, 12, 21, 8, 49, 31, 307473, tzinfo=datetime.timezone.utc)}] inputs={'messages': [[{'lc': 1, 'type': 'constructor', 'id': ['langchain', 'schema', 'messages', 'HumanMessage'], 'kwargs': {'content': '你是AI助手，帮我回答如下内容：你是什么模型？', 'type': 'human'}}]]} outputs={} reference_example_id=None parent_run_id=None tags=['seq:step:2'] attachments={} parent_run=None parent_dotted_order=None child_runs=[] session_name=None session_id=None address={'kind': 'AGENT', 'id': 'llmopsdev', 'environment': 'PRODUCTION'} ls_client=None dotted_order='20261221T084931307473Z01a297ca-aaab-7620-8399-851993e7cc2d' trace_id=UUID('01a297ca-aaab-7620-8399-851993e7cc2d') dangerously_allow_filesystem=False replicas=[]
config： {'tags': [], 'metadata': {}, 'callbacks': <langchain_core.callbacks.manager.CallbackManager object at 0x0000021B99E64050>, 'configurable': {}}

我是 DeepSeek 最新版模型，由深度求索公司开发。
```