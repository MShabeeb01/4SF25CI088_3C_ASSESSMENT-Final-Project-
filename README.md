# Milestone-2: Exploratory Data Analysis (EDA) and Feature Engineering
## Indian Domestic Flight Fare Prediction & Pricing Analysis (`flight_price`)

### 1. Project Overview
This repository contains a complete, reproducible Exploratory Data Analysis (EDA) and Feature Engineering pipeline built on the **Indian Domestic Flight Price Dataset (`flight_price.xlsx` / `flight_price.csv`)**. The project systematically audits data quality issues, uncovers pricing drivers across airlines, routes, layovers, and travel dates, and transforms raw unstructured attributes into 14 validated, leakage-free engineered features ready for downstream machine learning modeling.

---

### 2. Repository Structure
```text
USN_SECTION/
├── flight_price_eda_feature_engineering.ipynb   # Main reproducible Jupyter Notebook (Tasks 1–5)
├── flight_price.csv                             # Original dataset converted to CSV format
├── flight_price.xlsx                            # Original raw Excel dataset
├── flight_price_cleaned_engineered.csv          # Processed dataset with 14 engineered features
└── README.md                                    # Project documentation and setup guide
```

> **Note on Repository Naming:** Ensure your public GitHub repository is named using the required `USN_SECTION` format (e.g., `4SF35CI223_3C`).

---

### 3. Dataset Description & Source
- **Domain:** Aviation, Travel & E-Commerce Dynamic Pricing
- **Source:** Indian Domestic Flight Fare Dataset (March – June 2019)
- **Original Dimensions:** `10,683 rows × 11 columns` (`~7.14 MB` deep memory footprint)
- **Processed Dimensions:** `10,461 rows × 25 columns`

#### Original Attributes
| Column | Data Type | Description |
| :--- | :--- | :--- |
| `Airline` | Categorical | Operating carrier (e.g., Jet Airways, IndiGo, Air India, Vistara, SpiceJet) |
| `Date_of_Journey` | String | Scheduled date of flight departure (`DD/MM/YYYY`) |
| `Source` | Categorical | Origin city (`Delhi`, `Kolkata`, `Banglore`, `Mumbai`, `Chennai`) |
| `Destination` | Categorical | Arrival city (`Cochin`, `Banglore`, `Delhi`, `New Delhi`, `Hyderabad`, `Kolkata`) |
| `Route` | Text | Sequential airport IATA path from origin to destination |
| `Dep_Time` | String | Scheduled local departure time (`HH:MM`) |
| `Arrival_Time` | String | Scheduled local arrival time (`HH:MM` or `HH:MM DD Mon` for overnight flights) |
| `Duration` | String | Total elapsed travel time including layovers (e.g., `7h 25m`) |
| `Total_Stops` | Categorical | Number of intermediate stops (`non-stop`, `1 stop`, `2 stops`, `3 stops`, `4 stops`) |
| `Additional_Info` | Categorical | Fare conditions and service notes (e.g., `In-flight meal not included`) |
| `Price` | Integer | Ticket fare in Indian Rupees (INR) — **Primary Target Variable** |

---

### 4. Methodology

1. **Task 1 — Dataset Selection & Inspection:** Loaded the dataset in Pandas, inspected dimensions, deep memory usage, data types, unique cardinalities, and sample records.
2. **Task 2 — Data Quality Assessment & Cleaning:**
   - Dropped `1` record with missing `Route` and `Total_Stops` (index `9039`).
   - Removed `220` exact duplicate rows (`2.06%` of raw records) to prevent route frequency distortion.
   - Removed `1` physically impossible record (`Mumbai → Hyderabad`, `2 stops` with a duration of `5m`, index `6474`).
   - Standardized inconsistent categorical labels (`'No Info'` $\rightarrow$ `'No info'` in `Additional_Info`; `'New Delhi'` $\rightarrow$ `'Delhi'` in `Destination`).
   - Retained genuine business-class high-fare outliers (`INR 23,017 – 79,512`) and analyzed both raw and $\log(1 + \text{Price})$ distributions.
3. **Task 3 — Exploratory Data Analysis (EDA):**
   - Generated descriptive statistics (mean, median, standard deviation, IQR, skewness) for numerical and categorical columns.
   - Conducted univariate, bivariate, and multivariate visual analyses using histograms, KDE plots, box plots, bar charts, time-series line trajectories, multi-variable scatter plots, and route-by-airline heatmaps.
4. **Task 4 — Feature Engineering:**
   - Created **14 leakage-free features** across temporal, mathematical, ordinal encoding, binning, aggregation, and domain-specific categories.
   - Verified data types, zero missing values, and correlation strength with `Price`.
5. **Task 5 — Final Analysis & Export:**
   - Documented assumptions, limitations, and exported the final processed dataset (`flight_price_cleaned_engineered.csv`).

---

