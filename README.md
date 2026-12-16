# 深度学习实验（实验一 ~ 四）

课程实验的代码与报告，基于 PyTorch。

## 目录

| 目录 | 内容 |
| --- | --- |
| `lab01` | 张量基础操作、手写梯度下降与 autograd 两套线性回归 |
| `lab02` | 多元线性回归与二分类逻辑回归 |
| `lab03` | 鸢尾花全连接分类，MNIST / CIFAR-10 卷积分类 |
| `lab04` | 字符级语言模型：RNN 与 LSTM、两种时间步长 |

每个实验目录下：

- `code/`：`lab1.py` ~ `lab4.py` 为按实验说明补全的脚本，`lab_utils.py` 提供数据加载、训练循环、日志与绘图工具，`corpus.txt` 是实验四的语料
- `results/`：每次正式运行的输出，含 `config.json`、`history.csv`、`metrics.json`、`predictions.csv` 及损失/准确率曲线；实验三、四另有混淆矩阵和困惑度对比图
- `实验0X_<实验名>_报告.docx` / `.pdf`：实验报告，例如 `实验01_PyTorch基础与梯度下降比较_报告.pdf`

## 运行

```bash
cd lab01/code
python lab1.py --out ../results/run1

cd lab03/code
python lab3.py --dataset mnist --out ../results/l3_mnist

cd lab04/code
python lab4.py --model lstm --seq-len 24 --out ../results/l4_lstm24
```

`--out` 指定的目录必须不存在或为空，否则脚本会报 `FileExistsError`，避免覆盖上一次的结果。加 `--smoke` 只跑 3 个 epoch，用于快速验证环境。

实验三、四的 MNIST、CIFAR-10 数据集不随仓库提供，首次运行前打开 `--download` 或手动放到 `code/data` 下。

## 环境

Windows 11、Python 3.13.5、PyTorch、matplotlib。

## 另附：四六级备考工作台

`extras/cet-workbench/` 下是一个与本课程无关的独立工具：单文件网页版的四六级备考工作台，双击 [`extras/cet-workbench/四六级备考工作台.html`](extras/cet-workbench/四六级备考工作台.html) 即可打开，不依赖本仓库的 Python 环境。功能与使用说明见该目录的 `README.md`，设计与实现说明见 `实验介绍.md`。
