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

## QuickStart

```python
from lumo import TrainerParams, Meter, DatasetBuilder
params = TrainerParams()  # A sub class of `omegaconf.DictConfig`
params.batch_size = 128
params.epoch = 10
params.from_args()

db = (
    DatasetBuilder()
    .add('xs',range(100), tra)
    .add('ys',range(100))
)

```

## More Examples

以下列举了 lumo 的核心模块使用的示例代码

- 超参数&指标控制
  - 参数控制
    - [多端读取配置（json/yaml/argv/hydra/dict）](https://github.com/sailist/lumo/blob/67cadd56e829bd3d28b7da4afdf10f9ec5457e71/examples/params/quick_start.py)
    - [约束参数域](https://github.com/sailist/lumo/blob/609ff44f8446ef020a7684565ff6a763462dd291/examples/params/constrain.py)
    - [参数类的继承](https://github.com/sailist/lumo/blob/609ff44f8446ef020a7684565ff6a763462dd291/examples/params/extends.py)
  - [实验指标记录](https://github.com/sailist/lumo/blob/74813088cf5de5105912bba97a784b89676c5b00/examples/meter/quick_start.py)
- 数据管理
  - [使用统一的数据流接口构建数据集](https://github.com/sailist/lumo/blob/67cadd56e829bd3d28b7da4afdf10f9ec5457e71/examples/data/quick_start.py)
  - [统一管理&懒加载 DataLoader (DataModule)](https://github.com/sailist/lumo/blob/092b1a3033d92e58ecde9e8596f1a7c4352220de/examples/data/datamodule.py)
  - 应对多数据源
    - [batch_size 相同(Nested DatasetBuilder)](https://github.com/sailist/lumo/blob/67cadd56e829bd3d28b7da4afdf10f9ec5457e71/examples/data/nest_datasets.py)
    - [batch_size 不同(DataLoaderSide)](https://github.com/sailist/lumo/blob/3dc3f48994218b278114d4eed670250a63439502/examples/data/dataloader_side.py)
  - [最好用的 collate_fn]()
- 实验管理
  - [目录分配、代码提交]()
- 训练生命周期管理
  - [基本使用](https://github.com/sailist/lumo/blob/609ff44f8446ef020a7684565ff6a763462dd291/examples/trainer/quick_start.py)
  - Callback 使用
  - 集成模块介绍
  - [Trainer 的多种打开方式]()
  - [0 改动单机多卡训练（with accelerate）]()



## Cookbooks
当你初步掌握后，你可以阅读 Cookbooks 来发现一些开发者在使用过程中总结出来的 lumo 的最佳食用指南。

 - [随机种子最好的设置时间](Cookbook/random_state.md)


## Api Document


## Contribution
Any issue and pr are welcome!


## !Lumo-Implemented Projects!

I've been working on this project by myself for two years. After three times of reconstrutions, this projects now has almost all modules I think is important as a pytorch experiment framework, and I try my best to keep this library easy to use during my development. 

Now all my experiments are based on `lumo` library, logging, save/load, analysis, etc., and I also open-sourceed some of this code, which including code of public papers I reimplemented.

- [image-classification](https://github.com/pytorch-lumo/image-classification), reimplemented cv algorithms, including supervised learning, semi-supervised learning, self-supervised learning, etc..
- 

## Related Project

- [wandb](https://wandb.ai/): machine learning platform for tracking experiments.
- [streamlit](https://streamlit.io/): fastest way to create simple web applications.

My other open-source library used in this repo:
- [dbrecord](https://github.com/sailist/dbrecord): A sqlite-based persistent dict/list.
- [potion](https://github.com/sailist/potion): A python wrapper of notion api.