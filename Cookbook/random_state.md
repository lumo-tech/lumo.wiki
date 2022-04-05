# 随机种子最好的设置时间

设置随机种子的用途有两个：

- 控制模型初始化参数
- 控制数据读取顺序

所以随机种子应该设置在上述两个流程之前。

Trainer 的生命周期中， 模型初始化在前，数据集（懒）加载在后，因此合理的设置方式是在模型初始化之前设置随机种子。

Trainer 中内置了随机种子管理模块，你可以使用 `trainer.rnd.mark(seed)` 来为所有相关包（random, numpy, torch, torch.cuda）设置随机种子。

因此，你可以将 Trainer 集成 InitialCallback，重写 `on_imodels_begin()` 方法来实现在模型加载前设置好随机种子

```python
class MyTrainer(Trainer, callbacks.InitialCallback):

    def on_imodels_begin(self, trainer: 'Trainer', func, params: ParamsType, *args, **kwargs):
        super().on_imodels_begin(trainer, func, params, *args, **kwargs)
        self.rnd.mark(params.seed)
        self.logger.info(f'set seed {params.seed}')

    def icallbacks(self, params: ParamsType):
        super().icallbacks(params)
        ...
        if isinstance(self, callbacks.BaseCallback):
            self.hook(self)

```

lumo 也内置了随机种子的回调类，你也可以通过加载 `callbacks.SeedCallback` 来实现：
```python
class MyTrainer(Trainer):

    def icallbacks(self, params: ParamsType):
        super().icallbacks(params)
        ...
        callbacks.SeedCallback().hook(self)
```