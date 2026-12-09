# 深度学习实验（实验一、二）

课程实验的代码与报告，基于 PyTorch，全部在 CPU 上运行。

## 目录

| 目录 | 内容 |
| --- | --- |
| `lab01` | 张量基础操作、手写梯度下降与 autograd 两套线性回归 |
| `lab02` | 多元线性回归与二分类逻辑回归 |

每个实验目录下：

- `code/`：`lab1.py` / `lab2.py` 为按实验说明补全的脚本，`lab_utils.py` 提供数据生成、日志与绘图工具
- `results/`：每次运行的输出，含 `config.json`、`history.csv`、`metrics.json` 及损失/准确率曲线
- `报告.docx` / `报告.pdf`：实验报告

## 运行

```bash
cd lab01/code
python lab1.py --out ../results/run1
```

`--out` 指定的目录必须不存在或为空，否则脚本会报 `FileExistsError`，避免覆盖上一次的结果。加 `--smoke` 只跑 3 个 epoch，用于快速验证环境。

## 环境

Windows、Python 3.13.5、PyTorch 2.15.0+cpu，绘图用 matplotlib。没有使用 GPU。
