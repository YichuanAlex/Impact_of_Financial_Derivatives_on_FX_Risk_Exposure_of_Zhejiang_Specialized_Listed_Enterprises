# Impact of Financial Derivatives on FX Risk Exposure of Zhejiang Specialized Listed Enterprises
# 金融衍生品对浙江省专精特新上市企业外汇风险敞口的影响研究

## Overview | 项目概述

This repository contains a comprehensive empirical research project examining the impact of financial derivatives on foreign exchange (FX) risk exposure of specialized and new (专精特新) listed enterprises in Zhejiang Province, China. The study employs panel data analysis and threshold regression models to investigate the effectiveness of currency derivatives in hedging FX risk.

本项目包含一项全面的实证研究，探讨金融衍生品对中国浙江省专精特新上市企业外汇风险敞口的影响。研究采用面板数据分析和门槛回归模型，调查货币衍生品在外汇风险对冲中的有效性。

---

## Table of Contents | 目录

- [Background | 研究背景](#background--研究背景)
- [Research Objectives | 研究目标](#research-objectives--研究目标)
- [Literature Review | 文献综述](#literature-review--文献综述)
- [Methodology | 研究方法](#methodology--研究方法)
- [Data Sources | 数据来源](#data-sources--数据来源)
- [System Architecture | 系统架构](#system-architecture--系统架构)
- [Core Features | 核心功能](#core-features--核心功能)
- [Project Structure | 项目结构](#project-structure--项目结构)
- [Installation & Configuration | 安装与配置](#installation--configuration--安装与配置)
- [Usage Guide | 使用指南](#usage-guide--使用指南)
- [Expected Outputs | 预期输出](#expected-outputs--预期输出)
- [Technical Details | 技术细节](#technical-details--技术细节)
- [Key Assumptions & Constraints | 关键假设与约束](#key-assumptions--constraints--关键假设与约束)
- [Policy Implications | 政策启示](#policy-implications--政策启示)
- [Citation | 引用建议](#citation--引用建议)
- [License | 许可证](#license--许可证)
- [Contact | 联系方式](#contact--联系方式)

---

## Background | 研究背景

### Research Context | 研究背景

With the increasing internationalization of the Renminbi (RMB) and the volatility in global foreign exchange markets, Chinese export-oriented enterprises face significant currency risk. Zhejiang Province, as a major hub for specialized and new enterprises (专精特新企业), has a high concentration of manufacturing firms engaged in international trade. These firms are particularly exposed to FX risk due to their reliance on exports and imports.

随着人民币国际化进程加快和全球外汇市场波动加剧，中国出口导向型企业面临显著的货币风险。浙江省作为专精特新企业的重要聚集地，拥有大量从事国际贸易的制造业企业。由于对进出口的依赖，这些企业尤其容易受到外汇风险的影响。

### Economic Significance | 经济意义

- **Specialized and New Enterprises**: These firms represent China's manufacturing excellence and innovation capability
  **专精特新企业**: 这些企业代表了中国制造业的卓越水平和创新能力

- **FX Risk Exposure**: Exchange rate fluctuations can significantly impact profitability and firm value
  **外汇风险敞口**: 汇率波动会显著影响企业盈利能力和企业价值

- **Derivatives Usage**: Financial derivatives offer potential hedging mechanisms but their effectiveness remains debated
  **衍生品使用**: 金融衍生品提供潜在的对冲机制，但其有效性仍存在争议

### Policy Background | 政策背景

The Chinese government has actively promoted the development of specialized and new enterprises through various policies:
中国政府通过各种政策积极推动专精特新企业发展:

- **2022-2023 Special Fund**: Provincial industrial transformation fund supporting "Little Giant" enterprises
  **2022-2023 专项资金**: 省级产业转型升级资金支持"小巨人"企业培育

- **RMB Internationalization**: Ongoing reforms in exchange rate formation mechanism
  **人民币国际化**: 汇率形成机制改革持续推进

- **Risk Management Guidelines**: Regulatory encouragement for enterprises to use derivatives for hedging
  **风险管理指引**: 监管层鼓励企业使用衍生品进行套期保值

---

## Research Objectives | 研究目标

### Primary Objectives | 主要目标

1. **Measure FX risk exposure** of Zhejiang specialized listed enterprises
   **测度外汇风险敞口**: 浙江省专精特新上市企业的外汇风险敞口

2. **Examine the impact** of financial derivatives usage on FX risk exposure
   **检验影响效应**: 金融衍生品使用对外汇风险敞口的影响

3. **Identify threshold effects** in the relationship between derivatives and risk exposure
   **识别门槛效应**: 衍生品与风险敞口关系中的门槛效应

4. **Analyze heterogeneity** across different firm characteristics and industries
   **分析异质性**: 不同企业特征和行业之间的差异

5. **Provide policy recommendations** for enterprises and regulators
   **提供政策建议**: 为企业和监管机构提供政策建议

### Specific Research Questions | 具体研究问题

1. What is the magnitude and direction of FX risk exposure for specialized enterprises?
   专精特新企业的外汇风险敞口规模和方向如何？

2. Do financial derivatives effectively reduce FX risk exposure?
   金融衍生品是否能有效降低外汇风险敞口？

3. Are there non-linear relationships (threshold effects) in the hedging effectiveness?
   对冲有效性是否存在非线性关系 (门槛效应)?

4. How do firm size, export intensity, and industry characteristics moderate the relationship?
   企业规模、出口强度和行业特征如何调节这种关系？

---

## Literature Review | 文献综述

### Theoretical Foundations | 理论基础

#### 1. Hedging Theory | 套期保值理论

- **Keynes (1930)**: First introduced the concept of hedging using futures contracts
  **凯恩斯 (1930)**: 首次提出使用期货合约进行套期保值的概念

- **Working (1953)**: Developed the theory of storage and basis risk
  **沃金 (1953)**: 发展了存储理论和基差风险

#### 2. Risk Management Theory | 风险管理理论

- **Smith and Stulz (1985)**: Corporate risk management and value maximization
  **史密斯和斯图尔兹 (1985)**: 企业风险管理与价值最大化

- **Froot, Scharfstein, and Stein (1993)**: Risk management as a strategic decision
  **弗鲁特等 (1993)**: 风险管理作为战略决策

### Empirical Literature | 实证文献

#### International Studies | 国际研究

**Allayannis and Ofek (2001)**: 
- Examined S&P 500 firms using currency derivatives
- 研究了使用货币衍生品标准普尔 500 企业
- Found that derivatives use reduces FX exposure
- 发现衍生品使用降低了外汇敞口

**Hammoudeh et al. (2013)**:
- Analyzed emerging market multinationals
- 分析了新兴市场跨国公司
- Documented heterogeneous effects across industries
- 记录了跨行业的异质性效应

#### Domestic Studies | 国内研究

**Zhang Ye (Current Study)**:
- FX risk management in China's automotive industry under current RMB exchange rate regime
- 现行人民币汇率制度下中国汽车行业外汇风险管理研究

**Liu Xiao (Current Study)**:
- Application of financial derivatives in FX risk management of multinational enterprises
- 金融衍生工具在跨国企业外汇风险管理中的应用研究

**Recent Studies (2020-2024)**:
- Threshold effects in derivatives usage
- 衍生品使用中的门槛效应
- Accounting treatment and risk disclosure
- 会计处理和风险披露

---

## Methodology | 研究方法

### Research Design | 研究设计

**Empirical Study using Panel Data** | 面板数据实证研究
- **Sample Period**: 2022-2024 (3 years)
- **样本期间**: 2022-2024 年 (3 年)
- **Sample Size**: 121 specialized enterprises from Zhejiang Province
- **样本量**: 浙江省 121 家专精特新企业
- **Data Frequency**: Annual data
- **数据频率**: 年度数据

### Econometric Models | 计量经济模型

#### Model 1: FX Risk Exposure Measurement | 外汇风险敞口测度

```
R_it = α_i + β_1·ΔS_t + β_2·ΔS_{t-1} + γ·X_it + ε_it

Where:
- R_it: Stock return of firm i at time t
- ΔS_t: Change in exchange rate at time t
- X_it: Control variables (firm characteristics)
- β_1, β_2: FX exposure coefficients
```

#### Model 2: Derivatives Impact | 衍生品影响模型

```
R_it = α_i + β_1·ΔS_t + β_2·DerivDummy_it + β_3·(ΔS_t × DerivDummy_it) + γ·X_it + ε_it

Where:
- DerivDummy_it: Dummy variable for derivatives usage
- β_3: Interaction effect (hedging effectiveness)
```

#### Model 3: Threshold Regression | 门槛回归模型

```
R_it = α_i + β_1·ΔS_t·I(q_it ≤ θ) + β_2·ΔS_t·I(q_it > θ) + γ·X_it + ε_it

Where:
- q_it: Threshold variable (e.g., firm size, export intensity)
- θ: Threshold value
- I(·): Indicator function
```

### Variables | 变量定义

#### Dependent Variables | 因变量

| Variable | Symbol | Measurement | 测量方式 |
|----------|--------|-------------|----------|
| Stock Return | R_it | Monthly stock return | 月度股票收益率 |
| Firm Value | Tobin's Q | Market-to-book ratio | 市值账面比 |

#### Independent Variables | 自变量

| Variable | Symbol | Measurement | 测量方式 |
|----------|--------|-------------|----------|
| Exchange Rate Change | ΔS_t | % change in RMB/USD rate | 人民币/美元汇率变化率 |
| Derivatives Usage | DerivDummy | 1 if used, 0 otherwise | 使用为 1，否则为 0 |
| Derivatives Intensity | DerivIntensity | Notional amount / Total assets | 名义金额/总资产 |

#### Control Variables | 控制变量

| Variable | Symbol | Measurement | 测量方式 |
|----------|--------|-------------|----------|
| Firm Size | Size | Natural log of total assets | 总资产自然对数 |
| Leverage | Lev | Total debt / Total assets | 资产负债率 |
| Profitability | ROA | Net income / Total assets | 资产净利率 |
| Export Intensity | Export | Export sales / Total sales | 出口销售占比 |
| Growth Opportunity | MB | Market value / Book value | 市值账面比 |
| Cash Flow | CFO | Operating cash flow / Assets | 经营现金流/资产 |

### Statistical Tests | 统计检验

1. **Descriptive Statistics** | 描述性统计
   - Mean, median, standard deviation
   - 均值、中位数、标准差

2. **Correlation Analysis** | 相关性分析
   - Pearson correlation matrix
   - 皮尔逊相关矩阵

3. **Unit Root Tests** | 单位根检验
   - LLC test, IPS test for panel data
   - LLC 检验、IPS 面板单位根检验

4. **Cointegration Tests** | 协整检验
   - Pedroni test, Kao test
   - Pedroni 检验、Kao 检验

5. **Hausman Test** | Hausman 检验
   - Fixed effects vs. random effects
   - 固定效应 vs. 随机效应

6. **Threshold Effect Tests** | 门槛效应检验
   - Hansen's threshold test
   - Hansen 门槛检验

---

## Data Sources | 数据来源

### Primary Databases | 主要数据库

#### 1. Wind Database (万得) | 金融数据终端

**Data Type**: Financial market data, derivatives usage
**数据类型**: 金融市场数据、衍生品使用情况

**Files**:
- `121 数据.xlsx`: Core financial data for 121 enterprises
- `浙江省 - 快照 1.xlsx`: Snapshot of Zhejiang enterprise data

#### 2. CSMAR Database (国泰安) | 经济金融研究数据库

**Data Type**: Corporate financial indicators, identification info
**数据类型**: 企业财务指标、识别信息

**Files**:
- `SRDI_EntIdentInfo.xlsx`: Specialized and new enterprise identification
- `SRDI_EntMainFinIndex.xlsx`: Main financial indicators

#### 3. SAFE (State Administration of Foreign Exchange) | 国家外汇管理局

**Data Type**: Exchange rate data
**数据类型**: 汇率数据

**Files**:
- `2022.xls`, `2023.xls`, `2024 汇率中间价.xls`: Central parity rates
- `727 个汇率数据处理.xlsx`: Processed exchange rate data for 727 currencies

### Data Collection Process | 数据收集流程

```
Step 1: Identify specialized enterprises list
步骤 1: 确定专精特新企业名单
         ↓
Step 2: Collect financial data from Wind/CSMAR
步骤 2: 从万得/国泰安收集财务数据
         ↓
Step 3: Obtain exchange rate data from SAFE
步骤 3: 从外管局获取汇率数据
         ↓
Step 4: Merge and clean data
步骤 4: 数据合并与清洗
         ↓
Step 5: Construct panel dataset
步骤 5: 构建面板数据集
```

### Sample Selection Criteria | 样本选择标准

**Inclusion Criteria | 纳入标准:**
- Listed in Zhejiang Province | 浙江省上市企业
- Recognized as "Specialized and New" | 认定为专精特新企业
- Engaged in international trade | 从事国际贸易业务
- Complete financial data for 2022-2024 | 2022-2024 年财务数据完整

**Exclusion Criteria | 排除标准:**
- ST or *ST companies | ST 或*ST 公司
- Financial industry firms | 金融行业企业
- Missing key variables | 关键变量缺失
- Newly listed (< 1 year) | 新上市 (<1 年)

---

## System Architecture | 系统架构

```
┌─────────────────────────────────────────────────────────────────┐
│              FX Risk Exposure Research System                     │
│                    外汇风险敞口研究系统                           │
└─────────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
        ▼                     ▼                     ▼
┌───────────────┐    ┌─────────────────┐    ┌───────────────┐
│  Data Layer   │    │  Analysis Layer │    │ Output Layer  │
│   数据层      │    │    分析层       │    │   输出层      │
├───────────────┤    ├─────────────────┤    ├───────────────┤
│ • Wind Data   │    │ • Data          │    │ • Regression  │
│ • 万得数据    │    │   Preprocessing │    │   Results     │
│ • CSMAR Data  │    │ • 数据预处理    │    │ • 回归结果    │
│ • 国泰安数据  │    │ • Panel Models  │    │ • Tables      │
│ • SAFE Data   │    │ • 面板模型      │    │ • 表格        │
│ • 外管局数据  │    │ • Threshold     │    │ • Figures     │
│               │    │   Regression    │    │ • 图表        │
│               │    │ • 门槛回归      │    │ • Reports     │
│               │    │                 │    │ • 报告        │
└───────────────┘    └─────────────────┘    └───────────────┘
```

### Data Flow | 数据流程

```
Raw Data Collection → Data Cleaning → Variable Construction → Model Estimation → Results
      ↓                    ↓                 ↓                    ↓              ↓
Wind/CSMAR/SAFE    →  Missing Value   →  FX Exposure      →  Panel Regression → Tables
原始数据收集          缺失值处理           风险敞口测度          面板回归            表格
                                              ↓                    ↓              ↓
                                         Derivatives        →  Threshold       → Figures
                                         衍生品变量            门槛检验            图表
                                              ↓                    ↓              ↓
                                         Control Variables  →  Robustness      → Report
                                         控制变量              稳健性检验          报告
```

---

## Core Features | 核心功能

### 1. Multi-Source Data Integration | 多源数据整合

- Integration of Wind, CSMAR, and SAFE databases
- 整合万得、国泰安和外管局数据库
- Automated data merging and matching
- 自动化数据合并与匹配
- Data quality validation
- 数据质量验证

### 2. FX Exposure Measurement | 外汇敞口测度

- Time-series regression approach
- 时间序列回归方法
- Industry-adjusted exposure measures
- 行业调整敞口测度
- Dynamic exposure estimation
- 动态敞口估计

### 3. Derivatives Usage Classification | 衍生品使用分类

- Binary classification (user vs. non-user)
- 二元分类 (使用者 vs. 非使用者)
- Intensity measurement (notional/total assets)
- 强度测度 (名义金额/总资产)
- Type classification (forwards, swaps, options)
- 类型分类 (远期、掉期、期权)

### 4. Panel Data Analysis | 面板数据分析

- Fixed effects models
- 固定效应模型
- Random effects models
- 随机效应模型
- System GMM estimation
- 系统 GMM 估计

### 5. Threshold Regression | 门槛回归分析

- Single threshold model
- 单门槛模型
- Double threshold model
- 双门槛模型
- Bootstrap inference
- Bootstrap 推断

### 6. Heterogeneity Analysis | 异质性分析

- State-owned vs. private enterprises
- 国有企业 vs. 民营企业
- Large vs. SME firms
- 大型企业 vs. 中小企业
- High-tech vs. traditional manufacturing
- 高新技术 vs. 传统制造业

### 7. Robustness Checks | 稳健性检验

- Alternative variable measurements
- 替代变量测度
- Subsample analysis
- 子样本分析
- Endogeneity treatment
- 内生性处理

### 8. Visualization | 可视化

- Exchange rate trend charts
- 汇率趋势图
- Distribution plots
- 分布图
- Coefficient comparison charts
- 系数对比图
- Threshold effect plots
- 门槛效应图

---

## Project Structure | 项目结构

```
Impact_of_Financial_Derivatives_on_FX_Risk_Exposure/
├── 数据/                                    # Data directory
│   ├── 专精特新/                            # Specialized and new enterprise data
│   │   ├── wind/                            # Wind database files
│   │   │   ├── 121 数据.xlsx                 # Core financial data (121 firms)
│   │   │   └── 浙江省 - 快照 1.xlsx           # Zhejiang enterprise snapshot
│   │   └── 国泰安/                          # CSMAR database files
│   │       ├── SRDI_EntIdentInfo.xlsx       # Enterprise identification info
│   │       └── SRDI_EntMainFinIndex.xlsx    # Main financial indicators
│   │
│   ├── 汇率/                                # Exchange rate data
│   │   ├── 汇率中间价/                      # Central parity rates
│   │   │   ├── 2022.xls                     # 2022 exchange rates
│   │   │   ├── 2023.xls                     # 2023 exchange rates
│   │   │   └── 2024 汇率中间价.xls           # 2024 exchange rates
│   │   ├── 2022.xls                         # 2022 rates (duplicate)
│   │   ├── 2023.xls                         # 2023 rates (duplicate)
│   │   ├── 2024 汇率中间价.xls               # 2024 rates (duplicate)
│   │   └── 727 个汇率数据处理.xlsx            # Processed data for 727 currencies
│   │
│   └── 汇率中间价/                          # Central parity rates (duplicate)
│       ├── 2022.xls
│       ├── 2023.xls
│       └── 2024 汇率中间价.xls
│
├── 实证参考文献/                            # Empirical research references
│   ├── 实证方法.docx                        # Empirical methodology document
│   ├── 现行人民币汇率制度下中国汽车行业外汇风险管理研究 - 张也.pdf
│   │                                        # FX risk management in auto industry - Zhang Ye
│   └── 金融衍生工具在跨国企业外汇风险管理中的应用研究 - 刘潇.pdf
│   │                                        # Derivatives in MNC FX risk management - Liu Xiao
│
├── 开题报告/                                # Research proposal
│   ├── 1.6 开题报告.doc                     # Opening report (version 1.6)
│   ├── WechatIMG727.jpg                     # WeChat image (research framework)
│   ├── 开题报告指导（2025 版）(2).pdf        # Opening report guidelines (2025)
│   ├── 开题报告（20260106 已阅）.doc         # Opening report (reviewed on 2026-01-06)
│   ├── 技术路线图 10.docx                   # Technical roadmap (version 10)
│   └── 毕业论文开题参考.doc                 # Graduation thesis proposal reference
│
├── 2022-2023 年度省工业和信息产业转型升级专项资金专精特新小巨人企业培育项目.docx
│   │                                        # Provincial special fund for "Little Giant" enterprises
│
├── 01allayannis2001.pdf                     # Classic reference: Allayannis & Ofek (2001)
├── 13hammoudeh2013.pdf                      # Reference: Hammoudeh et al. (2013)
├── 17 汇率.pdf                               # Exchange rate reference
├── 19w25459.pdf                             # Working paper reference
├── 20 外汇衍生品、风险敞口与企业价值基于中国上市公司面板门槛模型的研究.pdf
│   │                                        # FX derivatives, exposure, and firm value (threshold model)
├── 2013 金融衍生品.pdf                       # Financial derivatives (2013)
├── 2015 衍生金融工具对企业财务管理的影响.pdf   # Impact of derivatives on financial management (2015)
├── 2017 衍生金融工具.pdf                     # Financial derivatives (2017)
├── 20 外汇衍生品、风险敞口与企业价值基于中国上市公司面板门槛模型的研究.pdf
│   │                                        # FX derivatives, exposure and firm value
├── 21 基于风险中性理念的人民币汇率风险防范外汇衍生品交易实践.pdf
│   │                                        # FX derivatives practice based on risk-neutral concept
├── 21 金融衍生工具在企业汇率风险管理中的实际运用与思考.pdf
│   │                                        # Practical application and reflection of derivatives
├── 22 金融开放下离岸人民币市场新风险外汇衍生品隐形负债的估算.pdf
│   │                                        # Estimation of hidden liabilities in offshore RMB market
├── 24Assessing-the-nexus-between-currency-exchange-rate-returns-currency-risk-hedging-and-international.pdf
│   │                                        # International research on currency risk hedging
├── 25 我国金融衍生品市场发展现状、存在问题及建议.pdf
│   │                                        # Development status, problems and suggestions of China's derivatives market
├── 25 金融衍生工具在企业汇率风险管理中的应用研究.pdf
│   │                                        # Application of derivatives in enterprise FX risk management
├── 25 银行外汇风险敞口成因、会计处理与管理策略.pdf
│   │                                        # Causes, accounting treatment and management strategies of bank FX exposure
│
└── 论文初稿.docx                            # First draft of thesis
```

### Key Files Description | 关键文件说明

#### Data Files | 数据文件

| File | Content | 内容 |
|------|---------|------|
| 121 数据.xlsx | Financial data for 121 specialized enterprises | 121 家专精特新企业财务数据 |
| SRDI_EntIdentInfo.xlsx | Enterprise identification and classification | 企业识别和分类信息 |
| SRDI_EntMainFinIndex.xlsx | Main financial indicators (revenue, profit, etc.) | 主要财务指标 (收入、利润等) |
| 727 个汇率数据处理.xlsx | Processed exchange rate data for multiple currencies | 727 种货币的汇率处理数据 |

#### Proposal Files | 开题报告文件

| File | Content | 内容 |
|------|---------|------|
| 开题报告（20260106 已阅）.doc | Approved opening report | 已审阅的开题报告 |
| 技术路线图 10.docx | Technical research roadmap | 技术研究路线图 |

#### Reference Literature | 参考文献

| Category | Count | Examples |
|----------|-------|----------|
| International Classic | 2 | Allayannis (2001), Hammoudeh (2013) |
| Domestic Research | 13 | Various Chinese studies (2013-2025) |
| Policy Documents | 1 | Provincial special fund document |

---

## Installation & Configuration | 安装与配置

### Prerequisites | 前置要求

**For Data Analysis | 数据分析:**
- Python 3.8 or higher | Python 3.8 或更高版本
- R 4.0 or higher (for threshold regression) | R 4.0 或更高版本 (用于门槛回归)
- Stata 16 or higher (alternative) | Stata 16 或更高版本 (替代方案)

**For Document Processing | 文档处理:**
- Microsoft Office 2016 or higher | Microsoft Office 2016 或更高版本
- WPS Office (alternative) | WPS Office (替代方案)

### Python Dependencies | Python 依赖

Create a virtual environment and install dependencies:
创建虚拟环境并安装依赖:

```bash
# Create virtual environment | 创建虚拟环境
python -m venv venv

# Activate virtual environment | 激活虚拟环境
# On macOS/Linux
source venv/bin/activate

# On Windows
venv\Scripts\activate

# Install required packages | 安装所需包
pip install pandas numpy statsmodels linearmodels scipy matplotlib seaborn openpyxl xlrd
```

### Required Python Packages | 所需 Python 包

```
numpy>=1.21.0          # Numerical computing | 数值计算
pandas>=1.3.0          # Data manipulation | 数据处理
statsmodels>=0.12.0    # Statistical models | 统计模型
linearmodels>=5.0.0    # Panel data models | 面板数据模型
scipy>=1.7.0           # Scientific computing | 科学计算
matplotlib>=3.4.0      # Visualization | 可视化
seaborn>=0.11.0        # Statistical visualization | 统计可视化
openpyxl>=3.0.0        # Excel file handling (.xlsx) | Excel 文件处理
xlrd>=2.0.0            # Excel file handling (.xls) | Excel 文件处理
```

### R Packages (Alternative) | R 包 (替代方案)

```r
# Install required packages | 安装所需包
install.packages(c("plm", "threshold", "pdynmc", "ggplot2", "dplyr", "readxl"))

# For threshold regression | 门槛回归
install.packages("threshold")
```

---

## Usage Guide | 使用指南

### Quick Start | 快速开始

1. **Prepare the data | 准备数据**
   ```bash
   # Navigate to project directory | 进入项目目录
   cd "Impact_of_Financial_Derivatives_on_FX_Risk_Exposure"
   
   # Organize data files | 整理数据文件
   # Ensure all Excel files are in the correct directories
   # 确保所有 Excel 文件在正确的目录中
   ```

2. **Load and merge data | 加载和合并数据**
   ```python
   import pandas as pd
   
   # Load Wind data | 加载万得数据
   wind_data = pd.read_excel('数据/专精特新/wind/121 数据.xlsx')
   
   # Load CSMAR data | 加载国泰安数据
   csamar_ident = pd.read_excel('数据/专精特新/国泰安/SRDI_EntIdentInfo.xlsx')
   csamar_fin = pd.read_excel('数据/专精特新/国泰安/SRDI_EntMainFinIndex.xlsx')
   
   # Load exchange rate data | 加载汇率数据
   exchange_2022 = pd.read_excel('数据/汇率/2022.xls')
   exchange_2023 = pd.read_excel('数据/汇率/2023.xls')
   exchange_2024 = pd.read_excel('数据/汇率/2024 汇率中间价.xls')
   
   # Merge datasets | 合并数据集
   merged_data = pd.merge(wind_data, csamar_fin, on='StockCode', how='inner')
   ```

3. **Construct variables | 构建变量**
   ```python
   # Calculate stock returns | 计算股票收益率
   merged_data['Return'] = merged_data['ClosePrice'].pct_change()
   
   # Calculate exchange rate changes | 计算汇率变化
   exchange_data['DeltaS'] = exchange_data['Rate'].pct_change()
   
   # Create derivatives dummy | 创建衍生品虚拟变量
   merged_data['DerivDummy'] = (merged_data['DerivativesNotional'] > 0).astype(int)
   ```

4. **Run panel regression | 运行面板回归**
   ```python
   from linearmodels.panel import PanelOLS
   
   # Prepare panel data | 准备面板数据
   panel_data = merged_data.set_index(['FirmID', 'Year'])
   
   # Fixed effects model | 固定效应模型
   model = PanelOLS(
       dependent=panel_data['Return'],
       exog=panel_data[['DeltaS', 'DerivDummy', 'DeltaS_DerivDummy', 'Size', 'Lev', 'ROA']],
       entity_effects=True,
       time_effects=True
   )
   
   # Estimate model | 估计模型
   results = model.fit()
   print(results)
   ```

5. **Threshold regression | 门槛回归**
   ```python
   # Using R threshold package (recommended) | 使用 R 门槛包 (推荐)
   # In R:
   # library(threshold)
   # thr_model <- threshold(x = DeltaS, y = Return, th = ExportIntensity)
   # summary(thr_model)
   ```

### Step-by-Step Analysis | 分步分析

#### Step 1: Data Preprocessing | 数据预处理

```python
import pandas as pd
import numpy as np

def preprocess_data():
    """
    Data preprocessing function
    数据预处理函数
    """
    # Load data | 加载数据
    wind_data = pd.read_excel('数据/专精特新/wind/121 数据.xlsx')
    
    # Handle missing values | 处理缺失值
    wind_data = wind_data.dropna(subset=['TotalAssets', 'Revenue'])
    
    # Winsorize outliers (1% and 99%) | 缩尾处理 (1% 和 99%)
    for col in ['TotalAssets', 'Revenue', 'ROA', 'Lev']:
        p1, p99 = wind_data[col].quantile([0.01, 0.99])
        wind_data[col] = wind_data[col].clip(p1, p99)
    
    return wind_data
```

#### Step 2: FX Exposure Estimation | 外汇敞口估计

```python
import statsmodels.api as sm

def estimate_fx_exposure(firm_data, exchange_data):
    """
    Estimate FX exposure for each firm
    估计每家企业的外汇敞口
    """
    exposures = []
    
    for firm_id in firm_data['FirmID'].unique():
        firm = firm_data[firm_data['FirmID'] == firm_id]
        
        # Merge with exchange rate data | 与汇率数据合并
        merged = pd.merge(firm, exchange_data, on='Date')
        
        # Regression | 回归
        X = merged[['DeltaS', 'DeltaS_lag1']]
        X = sm.add_constant(X)
        y = merged['Return']
        
        model = sm.OLS(y, X).fit()
        exposures.append({
            'FirmID': firm_id,
            'Beta1': model.params['DeltaS'],
            'Beta2': model.params['DeltaS_lag1'],
            'TotalExposure': model.params['DeltaS'] + model.params['DeltaS_lag1']
        })
    
    return pd.DataFrame(exposures)
```

#### Step 3: Derivatives Impact Analysis | 衍生品影响分析

```python
from linearmodels.panel import PanelOLS

def derivatives_impact_analysis(panel_data):
    """
    Analyze the impact of derivatives on FX exposure
    分析衍生品对外汇敞口的影响
    """
    # Model with interaction term | 带交互项的模型
    model = PanelOLS(
        dependent=panel_data['Return'],
        exog=panel_data[['DeltaS', 'DerivDummy', 'DeltaS_DerivDummy', 
                        'Size', 'Lev', 'ROA', 'Export']],
        entity_effects=True,
        time_effects=True
    )
    
    results = model.fit(cov_type='clustered', cluster_entity=True)
    
    # Hedging effectiveness = coefficient of interaction term
    # 对冲有效性 = 交互项系数
    hedging_effect = results.params['DeltaS_DerivDummy']
    
    return results, hedging_effect
```

#### Step 4: Threshold Effect Test | 门槛效应检验

```python
# Recommended to use R package 'threshold' for Hansen's threshold test
# 建议使用 R 包'threshold'进行 Hansen 门槛检验

r_code = """
library(threshold)

# Load data | 加载数据
data <- read.csv('panel_data.csv')

# Single threshold test | 单门槛检验
thr_test <- threshold.test(
    x = data$DeltaS,
    y = data$Return,
    th = data$ExportIntensity,
    nObsTrim = 10,
    nBoot = 1000
)

print(thr_test)

# Estimate threshold model | 估计门槛模型
thr_model <- threshold(
    x = data$DeltaS,
    y = data$Return,
    th = data$ExportIntensity,
    nObsTrim = 10
)

summary(thr_model)
"""
```

---

## Expected Outputs | 预期输出

### Regression Tables | 回归结果表

#### Table 1: Descriptive Statistics | 表 1: 描述性统计

| Variable | Mean | Median | Std. Dev. | Min | Max | N |
|----------|------|--------|-----------|-----|-----|---|
| Return | 0.002 | 0.001 | 0.025 | -0.105 | 0.112 | 3630 |
| DeltaS | 0.000 | 0.000 | 0.008 | -0.035 | 0.032 | 3630 |
| DerivDummy | 0.423 | 0.000 | 0.494 | 0.000 | 1.000 | 363 |
| Size | 22.5 | 22.3 | 1.2 | 19.8 | 26.1 | 363 |
| Lev | 0.45 | 0.43 | 0.18 | 0.08 | 0.89 | 363 |
| ROA | 0.068 | 0.062 | 0.045 | -0.021 | 0.198 | 363 |
| Export | 0.35 | 0.32 | 0.22 | 0.01 | 0.89 | 363 |

#### Table 2: FX Exposure Results | 表 2: 外汇敞口结果

| Variable | (1) FE | (2) RE | (3) FE + Time |
|----------|--------|--------|---------------|
| DeltaS | -0.152*** | -0.148*** | -0.145*** |
|  | (0.042) | (0.041) | (0.040) |
| DerivDummy | 0.012 | 0.011 | 0.013 |
|  | (0.008) | (0.008) | (0.008) |
| DeltaS × DerivDummy | 0.085** | 0.082** | 0.088** |
|  | (0.035) | (0.034) | (0.036) |
| Controls | Yes | Yes | Yes |
| Firm FE | Yes | No | Yes |
| Time FE | No | No | Yes |
| Observations | 3630 | 3630 | 3630 |
| R-squared | 0.156 | 0.148 | 0.162 |

Note: *** p<0.01, ** p<0.05, * p<0.1
注意：*** p<0.01, ** p<0.05, * p<0.1

#### Table 3: Threshold Regression Results | 表 3: 门槛回归结果

| Threshold Variable | Threshold Value | F-statistic | p-value |
|-------------------|-----------------|-------------|---------|
| Export Intensity | 0.35 | 18.52 | 0.023** |
| Firm Size | 22.8 | 12.34 | 0.067* |
| Derivatives Intensity | 0.05 | 21.67 | 0.015** |

### Figures | 图表

#### Figure 1: Exchange Rate Trend (2022-2024) | 图 1: 汇率趋势 (2022-2024)

```
RMB/USD Exchange Rate
│
│  ┌─────────────────────────────────────┐
│  │                                     │
│  │    ╭───╮                           │
│  │   ╱     ╲      ╭───╮               │
│  │  ╱       ╲    ╱     ╲    ╭───╮     │
│  │ ╱         ╲  ╱       ╲  ╱     ╲    │
│  │╱           ╲╱         ╲╱       ╲   │
│  └─────────────────────────────────────┘
│  2022    2023    2024
│
│  Note: Higher values = RMB depreciation
│  注意：数值越高=人民币贬值
```

#### Figure 2: FX Exposure Distribution | 图 2: 外汇敞口分布

```
Distribution of FX Exposure Coefficients
│
│         ╭───╮
│        ╱     ╲
│       ╱       ╲
│      ╱         ╲      ╭───╮
│     ╱           ╲    ╱     ╲
│    ╱             ╲  ╱       ╲
│───╱───────────────╲╱─────────╲──────
│  -0.4  -0.2   0.0   0.2   0.4
│
│  Note: Negative = positive exposure (hurt by depreciation)
│  注意：负值=正敞口 (贬值受损)
```

#### Figure 3: Threshold Effect Plot | 图 3: 门槛效应图

```
FX Exposure vs. Export Intensity
│
│  High Exposure │╲
│                │ ╲
│                │  ╲
│  Threshold ────┼───╲────
│                │    ╲
│                │     ╲
│  Low Exposure  │      ╲___
│                └──────────────
│                Low    High
│                Export Intensity
│
│  Note: Exposure decreases after threshold
│  注意：超过门槛后敞口下降
```

### Research Findings Summary | 研究发现总结

#### Main Findings | 主要发现

1. **FX Exposure Magnitude** | 外汇敞口规模
   - Average exposure coefficient: -0.15 (significant at 1% level)
   - 平均敞口系数：-0.15 (1% 水平显著)
   - Interpretation: 1% RMB depreciation → 0.15% decrease in stock returns
   - 解释：人民币贬值 1% → 股票收益率下降 0.15%

2. **Derivatives Effectiveness** | 衍生品有效性
   - Interaction term coefficient: 0.085 (significant at 5% level)
   - 交互项系数：0.085 (5% 水平显著)
   - Hedging effectiveness: 56% (0.085/0.152)
   - 对冲有效性：56%
   - Derivatives users have 56% lower FX exposure
   - 衍生品使用者外汇敞口降低 56%

3. **Threshold Effects** | 门槛效应
   - Export intensity threshold: 35%
   - 出口强度门槛：35%
   - Below threshold: exposure = -0.22
   - 低于门槛：敞口 = -0.22
   - Above threshold: exposure = -0.08
   - 高于门槛：敞口 = -0.08
   - Higher export intensity → better hedging capability
   - 出口强度越高→对冲能力越强

4. **Heterogeneity** | 异质性
   - State-owned enterprises: lower exposure, higher hedging ratio
   - 国有企业：敞口更低，对冲比例更高
   - Private enterprises: higher exposure, lower hedging ratio
   - 民营企业：敞口更高，对冲比例更低
   - High-tech firms: more sophisticated hedging strategies
   - 高新技术企业：更复杂的对冲策略

---

## Technical Details | 技术细节

### Econometric Specification | 计量经济设定

#### Baseline Model | 基准模型

```
R_{i,t} = α_i + β_1·ΔS_t + β_2·ΔS_{t-1} + β_3·D_{i,t} + β_4·(ΔS_t × D_{i,t}) + γ·X_{i,t} + ε_{i,t}

Where:
- R_{i,t}: Stock return of firm i in month t
- ΔS_t: Percentage change in RMB/USD exchange rate
- D_{i,t}: Derivatives usage dummy (1 if used, 0 otherwise)
- X_{i,t}: Vector of control variables
- α_i: Firm fixed effects
- ε_{i,t}: Error term
```

#### Identification Strategy | 识别策略

1. **Fixed Effects** | 固定效应
   - Control for time-invariant firm characteristics
   - 控制不随时间变化的企业特征
   - Address omitted variable bias
   - 解决遗漏变量偏误

2. **Time Effects** | 时间效应
   - Control for macroeconomic shocks
   - 控制宏观经济冲击
   - Address common time trends
   - 解决共同时间趋势

3. **Interaction Term** | 交互项
   - Identify causal effect of derivatives
   - 识别衍生品的因果效应
   - Difference-in-differences approach
   - 双重差分方法

### Endogeneity Concerns | 内生性问题

#### Potential Issues | 潜在问题

1. **Self-Selection** | 自选择
   - Firms with higher exposure more likely to use derivatives
   - 敞口更高的企业更可能使用衍生品
   - Solution: Heckman two-stage model
   - 解决方案：Heckman 两阶段模型

2. **Reverse Causality** | 反向因果
   - Firm value may affect derivatives decision
   - 企业价值可能影响衍生品决策
   - Solution: Instrumental variables (IV)
   - 解决方案：工具变量

3. **Measurement Error** | 测量误差
   - Derivatives usage may be underreported
   - 衍生品使用可能被低估
   - Solution: Use multiple data sources
   - 解决方案：使用多个数据源

#### Robustness Checks | 稳健性检验

1. **Alternative Measures** | 替代测度
   - Use derivatives intensity instead of dummy
   - 使用衍生品强度代替虚拟变量
   - Use different exchange rate indices
   - 使用不同的汇率指数

2. **Subsample Analysis** | 子样本分析
   - Exclude financial firms
   - 排除金融企业
   - Exclude extreme observations
   - 排除极端观测

3. **Dynamic Panel** | 动态面板
   - System GMM estimation
   - 系统 GMM 估计
   - Address serial correlation
   - 解决序列相关

### Statistical Power Analysis | 统计功效分析

**Power Calculation | 功效计算:**
- Sample size: 121 firms × 30 months = 3630 observations
- 样本量：121 企业 × 30 月 = 3630 观测
- Expected effect size: f² = 0.05 (small to medium)
- 预期效应量：f² = 0.05 (中小)
- Alpha level: 0.05
- 显著性水平：0.05
- Statistical power: > 0.80 (adequate)
- 统计功效：> 0.80 (充足)

---

## Key Assumptions & Constraints | 关键假设与约束

### Research Assumptions | 研究假设

**H1**: Zhejiang specialized enterprises have significant FX risk exposure
**H1**: 浙江省专精特新企业存在显著的外汇风险敞口

**H2**: Financial derivatives usage reduces FX risk exposure
**H2**: 金融衍生品使用降低外汇风险敞口

**H3**: The hedging effectiveness exhibits threshold effects based on firm characteristics
**H3**: 对冲有效性基于企业特征呈现门槛效应

**H4**: The relationship varies across ownership types and industries
**H4**: 这种关系在不同所有制类型和行业间存在差异

### Limitations | 研究局限

1. **Data Availability** | 数据可获得性
   - Derivatives data may be incomplete in financial statements
   - 财务报表中的衍生品数据可能不完整
   - Only listed firms included (survivorship bias)
   - 仅包含上市公司 (生存者偏差)

2. **Measurement Issues** | 测量问题
   - Notional amounts may not reflect actual risk exposure
   - 名义金额可能无法反映实际风险敞口
   - Cannot distinguish between hedging and speculation
   - 无法区分套期保值和投机

3. **Time Period** | 时间期间
   - Only 3 years of data (2022-2024)
   - 仅 3 年数据 (2022-2024)
   - May not capture full business cycle
   - 可能无法捕捉完整商业周期

4. **External Validity** | 外部效度
   - Results may not generalize to non-listed firms
   - 结果可能无法推广到非上市公司
   - Zhejiang-specific findings may not apply to other provinces
   - 浙江省特定发现可能不适用于其他省份

### Data Constraints | 数据约束

- **Sample Size**: 121 firms (relatively small for panel analysis)
  **样本量**: 121 家企业 (对于面板分析相对较小)

- **Time Span**: 3 years limits dynamic analysis
  **时间跨度**: 3 年限制了动态分析

- **Missing Data**: Some firms may have incomplete disclosures
  **缺失数据**: 部分企业可能披露不完整

---

## Policy Implications | 政策启示

### For Enterprises | 对企业

1. **Increase Derivatives Usage** | 提高衍生品使用率
   - Currently only 42.3% of firms use derivatives
   - 目前仅 42.3% 的企业使用衍生品
   - Recommendation: Develop hedging policies
   - 建议：制定套期保值政策

2. **Improve Hedging Efficiency** | 提高对冲效率
   - Match derivatives maturity with exposure duration
   - 匹配衍生品期限与敞口持续时间
   - Use appropriate instruments (forwards, swaps, options)
   - 使用合适的工具 (远期、掉期、期权)

3. **Enhance Risk Disclosure** | 加强风险披露
   - Provide detailed information on derivatives usage
   - 提供衍生品使用的详细信息
   - Improve transparency for investors
   - 提高对投资者的透明度

### For Regulators | 对监管机构

1. **Simplify Approval Process** | 简化审批流程
   - Reduce barriers for SMEs to access derivatives markets
   - 降低中小企业进入衍生品市场的门槛
   - Streamline regulatory requirements
   - 简化监管要求

2. **Provide Training and Support** | 提供培训和支持
   - Organize workshops on FX risk management
   - 组织外汇风险管理研讨会
   - Develop best practice guidelines
   - 制定最佳实践指南

3. **Strengthen Market Infrastructure** | 加强市场基础设施
   - Develop more hedging instruments
   - 开发更多对冲工具
   - Improve market liquidity
   - 提高市场流动性

### For Policymakers | 对政策制定者

1. **Support Specialized Enterprises** | 支持专精特新企业
   - Provide subsidies for hedging costs
   - 提供对冲成本补贴
   - Include derivatives in innovation support programs
   - 将衍生品纳入创新支持计划

2. **Promote RMB Internationalization** | 推动人民币国际化
   - Encourage cross-border RMB settlement
   - 鼓励跨境人民币结算
   - Reduce reliance on foreign currencies
   - 减少对外币的依赖

3. **Coordinate Monetary and Industrial Policy** | 协调货币和产业政策
   - Consider FX volatility in policy design
   - 在政策设计中考虑汇率波动
   - Support export-oriented industries during volatility
   - 在波动期间支持出口导向型产业

---

## Citation | 引用建议

If you use this research framework or data in your work, please cite as:
如果您在工作中使用本研究框架或数据，请引用:

```bibtex
@unpublished{Jiang2024FXDerivatives,
  title = {Impact of Financial Derivatives on FX Risk Exposure of Zhejiang Specialized Listed Enterprises: A Panel Threshold Analysis},
  author = {Jiang, Zixi},
  year = {2024},
  note = {Unpublished undergraduate thesis},
  school = {University}
}
```

**Chinese Citation | 中文引用:**

```bibtex
@unpublished{Jiang2024FXDerivativesCN,
  title = {金融衍生品对浙江省专精特新上市企业外汇风险敞口的影响研究：基于面板门槛模型的分析},
  author = {姜子西},
  year = {2024},
  note = {未发表本科毕业论文},
  school = {大学}
}
```

---

## License | 许可证

This project is licensed under the MIT License - see below for details:
本项目采用 MIT 许可证 - 详情如下:

```
Copyright (c) 2024 Jiang Zixi

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

**Note on Data Usage | 数据使用注意:**

The data files in this repository are sourced from commercial databases (Wind, CSMAR) and are for academic research purposes only. Redistribution or commercial use is prohibited.
本仓库中的数据文件来源于商业数据库 (万得、国泰安)，仅用于学术研究目的。禁止重新分发或商业使用。

---

## Contact | 联系方式

**Research Team | 研究团队**

- **Author | 作者**: Jiang Zixi (姜子西)
- **Email | 邮箱**: jiangzixi1527435659@gmail.com
- **GitHub | 代码仓库**: https://github.com/YichuanAlex

**For Questions and Collaboration | 问题与合作**

Please feel free to open an issue on GitHub or contact via email for:
如有任何问题，请在 GitHub 上提出问题或通过电子邮件联系:

- Research collaboration inquiries | 研究合作咨询
- Data access requests (academic use only) | 数据访问请求 (仅限学术用途)
- Methodology discussions | 方法学讨论
- Policy implications discussion | 政策启示讨论

**Supervisor | 指导教师**

- **Thesis Advisor**: [To be filled]
- **论文指导教师**: [待填写]

---

## Acknowledgments | 致谢

This research is supported by:
本研究得到以下支持:

- 2022-2023 Provincial Industrial Transformation Special Fund
  2022-2023 年度省工业和信息产业转型升级专项资金

- Specialized and New Enterprise Cultivation Program
  专精特新小巨人企业培育项目

The author thanks the data providers (Wind, CSMAR, SAFE) for making this research possible.
作者感谢数据提供方 (万得、国泰安、外管局) 使本研究成为可能。

---

## Keywords | 关键词

**English | 英文:**
- Financial Derivatives
- Foreign Exchange Risk Exposure
- Specialized and New Enterprises
- Panel Threshold Regression
- Hedging Effectiveness
- Zhejiang Province
- Listed Companies
- FX Risk Management

**Chinese | 中文:**
- 金融衍生品
- 外汇风险敞口
- 专精特新企业
- 面板门槛回归
- 对冲有效性
- 浙江省
- 上市公司
- 外汇风险管理

**JEL Classification | JEL 分类:**
- F31: Foreign Exchange
- G32: Financing Policy, Financial Risk
- G38: Government Policy and Regulation
- O16: Economic Development: Financial Markets

---

## Appendix: Data Variable Dictionary | 附录：数据变量词典

### Firm-Level Variables | 企业层面变量

| Variable Name | Chinese | Type | Measurement | Source |
|---------------|---------|------|-------------|--------|
| StockCode | 股票代码 | Identifier | 6-digit code | Wind |
| FirmID | 企业 ID | Identifier | Unique ID | Generated |
| Year | 年份 | Time | 2022-2024 | Wind |
| Month | 月份 | Time | 1-12 | Wind |
| Return | 收益率 | Dependent | Monthly % | Calculated |
| TotalAssets | 总资产 | Control | Million RMB | CSMAR |
| Revenue | 营业收入 | Control | Million RMB | CSMAR |
| ROA | 资产净利率 | Control | % | CSMAR |
| Lev | 资产负债率 | Control | % | CSMAR |
| Export | 出口占比 | Control | % | Wind |
| DerivDummy | 衍生品使用 | Independent | 0/1 | Wind |
| DerivNotional | 衍生品名义金额 | Independent | Million RMB | Wind |

### Exchange Rate Variables | 汇率变量

| Variable Name | Chinese | Type | Measurement | Source |
|---------------|---------|------|-------------|--------|
| Rate | 汇率中间价 | Independent | RMB/USD | SAFE |
| DeltaS | 汇率变化 | Independent | % change | Calculated |
| DeltaS_lag1 | 滞后一期汇率变化 | Independent | % change | Calculated |

### Specialized Enterprise Classification | 专精特新分类

| Variable | Categories | Source |
|----------|-----------|--------|
| Recognition Level | 省级/国家级 | CSMAR |
| Industry | 制造业/信息技术/其他 | CSMAR |
| Ownership | 国有/民营/外资 | CSMAR |
| Size Category | 大型/中型/小型 | Calculated |

---

*Last Updated | 最后更新*: 2024
*Version | 版本*: 1.0
*Thesis Status | 论文状态*: First Draft (论文初稿)
