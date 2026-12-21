## 一、用途
`runnable`组件如果存在运行报错时，如果存在重试机制，这个重试机制的次数由开发者自己定，这样才是`with_retry`组件的实现。

## 二、案例
```py
from langchain_core.runnables import RunnableLambda

counter = -1

def func(x):
    global counter
    counter += 1
    print(f"当前的counter的值为：{counter}")
    return x / counter

chain = RunnableLambda(func=func)

chain.invoke(2)
```
如上所示这样执行就会报错，因为counter在执行过程中会为`0`。此时就可以使用`with_retry`进行重试机制处理。

**解决方案**
```py
from langchain_core.runnables import RunnableLambda

counter = -1

def func(x):
    global counter
    counter += 1
    print(f"当前的counter的值为：{counter}")
    return x / counter

chain = RunnableLambda(func=func).with_retry(
    stop_after_attempt=3,  # 放弃前最多尝试的次数。
    wait_exponential_jitter=True, # 是否在重试间隔中添加抖动。
)

chain.invoke(2)
```
