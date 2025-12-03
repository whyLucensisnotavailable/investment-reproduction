## 项目简介

本仓库复刻了 Barroso & Santa-Clara（2015，JFE）《Momentum Crashes》一文的主要实证结果，并扩展到中国 A 股市场。
项目包含：
- **美股基准结果**：十个动量组合与 WML 的表现、崩盘特征与因子回归。
- **机制分析**：时变 β、“期权性”、市场方差、方差互换等。
- **动态策略**：恒定波动率（cvol）、基于均值–方差预测的动态权重（dyn）。
- **中国市场复刻**：在 A 股数据上的同类分析与对比。


## 目录结构

- **notebooks/**
  - `01_us_baseline.ipynb`：美股基准结果（Table 1–2、Figure 1–2 等）。
  - `02_us_mechanism.ipynb`：时变 β、择时与机制分析（Figure 3–4，Table 3–6 等）。
  - `03_us_dynamic_strategies.ipynb`：动态权重策略与 spanning tests（Figure 5–7，Table 7–8 等）。
  - `04_cn_replication.ipynb`：中国 A 股市场数据构造与全文复刻。
- **txt/**
  - **美国市场衍生数据与结果**
    - `m_m_pt_*.txt`, `d_m_pt_*.txt`：月度/日度十组合收益（Fama-French 网站）。
    - `F-F_Research_Data_Factors.csv`：Fama-French 三因子/无风险利率（月频）。
    - `results/`：美股复刻的表与图（`table*.csv`, `figure*.png`）。
  - **中国市场数据**
    - `cn/`：中国十组合收益、指数、三因子、无风险利率及 `results/`（中国版表与图）。
    - `cn/原始收益率数据/1995-2000`, `...`, `2020-2025`：从 CSMAR 等数据库导出的日度个股收益原始文件（`TRD_Dalyr*.csv`）。
- **DM_data_20xx_yy**：作者原始补充数据。
- **mom_data.pdf**: 作者针对补充文件的说明文件
-  **复刻论文.pdf**：原论文。




## 数据来源

- **美股 CRSP + Fama-French 因子**
  - `m_m_pt_*.txt`, `d_m_pt_*.txt` 与 `F-F_Research_Data_Factors.csv` 来自 Kenneth R. French Data Library。
  - 使用于构造十个动量组合（1–10）、WML 以及市场因子回归。
- **中国 A 股数据**
  - `cn/原始收益率数据/` 下的 `TRD_Dalyr*.csv` 来自 CSMAR 或类似数据库（需用户自行下载）。
  - `cn_momentum_deciles*.csv`、指数、因子与无风险收益率由上述原始数据加工得到。
  - 其他数据来源于瑞思数据库。
- **波动率与指数数据**
  - `CBOE波动率(VIX）.xlsx`：CBOE VIX 指数历史。
  - `标普500(SPX.GI)-历史价格.xlsx`：标普 500 指数收盘价。
  - 用于构造方差互换收益与市场方差预测变量。
  - 均来自于同花顺终端。


## 环境与依赖

- **Python**：3.11
- **包依赖**：见 `requirements.txt`


- 所有 notebook 都假定 **仓库根目录** 为工作目录的父目录，并使用 `pathlib.Path` 构造相对路径：
  - 美国数据：自动在 `txt/` 下寻找 `m_m_pt_tot.txt`, `d_m_pt_tot.txt`, `F-F_Research_Data_Factors.csv` 等文件。
  - 中国原始日度数据：默认路径为 `txt/cn/原始收益率数据/1995-2000` 等子目录。
  - 结果输出：统一写入 `txt/results/` 或 `txt/cn/results/`（按美股/中国区分）。


### 运行步骤示例（美股部分）

1. 打开 `notebooks/01_us_baseline.ipynb`：
   - 运行所有单元，生成美股基准表格 `table1_results.csv`, `table2_results.csv` 和图形 `figure1.png`, `figure2.png` 等。
2. 打开 `notebooks/02_us_mechanism.ipynb`：
   - 运行所有单元，生成时变 β 图、择时与期权性回归结果（`table3–6`, `figure3–4` 等）。
3. 打开 `notebooks/03_us_dynamic_strategies.ipynb`：
   - 运行所有单元，生成动态策略权重与收益（`figure5–7`, `table7–8` 等）。

### 运行步骤示例（中国市场部分）

1. 确保 `txt/cn/原始收益率数据/` 下已经放入 CSMAR 导出的 `TRD_Dalyr*.csv` 文件，目录分段如 `1995-2000/`, `2000-2005/` 等。  
2. 打开 `notebooks/04_cn_replication.ipynb`，按顺序运行：
   - 读取并预处理日度个股收益；
   - 聚合为月度收益、构造动量十组合；
   - 估计中国版的 Table & Figure，并导出到 `txt/cn/results/`。

## 结果复现与随机性

- 所有表格和图形基于确定性计算，不引入随机种子或蒙特卡洛模拟。  
- 若使用新版本的 `pandas`/`statsmodels`，个别回归 t 值可能有轻微差异（数值误差级别）。
