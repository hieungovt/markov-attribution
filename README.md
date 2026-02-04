# Markov Chain Marketing Attribution & Channel Optimization

A data science solution for marketing attribution using Markov Chain models and Linear Programming optimization to allocate marketing budgets across channels for maximum ROI.

## 📋 Project Overview

This project implements a **Markov Chain Attribution Model** that analyzes customer journey data to understand how different marketing channels contribute to conversions. It then uses **Linear Programming (LP) optimization** to recommend optimal budget allocation across channels based on attribution weights and business constraints.

### Key Features
- **Markov Chain Attribution**: Calculates channel contribution using removal effect methodology
- **Transition Matrix Analysis**: Models customer journey paths between marketing touchpoints
- **Budget Optimization**: Uses Pyomo + CBC solver to optimize spend allocation
- **Business Constraints**: Supports strategic rules (e.g., minimum Paid Search spend, channel caps)
- **CRISP-DM Methodology**: Follows the Cross-Industry Standard Process for Data Mining

---

## 🗄️ Database

### PostgreSQL Database Structure

The project uses a PostgreSQL database with the following main tables:

| Table | Description |
|-------|-------------|
| `customer_journeys` | Raw customer touchpoint data with journey steps, channels, timestamps, and conversion info |
| `channel_performance` | Channel-level metrics including spend, conversions, and constraints |
| `budget_scenarios` | Optimized budget scenarios with predicted conversions |

### Data Schema

**CUSTOMER_JOURNEYS** (~42,000+ records)
| Column | Type | Description |
|--------|------|-------------|
| customer_id | INT | Unique customer identifier |
| journey_step | INT | Sequential step in customer journey |
| channel | VARCHAR | Marketing channel (paid_search, social, email, display, organic, direct) |
| interaction_timestamp | TIMESTAMP | Time of interaction |
| session_duration_seconds | INT | Duration of session |
| eventually_converted | BOOLEAN | Whether customer converted |
| conversion_value | FLOAT | Value of conversion if applicable |
| customer_segment | VARCHAR | Customer segment (Premium_Shopper, Impulse_Buyer, Research_Heavy, Budget_Conscious) |
| days_since_start | INT | Days since journey began |
| device_type | VARCHAR | Device used (Mobile, Desktop, Tablet) |

**CHANNEL_PERFORMANCE**
| Column | Type | Description |
|--------|------|-------------|
| channel | VARCHAR | Marketing channel name |
| current_monthly_spend | FLOAT | Current monthly budget |
| conversions_attributed | INT | Number of attributed conversions |
| cost_per_conversion | FLOAT | Cost efficiency metric |
| min_monthly_spend | FLOAT | Minimum spend constraint |
| max_monthly_spend | FLOAT | Maximum spend constraint |
| conversion_rate_per_1000 | FLOAT | Conversions per $1000 spent |
| attribution_weight | FLOAT | Markov attribution weight |

---

## 🛠️ Tech Stack

### Core Technologies
| Technology | Purpose |
|------------|---------|
| **Python 3.x** | Primary programming language |
| **PostgreSQL** | Relational database for data storage |
| **Jupyter Notebooks** | Interactive development and analysis |

### Python Libraries
| Library | Purpose |
|---------|---------|
| **pandas** | Data manipulation and analysis |
| **numpy** | Numerical computing and matrix operations |
| **psycopg2** | PostgreSQL database adapter |
| **SQLAlchemy** | SQL toolkit and ORM |
| **Pyomo** | Optimization modeling framework |
| **CBC Solver** | Mixed-integer linear programming solver |
| **python-dotenv** | Environment variable management |
| **ipython-sql** | SQL magic for Jupyter notebooks |

### Development Tools
| Tool | Purpose |
|------|---------|
| **Quarto (.qmd)** | Documentation and reporting |
| **VS Code** | IDE with Jupyter support |
| **Git** | Version control |

---

## 📁 Project Structure

