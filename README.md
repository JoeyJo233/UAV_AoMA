# UAV Age of Mission Alarm (AoMA) 优化项目

本项目使用深度强化学习（DQN）来优化无人机（UAV）的任务调度，以最小化任务警报的平均年龄（Age of Mission Alarm, AoMA）。

## 项目简介

该项目实现了一个基于深度Q网络（DQN）的智能体，用于控制UAV在多个地点之间移动、充电和处理警报任务。目标是在电量约束下，最小化警报的平均等待时间，避免电量耗尽或警报超时。

## 环境配置

### 前置要求

- Python 3.8 或更高版本
- Anaconda 或 Miniconda

### 使用 Conda 创建虚拟环境

#### 1. 安装 Anaconda/Miniconda

如果您还没有安装 Conda，请从以下链接下载并安装：
- [Anaconda](https://www.anaconda.com/download)
- [Miniconda](https://docs.conda.io/en/latest/miniconda.html) （推荐，更轻量）

#### 2. 创建虚拟环境

打开终端（Windows 用户使用 Anaconda Prompt），执行以下命令：

```bash
# 创建名为 uav_aoma 的虚拟环境，使用 Python 3.12
conda create -n uav_aoma python=3.12

# 激活虚拟环境
conda activate uav_aoma
```

#### 3. 安装依赖包

##### 方法一：使用 pip 安装（推荐）

```bash
# 确保在激活的环境中
conda activate uav_aoma

# 安装所有依赖
pip install -r requirements.txt
```

##### 方法二：使用 conda 安装

```bash
# 安装基础科学计算包
conda install numpy pandas matplotlib

# 安装 PyTorch（根据您的系统选择合适的版本）
# CPU 版本
conda install pytorch cpuonly -c pytorch

# GPU 版本（如果有 NVIDIA GPU）
# conda install pytorch pytorch-cuda=11.8 -c pytorch -c nvidia

# 使用 pip 安装其他依赖
pip install plotly kaleido
```

#### 4. 验证安装

```bash
# 在 Python 中验证所有包是否正确安装
python -c "import numpy, torch, matplotlib, plotly, pandas; print('All packages installed successfully!')"
```

### 依赖包说明

本项目使用以下主要依赖包：

| 包名 | 版本要求 | 用途 |
|------|---------|------|
| numpy | >=1.21.0 | 数值计算和数组操作 |
| torch | >=2.0.0 | 深度学习框架（DQN实现） |
| matplotlib | >=3.5.0 | 数据可视化 |
| plotly | >=5.14.0 | 交互式图表生成 |
| pandas | >=1.3.0 | 数据处理和分析 |
| kaleido | >=0.2.1 | Plotly 图表导出为 PDF |

## 使用方法

### 1. 激活环境

```bash
conda activate uav_aoma
```

### 2. 启动 Jupyter Notebook

```bash
# 安装 Jupyter（如果还没有安装）
conda install jupyter

# 启动 Jupyter Notebook
jupyter notebook
```

### 3. 运行代码

在浏览器中打开 `main.ipynb`，按顺序运行各个单元格：

1. **导入库**：加载所需的 Python 库
2. **定义环境**：UAV 环境类（`UAVEnv`）
3. **定义智能体**：DQN 网络和智能体类
4. **训练模型**：运行训练函数
5. **测试模型**：评估训练好的模型
6. **保存模型**：保存训练好的策略网络
7. **可视化结果**：生成训练曲线和分析图表

### 4. 输出文件

运行完成后，将生成以下文件：

- `uav_dqn.pth`：训练好的 DQN 模型参数
- `reward_curve.pdf`：训练奖励曲线
- `aoma_curve.pdf`：AoMA 指标曲线
- `early_stop_analysis.pdf`：提前停止类型分析图

## 项目结构

```
UAV_AoMA/
├── README.md                    # 项目说明文档
├── requirements.txt             # Python 依赖包列表
├── main.ipynb                   # 主要的 Jupyter Notebook
├── GreedyPolicy.ipynb          # 贪婪策略实现
├── uav_dqn.pth                 # 训练好的模型（训练后生成）
├── reward_curve.pdf            # 奖励曲线图（训练后生成）
├── aoma_curve.pdf              # AoMA 曲线图（训练后生成）
├── early_stop_analysis.pdf     # 提前停止分析图（训练后生成）
└── scenario_2/                 # 其他场景实验
    └── main_1.ipynb
```

## 故障排除

### PyTorch 安装问题

如果遇到 PyTorch 安装问题，请访问 [PyTorch 官网](https://pytorch.org/get-started/locally/) 获取适合您系统的安装命令。

### Plotly 导出 PDF 问题

如果无法导出 PDF，请确保 `kaleido` 已正确安装：

```bash
pip install -U kaleido
```

### CUDA 相关问题

如果您有 NVIDIA GPU 但训练仍使用 CPU，请检查：

```python
import torch
print(f"CUDA available: {torch.cuda.is_available()}")
print(f"Current device: {torch.cuda.current_device() if torch.cuda.is_available() else 'CPU'}")
```

## 退出环境

使用完毕后，可以退出虚拟环境：

```bash
conda deactivate
```

## 删除环境（可选）

如果需要删除虚拟环境：

```bash
# 先退出环境
conda deactivate

# 删除环境
conda env remove -n uav_aoma
```

## 参考资料

- [PyTorch 官方文档](https://pytorch.org/docs/stable/index.html)
- [DQN 论文](https://arxiv.org/abs/1312.5602)
- [Conda 用户指南](https://docs.conda.io/projects/conda/en/latest/user-guide/index.html)

## 许可证

本项目仅供学术研究使用。

## 联系方式

如有问题，请通过 GitHub Issues 提交。