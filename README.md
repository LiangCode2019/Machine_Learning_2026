# Machine Learning 2026：AlexNet 与 CIFAR-100

本仓库包含机器学习作业的 AlexNet PyTorch Notebook、训练指标与曲线，以及 GPU 指标累加、AMP 混合精度和 cuDNN 自动选算法的实验结果。

## 运行环境

原实验使用 Windows、VS Code、Conda 环境 `Chen001`、PyTorch `2.8.0+cu126` 和 NVIDIA GeForce RTX 4060 Laptop GPU。打开 Notebook 后，请选择已安装 PyTorch、torchvision、NumPy 和 Matplotlib 的 Python 内核。使用 AMP 或 cuDNN 加速需要可用的 NVIDIA CUDA 环境。

## 数据集（单独下载，不提交到 Git）

本仓库不上传 `datasets/` 目录：CIFAR-100 的训练数据及压缩包超过 GitHub 普通 Git 单文件大小限制。本地已有的数据无需删除。

在仓库根目录、所选 Python 环境中运行以下代码，可使用 torchvision 下载并解压 CIFAR-100：

```python
from torchvision import datasets

datasets.CIFAR100(root="./datasets", train=True, download=True)
datasets.CIFAR100(root="./datasets", train=False, download=True)
```

下载后主要文件应位于：

```text
datasets/
  cifar-100-python/
    train
    test
    meta
```

数据集原始来源：<https://www.cs.toronto.edu/~kriz/cifar.html>。

## Notebook 路径说明

已保存的 Notebook 及 JSON 中可能包含原实验机器的绝对路径或相对路径。重新执行前，请检查数据加载单元，将 `data_dir` 或数据加载函数的路径参数指向当前的 `./datasets`；模型保存目录也需要改成自己的有效目录，并事先创建。仓库保留原训练输出，不会因下载数据而自动重新训练。

文件名中的三个方案分别对应：

1. GPU 指标累加；
2. GPU 指标累加 + AMP 混合精度；
3. GPU 指标累加 + cuDNN 自动选算法。

`.ipynb` 为代码及执行输出，`.json` 为导出指标，`.png` 为训练曲线。