```
final_project/
├── README.md                          # Project documentation
├── .env                               # Environment variables (not tracked)
├── .gitignore                         # Git ignore file
│
├── # --- Core Python Modules ---
├── PostgresAgent.py                   # Database connection and operations class
├── env_setup.py                       # Environment and SQL magic setup
│
├── # --- CRISP-DM Notebooks ---
├── business_understanding.qmd         # Business context and stakeholder analysis
├── data_understanding.ipynb           # EDA and data profiling
├── data_preparation.ipynb             # Data cleaning and transformation
├── etl.ipynb                          # Extract, Transform, Load pipeline
├── modeling.ipynb                     # Markov chain and LP optimization
├── model_evalutaion.ipynb             # Model validation and metrics
├── design_doc.ipynb                   # Deployment architecture design
│
├── # --- Data Files ---
├── CUSTOMER_JOURNEYS.csv              # Customer touchpoint data
├── CHANNEL_PERFORMANCE.csv            # Channel metrics and constraints
├── BUDGET_SCENARIOS.csv               # Optimized budget scenarios
│
├── # --- Model Artifacts ---
├── transition_matrix.csv              # Markov chain transition probabilities
├── markov_attribution_weights.csv     # Computed attribution weights
├── optimized_budget.csv               # Final budget recommendations
│
└── # --- Documentation ---
    └── Markov Chain Marketing Attribution...html  # Project documentation
```

---

## 🔬 Methodology

### 1. Markov Chain Attribution Model

The model treats customer journeys as a **stochastic process** where:
- Each marketing channel is a **state**
- Transitions between channels follow **probability distributions**
- **Conversion** and **Abandonment** are absorbing states

**Key Steps:**
1. Build transition matrix from customer journey sequences
2. Calculate baseline conversion probability using fundamental matrix: `N = (I - Q)^(-1)`
3. Compute **removal effects** by simulating channel removal
4. Normalize removal effects to get attribution weights

### 2. Budget Optimization (Linear Programming)

Using Pyomo with CBC solver to maximize predicted conversions:

**Objective Function:**
```
Maximize: Σ (spend[ch] × conversion_rate[ch] × attribution_weight[ch])
```

**Constraints:**
- Total budget constraint
- Per-channel min/max spend limits
- Paid Search floor ≥ 30% of budget
- Social + Display ≤ 40% of budget

---

## 📊 Final Outcomes

### Attribution Weights (Sample Results)
| Channel | Markov Attribution Weight |
|---------|--------------------------|
| Paid Search | 24.5% |
| Social | 21.8% |
| Organic | 22.0% |
| Display | 16.8% |
| Email | 14.8% |

### Optimized Budget Allocation (Example: $65,000 Budget)
| Channel | Current Spend | Optimized Spend | Change |
|---------|---------------|-----------------|--------|
| Paid Search | $25,000 | $37,000 | +48% |
| Email | $3,000 | $8,000 | +167% |
| Organic | $5,000 | $15,000 | +200% |
| Social | $18,000 | $2,000 | -89% |
| Display | $12,000 | $3,000 | -75% |

### Key Business Outcomes
- **Increased Marketing ROI**: Data-driven budget allocation based on true channel contribution
- **Reduced Wasted Spend**: Identified underperforming channels (Social, Display)
- **Enhanced Understanding**: Clear visibility into customer journey patterns and channel interactions

---

## 🚀 Getting Started

### Prerequisites
- Python 3.8+
- PostgreSQL database
- CBC or GLPK solver installed

### Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/markov-attribution.git
cd markov-attribution
```

2. Install dependencies:
```bash
pip install pandas numpy psycopg2-binary sqlalchemy pyomo python-dotenv ipython-sql
```

3. Install CBC solver:
```bash
# Windows (using conda)
conda install -c conda-forge coincbc

# Linux
sudo apt-get install coinor-cbc
```

4. Create `.env` file with database credentials:
```env
POSTGRES_USER=your_username
POSTGRES_PASSWD=your_password
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_DATABASE=marketing_db
USER=your_username
```

5. Run notebooks in order:
   - `data_understanding.ipynb`
   - `data_preparation.ipynb`
   - `etl.ipynb`
   - `modeling.ipynb`
   - `model_evalutaion.ipynb`

---

## 📄 License

This project is licensed under the MIT License.

---

## 👥 Contributors

- Data Science Team

---

## 📚 References

- [Markov Chains for Attribution Modeling](https://en.wikipedia.org/wiki/Markov_chain)
- [Pyomo Optimization Framework](https://www.pyomo.org/)
- [CRISP-DM Methodology](https://www.datascience-pm.com/crisp-dm-2/)