### 5. Key Insights from EDA
1. **Right-Skewed Fare Distribution:** Fares span `INR 1,759` to `INR 79,512` with a mean (`INR 9,026`) noticeably higher than the median (`INR 8,266`), driven by business-class and multi-stop connecting tickets.
2. **Carrier Market Concentration:** **Jet Airways** (`35.4%`), **IndiGo** (`19.5%`), and **Air India** (`16.2%`) represent **71.1%** of all unique domestic flight listings.
3. **One-Stop Dominance:** `1 stop` itineraries account for **53.8%** (`5,625` flights) of inventory, followed by `non-stop` (`33.2%`) and `2 stops` (`12.6%`).
4. **1-to-1 City Corridor Structure:** Departure cities pair cleanly with specific destination hubs (`Delhi → Cochin` represents `41.5%` of flights; `Kolkata → Banglore` `27.3%`; `Banglore → Delhi` `20.8%`).
5. **Layover Price Premium:** Median fares jump from **INR 4,667** (`non-stop`) to **INR 10,262** (`1 stop`, `+119.9%`) and **INR 12,723** (`2 stops`), reflecting longer multi-leg hub connections.
6. **Three-Tier Airline Pricing:** Carriers stratify cleanly into *Luxury/Business* (`Jet Airways Business`, median `INR 54,747`), *Full-Service* (`Jet Airways`, `Multiple carriers`, `Air India`, `Vistara`), and *Low-Cost Carriers* (`IndiGo`, `GoAir`, `Air Asia`, `SpiceJet`).
7. **Early-March Surge Pricing:** Ticket fares peak sharply between March 1–6, 2019 (daily averages exceeding `INR 14,000–16,000`), particularly on `Banglore → Delhi` and `Delhi → Cochin`.
8. **April Off-Peak Dip:** April records the lowest median fares before prices rise again during May–June summer travel.
9. **Duration–Price Correlation:** Total travel time exhibits a strong positive correlation with fare ($r = 0.51$), steepest between short non-stop flights (`< 3h`) and medium layover flights (`3–8h`).
10. **Unbundled Fare Effect:** Listings marked `'In-flight meal not included'` (`18.9%` of records) price noticeably lower than standard full-service fares on identical routes.

---

### 6. Engineered Features Summary (14 Features)
| Feature Name | Category | Description & Rationale |
| :--- | :--- | :--- |
| `Journey_Day` | Date & Time | Day of month (`1–31`) extracted from `Date_of_Journey` |
| `Journey_Month` | Date & Time | Month number (`3–6`) capturing seasonal demand shifts |
| `Journey_DayOfWeek` | Date & Time | Day of week (`0=Mon` to `6=Sun`) capturing business vs. leisure travel |
| `Is_Weekend` | Date & Time | Binary flag (`1` for Fri–Sun, `0` otherwise) |
| `Dep_Hour` | Date & Time | Hour of departure (`0–23`) extracted from `Dep_Time` |
| `Dep_Time_Slot` | Binning / Categorical | Schedule window (`Early Morning`, `Morning`, `Afternoon`, `Evening`, `Night / Red-Eye`) |
| `Is_Overnight_Flight` | Date & Time / Domain | Binary flag (`1` if arrival rolls into the next calendar day) |
| `Duration_Minutes` | Mathematical | Total flight + layover time converted from string to integer minutes |
| `Duration_Category` | Binning | Binned duration (`Short (<3h)`, `Medium (3-8h)`, `Long (8-16h)`, `Ultra-Long (>16h)`) |
| `Stops_Numeric` | Ordinal Encoding | Numeric stop count (`0` to `4`) preserving monotonic layover order |
| `Mins_Per_Leg` | Mathematical / Domain | `Duration_Minutes / (Stops_Numeric + 1)` — average duration per flight segment |
| `Airline_Tier` | Domain Grouping | Groups 12 airlines into `Low-Cost Carrier (LCC)`, `Full-Service Carrier`, and `Premium / Business` |
| `Route_Daily_Frequency` | Aggregation | Daily flight count on the `(Source, Destination, Date_of_Journey)` corridor (leakage-free) |
| `Meal_Excluded_Flag` | Domain Flag | Binary indicator (`1` if `'In-flight meal not included'`, `0` otherwise) |

---

### 7. How to Run the Project
1. **Clone the repository:**
   ```bash
   git clone https://github.com/<your-username>/USN_SECTION.git
   cd USN_SECTION
   ```
2. **Install required Python dependencies:**
   ```bash
   pip install pandas numpy matplotlib seaborn openpyxl jupyter
   ```
3. **Launch and execute the Jupyter Notebook:**
   ```bash
   jupyter notebook flight_price_eda_feature_engineering.ipynb
   ```
   Run all cells (`Kernel -> Restart & Run All`) to reproduce the cleaning report, EDA visualizations, feature validation, and `flight_price_cleaned_engineered.csv`.
