# lumo

`lumo` ，轻量、可扩展的 Pytorch 实验框架，帮你解决减少不必要的重复，减少人工智能中的”人工“。



## Install

```bash
pip install lumo
```

或手动安装最新版本（可能会有一些不稳定 bug，欢迎反馈）

```bash
pip install git+https://github.com/sailist/lumo
```

## Quick start

### 参数控制

```python

```

### 变量&日志记录

```pycon

```

### 训练

通过 Trainer 完成：

- 内置方法回调、变量记录、日志输出、模型存储、随机种子、实验管理等模块
- 集成 [huggingface/accelerate](https://github.com/huggingface/accelerate) ，随意切换单机 / 集群

[pytorch ImageNet example]() vs. [lumo ImageNet example]()

> 变量记录、日志输出、模型存储、随机种子、实验管理 等各模块均已解耦，可单独使用

### 通过流的方式搭建数据集

```python
from lumo import DatasetBuilder, DataModule, K


class Key(K):
    pass


ds = (
    DatasetBuilder())
```
