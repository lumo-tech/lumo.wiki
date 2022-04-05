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



## Cookbooks
当你初步掌握后，你可以阅读 Cookbooks 来发现一些开发者在使用过程中总结出来的 lumo 的最佳食用指南。

 - [随机种子最好的设置时间](Cookbook/random_state.md)


## Api Document


## Contribution
欢迎任何 issue 和 pr


## !Lumo-Implemented Projects!

截至2022-04-04，我开发该库差不多快两年了，这份代码经历了三次大重构，最终我得到了一个相对比较满意的库，包含了几乎所有我觉得在深度学习实验中重要的模块。为了让尽可能的减少学习过程中的心智负担，我在使用过程中一直在试图寻找更简洁，更 pythonic 的方式，对同一个功能反复进行优化。

我目前的全部试验全部基于 lumo 实现，我会持续开源其中的部分代码，和该部分代码跑出来的一些实验结果。这些代码，可以看成是开发者本人对 lumo 和管理实验代码的最佳实践的探索，代码文件可以直接作为模板使用。

- [pytorch-lumo/image-classification](https://github.com/pytorch-lumo/image-classification), 复现的图像分类算法，包括有监督，半监督，自监督，视需求复现更多。

## Related Project

- [wandb](https://wandb.ai/): 在线记录实验数据的网站（Callback 集成）。
- [streamlit](https://streamlit.io/): 快速建立简单的网页应用。

在该项目中使用到的我的其他的开源项目：
- [dbrecord](https://github.com/sailist/dbrecord): 基于 sqlite 持久 Dict/List.
- [potion](https://github.com/sailist/potion): Python Notion api.