快速开始前，我们首先来看一下 `thexp` 能帮你完成什么。

`thexp` 提供了一套完整的试验框架，位于`thexp.frame`中，能够帮助你快速的完成 [超参数声明](#超参数声明)，[变量记录](#变量记录)，[日志输出](#日志输出)，[模型保存](#模型保存)，[随机种子管理](#随机种子管理)，这些功能都已经完成了解耦，可以单独使用在你已经完成了一半的实验上。

此外，`thexp` 还提供了将训练过程抽象出来的`Trainer`类，位于`thexp.frame.trainer`，**在最简单的情况下，你只需要继承该类，然后在特定的方法中分别声明数据集和模型、优化器，以及对batchdata的处理逻辑，就可以完成完整的训练，thexp会自动的帮助你解决其他的一切流程**。当然，你也同样可以重写该类的其他方法，来完成任意细节的定制。

`Trainer`中还实现了一套和keras类似，但比keras更细致的**回调机制**，可以帮助你在任何流程结束前和结束后，在任何异常触发时做出相应。

关于这些内容的使用，你可以按照右侧所示的目录进行检索和查看：

# 超参数声明
该模块位于 [thexp.frame.params](https://github.com/sailist/thexp/blob/master/thexp/frame/params.py) 。`Params`专注于记录各种超参数和配置变量，并通过[Fire](https://github.com/google/python-fire)库提供便捷的命令行参数支持。

> 该节介绍的功能的全部示例位于 [examples/8.params.py](https://github.com/sailist/thexp/blob/master/examples/8.params.py) 中

## 基本用法
可以通过直接创建该类的实例来创建你需要的超参数。

```python
from thexp import Params

params = Params()
print(params)
```

输出
````bash
Params[('epoch', 10),
 ('eidx', 1),
 ('idx', 0),
 ('global_step', 0),
 ('device', 'cpu'),
 ('dataset', None),
 ('architecture', None),
 ('optim', None)]
````

如上输出所示，在Params中预先定义了一部分常用的变量，主要用于配合`Trainer`类用以控制逻辑，当然你也可以任意的修改它们的值：

```python
params.epoch = 400
params.batch_size = 25
print(params)
```

输出
```bash
Params[('epoch', 400),
 ('eidx', 1),
 ('idx', 0),
 ('global_step', 0),
 ('device', 'cpu'),
 ('dataset', None),
 ('architecture', None),
 ('optim', None),
 ('batch_size', 25)]
```

其内部是一个重写支持了一些小trick的`OrderedDict`实现，因此输出会按照其定义的顺序来输出。输出同时还使用了Python内置的`pprint`来美化。

## 继承
你也可以通过继承的方式来实现该类（**注意：必须要调用父类的初始化方法**）：

```python
from thexp import Params
class MyParams(Params):
    def __init__(self):
        super().__init__() # 注意：必须要调用父类的初始化方法
        self.batch_size = 50
        self.topk = (1,2,3,4)
        self.optim = dict(
            lr=0.009,
            moment=0.9
        )

params = MyParams()
print(params)
```

输出
```bash
MyParams[('epoch', 10),
 ('eidx', 1),
 ('idx', 0),
 ('global_step', 0),
 ('device', 'cpu'),
 ('dataset', None),
 ('architecture', None),
 ('optim', attr([('lr', 0.009), ('moment', 0.9)])),
 ('batch_size', 50),
 ('topk', (1, 2, 3, 4))]
```

## 命令行参数
通过Google提供的[Fire](https://github.com/google/python-fire)库，`Params`可以很方便的接受命令行参数：


如新建一个文件命名为`ap.py`
```python
from thexp import Params
params = Params()
params.from_args()
```

运行时候输入的命令行参数如下：
```
python ap.py --optim.lr=0.001 --epoch=400 --dataset=cifar10 --k=12
```

输出
```
Params[('epoch', 400),
 ('eidx', 1),
 ('idx', 0),
 ('global_step', 0),
 ('device', 'cpu'),
 ('dataset', 'cifar10'),
 ('architecture', None),
 ('optim', attr([('lr', 0.001)])),
 ('k', 12),
 ('thresh', 5)]

E:\Python\iLearn\thexp\thexp\frame\params.py:173: UserWarning: optim.lr is a new param,please check your spelling.
 it's more recommended to define in advance.
  k))
E:\Python\iLearn\thexp\thexp\frame\params.py:173: UserWarning: k is a new param,please check your spelling.
 it's more recommended to define in advance.
  k))
```

这里除了最基本的`epoch`/`dataset`等参数外，还发生了两件事：

 - `optim.lr`参数被分开了，这是为命令行参数特别添加的支持，该特性可以支持任意层级的参数分配。
 - `k`这一参数报出了`Warning`，因为在试验过程中有一些参数不小心敲错，可能不会影响试验的正常进行（比如会使用默认参数），但会导致不是自己想要的试验。当命令行参数中发现要设置的参数并非已定义的参数时，会报出相应的警告。

此外，所有在Params中的字典会被自动转换为`attr`类，使得你可以通过引用的方式来获取值（如`params.optim.lr`）而不是只能通过字典的方式来获取（即`params.optim["lr"]`）

## 限制域
有一些参数可能有显式的声明值域的需求，因此`Params`中提供了两个方法`choice`和`arange`来帮助完成值域的声明：

```python
from thexp import Params
params = Params()
params.choice("dataset","cifar10","cifar100","svhn")
params.arange("thresh",5,0,20)
```

> 两者接受的参数分别为：
> 
>  def arange(self, k, default, left=float("-inf"), right=float("inf")):
> 
>  def choice(self, k, *choices):

此时，如果为相应的值分配了不在值域范围内的属性，`Params`会抛出异常。

> 此举主要用来更快的报出错误，避免因在试验过程中发现这种低级错误而浪费时间

## Grid Search
Params中添加了Grid Search方法，可以很简单的生成：

```python
for g in params.grid_search("thresh",range(0,20)):
    for g in g.grid_search("dataset",['cifar10','cifar100','svhn']):
        print(g.dataset,g.thresh)
```


# 变量记录
该模块位于 [thexp.frame.meter](https://github.com/sailist/thexp/blob/master/thexp/frame/meter.py)。Meter 专注于记录变量（并用于日志输出），并且尽可能的不干扰训练逻辑。

> 该节介绍的功能的全部示例位于 [examples/2.meters.py](https://github.com/sailist/thexp/blob/master/examples/2.meters.py) 中

## 基本使用
```python
from thexp import Meter
import torch

m = Meter()
m.a = 1
m.b = "2"
m.c = torch.rand(1)[0]

m.c1 = torch.rand(1)
m.c2 = torch.rand(2)
m.c3 = torch.rand(4, 4) # 会只保留第一行
print(m)
```

输出
```
a: 1 | b: 2 | c: 0.8843 | c1: 0.8047 | c2: tensor([0.3105, 0.8244]) | c3: tensor([[0.6359, 0.1128, 0.1258, 0.4511],...
```
在训练的过程中，Meter 实例中的变量可以任意取出，不受影响。

## 输出格式控制
Meter可以很方便的控制输出格式，目前基于需求，主要添加了百分比、浮点精度和整数这三种格式化方法，如下：
```python
from thexp import Meter
m = Meter()
m.a = 0.236
m.b = 3.236
m.c = 0.23612312
m.percent(m.a_)
m.int('b')
m.float(m.c_,2)
print(m)
```
输出
```
a: 23.60% | b: 3 | c: 0.24
```

> 这里有一个小trick，就是 `m.a_`，**变量名+下划线实际等价于去掉了下划线的变量名对应的字符串**，也就是 `m.a_ == "a"`，在上面的代码中，这两种形式等价，**这种实现方式主要用于方便IDE，前面的变量名可以通过自动补全来完成**，随后加一个下划线即可以表示该变量名自身。

## 平均值
在很多时候都需要对输出值取平均，使得观察到的结果比较稳定。这由 [thexp.frame.meter.AvgMeter](https://github.com/sailist/thexp/blob/master/thexp/frame/meter.py#L172) 实现。

> 目前考虑到需求，**平均值只计算标量浮点类型的值**，如果整数型值需要计算平均，请将其转换为浮点数。

```
from thexp import Meter,AvgMeter

am = AvgMeter()
for j in range(5):
    for i in range(100):
        m = Meter()
        m.percent(m.c_)
        m.a = 1
        m.b = "2"
        m.c = torch.rand(1)[0]

        m.c1 = torch.rand(1)
        m.c2 = torch.rand(2)
        m.c3 = torch.rand(4, 4)
        m.d = [4]
        m.e = {5: "6"}
        # print(m)
        am.update(m)
    print(am)
```
输出
```
a: 1 | b: 2 | c: 2.73%(43.51%) | c1: 0.9707 | c2: [0.65452176 0.84101534] | c3: [[0.84045666 0.7536433  0.8916327  0.28940183]... | d: [4] | e: {5: '6'}
...
```


# 日志输出
该模块位于 [thexp.frame.logger.Logger](https://github.com/sailist/thexp/blob/master/thexp/frame/logger.py)，专注于日志输出，可以配合`Meter`类，也可以单独使用，支持多种日志级别的输出，同时添加了在同一行多次输出的支持。

> 该节介绍的功能的全部示例位于 [examples/3.logger.py](https://github.com/sailist/thexp/blob/master/examples/3.logger.py) 中

## 基本使用

> Logger设计时没有考虑到线程安全，但考虑到深度学习试验的日志输出作用，一般不存在线程安全问题。


```python
import time
from thexp import Logger,Meter,Params
logger = Logger()

meter = Meter()
meter.a = 3.13524635465
meter.b = "long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;"

for i in range(10):
    logger.inline("inline examples",meter)
    time.sleep(0.2)
logger.info(1,2,3,{4:4})
logger.info(meter)

for i in range(10):
    logger.raw(i,inline=True,append=True) 
    time.sleep(0.2)
```
输出
```
20-05-15 10:21:41 | inline examples | a: 3.1352 | b: long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;
20-05-15 10:21:41 | 1 | 2 | 3 | {4: 4}
20-05-15 10:21:41 | a: 3.1352 | b: long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;long text;
0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 
```
在显示屏中运行时你会看到中间一段循环会一直在同一行打印，超过一行的部份会被暂时截断。

## 添加输出目录
可以添加任意多个输出目录，参数为文件夹位置，日志名称会根据日期时间自动命名，后缀为 `.log`
```python
logger.add_log_dir("./")
```


# 随机种子管理
该模块位于 [thexp.frame.rndmanager](https://github.com/sailist/thexp/blob/master/thexp/frame/rndmanager.py)，并不常用，主要用于实验复现，在需要一致的时候一致，在需要随机的时候随机，主要提供两个函数：`mark`和`shuffle`。

下面的例子展示了在梯度下降时候固定随机种子和在需要输出随机数的时候输出（该示例位于 [examples/4.rnd_seed.py](https://github.com/sailist/thexp/blob/master/examples/4.rnd_seed.py)）
```python
import random
# from thexp.utils import random as rnd
import torch.nn as nn
import torch
from torch.optim import SGD


from thexp import RndManager
rnd = RndManager()

for i in range(2):
    rnd.mark("train")
    # rnd.fix_seed(1)
    data = torch.rand(5, 2)
    y = torch.tensor([0, 0, 0, 0, 0])
    model = nn.Linear(2, 2)

    sgd = SGD(model.parameters(), lr=0.01)
    logits = model(data)
    loss = nn.CrossEntropyLoss()(logits, y)
    loss.backward()
    sgd.step()
    sgd.zero_grad()

    print(list(model.parameters()))

    rnd.shuffle() # 默认设置的种子是time.time()的小数部份，理论上重复概率极低
    print(random.random())
```

输出
```
[Parameter containing:
tensor([[-0.1451,  0.4857],
        [-0.4116, -0.5773]], requires_grad=True), Parameter containing:
tensor([-0.3431, -0.5311], requires_grad=True)]
0.7870159021351785
[Parameter containing:
tensor([[-0.1451,  0.4857],
        [-0.4116, -0.5773]], requires_grad=True), Parameter containing:
tensor([-0.3431, -0.5311], requires_grad=True)]
0.007173687871517065
```


# 模型保存
该模块位于 [thexp.frame.saver](https://github.com/sailist/thexp/blob/master/thexp/frame/saver.py)，定义了三种类型的保存方式：checkpoint、keypoint、model。这三种类型能够保存的内容和 torch 覆盖的范围一样（而 torch 的实现实际上通过 pickle 实现，因此能够用 pickle 保存的都可以通过 saver 保存）

 - checkpoint：最通用的形式，受Saver中的max_to_keep参数控制，超出数量的checkpoint会根据保存时间顺序删除最早保存的checkpoint，命名形式为 {step}.ckpt。
 - keypoint：不受max_to_keep参数影响的checkpoint，命名形式为 keep.{step}.ckpt。
 - model：不受max_to_keep参数影响的checkpoint，但命名形式为 model.{step}.pth。

下面的例子展示了不同类型的最终保存形式（该示例位于 [examples/5.saver.py](https://github.com/sailist/thexp/blob/master/examples/5.saver.py)

```python
from thexp import Saver

saver = Saver("./sav")
for i in range(10):
    saver.save_keypoint(i,{"a":i},{"b":i})
for i in range(10):
    saver.save_checkpoint(i,{"a":i},{"b":i})
for i in range(10):
    saver.save_model(i,{"a":i},{"b":i})

print(saver.find_keypoints())
print(saver.find_checkpoints())
print(saver.find_models())
```
输出
```
['./sav\\keep.0000009.ckpt', './sav\\keep.0000008.ckpt', './sav\\keep.0000007.ckpt', './sav\\keep.0000006.ckpt', './sav\\keep.0000005.ckpt', './sav\\keep.0000004.ckpt', './sav\\keep.0000003.ckpt', './sav\\keep.0000002.ckpt', './sav\\keep.0000001.ckpt', './sav\\keep.0000000.ckpt']
['./sav\\0000009.ckpt', './sav\\0000008.ckpt', './sav\\0000007.ckpt']
['model.0000009.pth', 'model.0000008.pth', 'model.0000007.pth', 'model.0000006.pth', 'model.0000005.pth', 'model.0000004.pth', 'model.0000003.pth', 'model.0000002.pth', 'model.0000001.pth', 'model.0000000.pth']
```

# 试验管理
受到 [fitlog](https://github.com/fastnlp/fitlog) 的启发，thexp 实现了一套和 git 相配合的试验管理方法，该模块位于 [thexp.frame.experiment](https://github.com/sailist/thexp/blob/master/thexp/frame/experiment.py)。

下面的例子展示了如何利用 `thexp` 进行实验管理（该示例位于 [examples/4.rnd_seed.py](https://github.com/sailist/thexp/blob/master/examples/4.rnd_seed.py)）

## 目录管理和维护
试验、程序项目、课题的关系应该是什么样的呢？我一直在想应该如何组织试验，最终我确定了这样的一套关系：**一个课题有多个项目，一个项目有多个实验，一个实验有多次试验，一次Python运行对应多次试验**。因此最小的单位的试验，最大的单位是课题。

那在这种关系下，目录应该如何定义？我复现过的模型很多都是放在项目下，然后命名方法就是各个参数值构成一个文件名，我不觉得这种方法很好，太长的参数不利于在服务器上切换目录，固定的参数对应的多次试验也无法很好的进行分辨。

当和git结合，且确认 git 可以空提交（没有任何文件改动）后，我确定了最终的目录结构：

```
{试验目录}/{   项目名   }/{   实验名   }/{本次提交试验次数}.{提交hash}/

--------  -------------  ------------ -------------------------
          项目/课题级目录    实验级目录          试验级目录
```
在这个目录下，存放各种模型保存、日志输出以及其他各种各样试验中生成的文件。

使用方法：
```python
from thexp import Experiment

exp = Experiment("expname")
print(exp.make_exp_dir("explevel"))
print(exp.makedir("testlevel"))

exp.start()
time.sleep(1)
exp.end()
```

输出
```
e:/python/ilearn/thexp/.thexp/experiments\thexp\expname\explevel
e:/python/ilearn/thexp/.thexp/experiments\thexp\expname\0003.e09411bc\testlevel
```

任意对试验级别的目录创建，或`exp.start()`方法，都会尝试完成一次提交，如果本次已经提交，则不再重复提交（递增本次提交试验次数）。所有的提交会先激活 `experiment`分支，在该分支上完成提交后，回到原分支（默认一般为master分支）

多次试验结束后，生成的目录如下图所示：
```
└─thexp
    ├─expname
    │  ├─0001.f9827e4a
    │  │  │  info.json
    │  │  └─testlevel
    │  ├─0002.e5aba42a
    │  │  │  info.json
    │  │  └─testlevel
    │  ├─0003.e09411bc
    │  │  │  info.json
    │  │  │  Exception
    │  │  └─testlevel
    ...
    │  └─explevel    
```
该模块对返回状态添加了钩子，因此会在每次试验的开始时间、结束时间、因什么原因结束，是否产生异常等信息很清楚的写在每个试验下的info.json，如果因异常退出，则会在试验级目录下输出整个异常栈

`info.json`信息：
```
{
  "commit_hash": "a00377742a037960656f97237d65979b38e9d1ef",
  "short_hash": "a0037774",
  "exp_dir": "path_to_experiment/.thexp/experiments\\thexp\\expname\\0011.a0037774",
  "dirs": [
    "testlevel"
  ],
  "start_time": "20-05-15-141854",
  "end_time": "20-05-15-141855",
  "end_code": 1,
  "exc_type": "Exception: test exception"
}
```

## 全局配置管理

thexp 同时还提供了一个配合 git 的全局配置变量， `glob`，提供了`user`、`repository`、`exp`三个级别的配置，其中：

 - `user`级别的配置以 json 格式存储于`$home/.thexp/config.json`，会在任何 thexp 相关包导入的时候进行初始化；
 - `repository`级别的配置通过 git 存储在当前项目下的 config 中；默认会设置当前目录下的`.thexp/`为试验存储目录，此外，会对 `.gitignore` 文件进行检查，将 `.thexp/` 文件夹添加进去。
 - `exp`是运行时配置，相当于全局的 Params，任何在运行时的配置设置均为运行时配置。


使用方法：
```python
from thexp import Experiment,glob

exp = Experiment("expname")

# glob.add_value("key",'value','user')
# glob.add_value("key",'value','exp')
# glob.add_value("key",'value','repository')

from pprint import pprint
pprint(glob.items())
pprint(exp.config_items())
```
输出
```
{'exp': odict_items([('a', 4)]),
 'repository': [('projname', 'thexp'),
                ('expsdir', '...')],
 'user': dict_items([('datasets', '...'), ('a', '1'), ('exps_save_dir', '...')])}

{'exp': odict_items([('a', 4)]),
 'repository': [('projname', 'thexp'),
                ('expsdir', '...')],
 'user': dict_items([('datasets', '...'), ('a', '1'), ('exps_save_dir', '...')])}
```

> `Experiment` 类内部也实现了近似的方法，实际也是通过引用glob变量来完成的，变量名为 `_config`。

# 试验流程抽象
该模块位于 [thexp.frame.trainer](https://github.com/sailist/thexp/blob/master/thexp/frame/trainer.py) 是一套整合了之前提到的各模块，添加了回调机制，以及抽象出了完整训练逻辑的一个模块，主要类为 `Trainer`。

`Trainer` 类内部维护了 `thexp` 中的 `Saver`/`RndManager`/`Logger`/`Experiment` 变量，同时还维护了 Tensorboard中的 `SummaryWritter`

## 内部维护变量
在下面的示例中可以看到 `Trainer` 维护的这些变量，其中，`saver`/`rnd`/`logger`/`writter` 均使用懒加载，仅在使用时会请求 `experiment` 分配目录和生成文件。
```python
from thexp import Trainer,Params
import random

class myTrainer(Trainer):
    pass

trainer = myTrainer(Params())

for i in range(50):
    trainer.logger.info(i)

for i in range(20):
    trainer.writter.add_scalar("test",random.random(),i)

# trainer.saver
# trainer.rnd
```

## 完整训练流程
模型部份
```python
import torch.nn as nn
class MyModel(nn.Module):
    def __init__(self):
        super().__init__()
        self.fc = nn.Linear(28 * 28, 10)

    def forward(self, x):
        x = x.view(x.shape[0], -1)
        x = self.fc(x)
        return x
```
Trainer部份：定义一个类，重写 `callbacks`/`datasets`/`models`/`train_batch` 方法
```python
from thexp.frame import Meter, Params, Trainer
class MyTrainer(Trainer):
    def callbacks(self, params: Params):
        from thexp import callbacks
        callbacks.LoggerCallback().hook(self)

    def datasets(self, params: Params):
        from torchvision import transforms
        from torchvision.datasets import FakeData
        from thexp.utils.date.dataloader import DataLoader

        dataset = FakeData(size=32 * 10, image_size=(28, 28), transform=transforms.ToTensor())
        train_loader = eval_loader = test_loader = DataLoader(dataset, shuffle=True, batch_size=32, drop_last=True)

        self.regist_databundler(
            train=train_loader,
            test=test_loader,
            eval=eval_loader,
        )

    def models(self, params: Params):
        from torch.optim import SGD
        self.model = MyModel()
        self.optim = SGD(self.model.parameters(), lr=params.lr)
        self.cross = nn.CrossEntropyLoss()

    def train_batch(self, eidx, idx, global_step, batch_data, params, device):
        optim, cross = self.optim, self.cross
        meter = Meter()
        xs, ys = batch_data

        # 训练逻辑
        logits = self.model(xs)
        meter.loss = cross(logits, ys)

        # 反向传播
        meter.loss.backward()
        optim.step()
        optim.zero_grad()

        return meter


params = Params()
params.epoch=20
params.lr = 0.01

trainer = MyTrainer(params)
trainer.train()
```
运行该文件，如果没有意外，你会看到如下的输出：
```
add output channel on ...\thexp\__main__.myExp\0016.748d0b10\o.200515162902.0.log
20-05-15 16:29:02 | Exp BaseDir | ...\.thexp\experiments\thexp\__main__.myExp
20-05-15 16:29:02 | Exp Trainer | MyTrainer
20-05-15 16:29:02 | Exp Params | Params[('epoch', 20),
 ('eidx', 1),
 ('idx', 0),
 ('global_step', 0),
 ('device', 'cpu'),
 ('dataset', None),
 ('architecture', None),
 ('optim', None),
 ('lr', 0.01)]
20-05-15 16:36:17 | <LoggerCallback([priority=0]) at 0x0000018DD2733908> hooked on <__main__.MyTrainer object at 0x0000018DCFB6ECC0>.
20-05-15 16:36:17 | 1/20
20-05-15 16:36:17 | 8/10 | loss: 2.3161(2.3121)
20-05-15 16:36:17 | train: 0s | epoch: 0s | avg: 0s | last: 8s
20-05-15 16:36:17 | 2/20
20-05-15 16:36:18 | 8/10 | loss: 2.3442(2.2952)
20-05-15 16:36:18 | train: 0s | epoch: 0s | avg: 0s | last: 8s
20-05-15 16:36:18 | 3/20
20-05-15 16:36:18 | 8/10 | loss: 2.3278(2.2851)
20-05-15 16:36:18 | train: 1s | epoch: 0s | avg: 0s | last: 7s
20-05-15 16:36:18 | 4/20
...
```

## 更改试验名
上面的日志中，可以看到实验级别的目录名为 `__main__.myExp` 。`Trainer`中维护了一个类变量 `__exp_name__`，其默认值为小写化的类名，且 `trainer` 被替换成 `Exp`。而实验名的构造方法为 `{模块名}.{__exp_name__}`。

这是因为没有为 `Trainer` 命名，所以默认构造出的实验名为 ，其中。添加模块名是为了尽可能的保证实验名唯一。

如果需要主动命名实验，则需要更改该类的类变量 `__exp_name__`：，此时实验名构造为 `{模块名}.{__exp_name__}`

```python
class MyTrainer(Trainer):
    __exp_name__ = "DemoExp"
```
此时构造的实验名就会变成
```
...\__main__.DemoExp\0001.3902568d\o.200515170325.0.log
```

## 回调函数
`thexp` 为 `Trainer` 提供了一套回调机制，在之前的示例中，`MyTrainer`类重写了 `callbacks()` 方法，并注册了 `LoggerCallback`，从而在训练过程中能够自动完成日志输出。如果不注册该回调类，则该训练过程会完全保持静默。

> 在 `Trainer` 的一些方法中，也有一些方法会主动的进行日志输出。

所有回调类的注册方法均通过 `hook(trainer)` 来完成，`thexp`提供了众多的回调函数，包括自动保存、日志自动输出等，位于 [thexp.frame.callbacks](https://github.com/sailist/thexp/blob/master/thexp/frame/callbacks.py)，可以通过下面的语句导入：

```python
from thexp import callbacks
...
```