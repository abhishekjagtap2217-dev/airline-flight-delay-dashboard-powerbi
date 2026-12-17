# POWER BI ASSIGNMENT – AIRLINE FLIGHT DELAY ANALYSIS (FULL)

## Objective
Build a complete **4-page interactive Airline Flight Delay Dashboard** in Power BI Desktop.

## Source Files
- `Flights.csv`
- `Airlines.csv`
- `Airports.csv`

## Pages
1. **Executive Overview**
2. **Airline Performance**
3. **Airport & Route Analysis**
4. **Delay Causes & Insights**

## Expected Results
| Metric                        | Value          |
|-------------------------------|----------------|
| Total Flights                 | 60,000         |
| Cancelled Flights             | 1,528          |
| Cancellation Rate             | 2.55%          |
| Delayed Flights               | 15,499         |
| Delay Rate                    | 26.5%          |
| On-Time %                     | 73.5%          |
| Avg Arrival Delay             | 13.8 min       |
| Avg Delay When Delayed        | 53.8 min       |
| Severe Delays (>60 min)       | 4,229 (7.2%)   |
| Best Airline                  | Delta (79.6% on-time) |
| Worst Airline                 | JetBlue (65.2% on-time) |

---

## PART 0 – GLOBAL SETUP

### 1. Load Data
- Open Power BI → **Get Data → Text/CSV**
- Load: `Flights`, `Airlines`, `Airports`

### 2. Transform Data
- `Flight_Date` → **Date**
- `Distance`, `Sched_Dep_Hour`, `Cancelled` → **Whole Number**
- `Dep_Delay`, `Arr_Delay` and the 5 cause columns → **Whole Number**
- Leave blanks as **null** for cancelled flights (do **NOT** replace with 0)
- Text columns → **Text**
- **Close & Apply**

### 3. Create Calendar Table
```dax
Calendar = 
ADDCOLUMNS(
    CALENDAR(DATE(2023,1,1), DATE(2024,12,31)),
    "Year", YEAR([Date]),
    "MonthNumber", MONTH([Date]),
    "MonthName", FORMAT([Date], "MMM"),
    "DayNumber", WEEKDAY([Date], 2),
    "DayName", FORMAT([Date], "ddd")
)
```

- Mark **Calendar** as Date Table
- Sort `MonthName` by `MonthNumber`
- Sort `DayName` by `DayNumber`

### 4. Create Delay Causes Table
```dax
Delay Causes = 
DATATABLE(
    "Cause", STRING,
    "Sort", INTEGER,
    {
        {"Carrier", 1},
        {"Weather", 2},
        {"NAS (Air Traffic)", 3},
        {"Security", 4},
        {"Late Aircraft", 5}
    }
)
```

- Sort `Cause` by `Sort`
- **No relationship** (disconnected table)

### 5. Add Calculated Columns in Flights

**Flight Status**
```dax
Flight Status = 
IF(
    Flights[Cancelled] = 1, "Cancelled",
    IF(Flights[Arr_Delay] >= 15, "Delayed", "On Time")
)
```

**Delay Bucket**
```dax
Delay Bucket = 
SWITCH(
    TRUE(),
    Flights[Cancelled] = 1, "Cancelled",
    Flights[Arr_Delay] < 15, "On Time",
    Flights[Arr_Delay] <= 30, "15-30",
    Flights[Arr_Delay] <= 60, "31-60",
    Flights[Arr_Delay] <= 120, "61-120",
    "120+"
)
```

**Bucket Sort**
```dax
Bucket Sort = 
SWITCH(
    Flights[Delay Bucket],
    "On Time", 1,
    "15-30", 2,
    "31-60", 3,
    "61-120", 4,
    "120+", 5,
    6
)
```

- Sort `Delay Bucket` by `Bucket Sort`

### 6. Relationships
| From                    | To                     | Active | Cardinality     | Direction |
|-------------------------|------------------------|--------|-----------------|-----------|
| Calendar[Date]          | Flights[Flight_Date]   | Yes    | One-to-Many     | Single    |
| Airlines[Airline_Code]  | Flights[Airline_Code]  | Yes    | One-to-Many     | Single    |
| Airports[Airport_Code]  | Flights[Origin]        | Yes    | One-to-Many     | Single    |
| Airports[Airport_Code]  | Flights[Dest]          | No     | One-to-Many     | Single    |

- Hide key columns

---

## PART 1 – DAX MEASURES

```dax
Total Flights = COUNTROWS(Flights)

Cancelled Flights = SUM(Flights[Cancelled])

Operated Flights = [Total Flights] - [Cancelled Flights]

Delayed Flights = 
CALCULATE(
    COUNTROWS(Flights),
    Flights[Cancelled] = 0,
    Flights[Arr_Delay] >= 15
)

On-Time Flights = [Operated Flights] - [Delayed Flights]

On-Time % = DIVIDE([On-Time Flights], [Operated Flights])

Delay Rate % = DIVIDE([Delayed Flights], [Operated Flights])

Cancellation Rate % = DIVIDE([Cancelled Flights], [Total Flights])

Avg Arrival Delay = AVERAGE(Flights[Arr_Delay])

Avg Delay When Delayed = 
CALCULATE(
    AVERAGE(Flights[Arr_Delay]),
    Flights[Arr_Delay] >= 15
)

Severe Delays = 
CALCULATE(
    COUNTROWS(Flights),
    Flights[Arr_Delay] > 60
)

Severe Delay % = DIVIDE([Severe Delays], [Operated Flights])

Total Delay Minutes = 
SUM(Flights[Carrier_Delay]) + 
SUM(Flights[Weather_Delay]) + 
SUM(Flights[NAS_Delay]) + 
SUM(Flights[Security_Delay]) + 
SUM(Flights[Late_Aircraft_Delay])

Industry On-Time % = CALCULATE([On-Time %], ALL(Airlines))

OTP vs Industry = [On-Time %] - [Industry On-Time %]

Airline Rank = 
RANKX(
    ALL(Airlines[Airline_Name]),
    [On-Time %],
    ,
    DESC,
    Dense
)

Best Airline = 
MAXX(
    TOPN(1, VALUES(Airlines[Airline_Name]), [On-Time %], DESC),
    Airlines[Airline_Name]
)

Worst Airline = 
MAXX(
    TOPN(1, VALUES(Airlines[Airline_Name]), [On-Time %], ASC),
    Airlines[Airline_Name]
)

Delay Rate PY = 
CALCULATE(
    [Delay Rate %],
    SAMEPERIODLASTYEAR('Calendar'[Date])
)

Delay Rate YoY = [Delay Rate %] - [Delay Rate PY]

Dest Delay Rate % = 
CALCULATE(
    [Delay Rate %],
    USERELATIONSHIP(Flights[Dest], Airports[Airport_Code])
)

Cause Minutes = 
SWITCH(
    SELECTEDVALUE('Delay Causes'[Cause]),
    "Carrier", SUM(Flights[Carrier_Delay]),
    "Weather", SUM(Flights[Weather_Delay]),
    "NAS (Air Traffic)", SUM(Flights[NAS_Delay]),
    "Security", SUM(Flights[Security_Delay]),
    "Late Aircraft", SUM(Flights[Late_Aircraft_Delay])
)

Delay Color = 
SWITCH(
    TRUE(),
    [Delay Rate %] >= 0.30, "#EF4444",
    [Delay Rate %] >= 0.25, "#F59E0B",
    "#22C55E"
)
```

**Formatting Notes**
- Format `%` measures as **Percentage** (Cancellation Rate with 2 decimals)
- Delay minutes as **Whole Number**

---

## PART 2 – THEME & PAGE SIZE

- **Page Size (all pages):** 1280 × 720 px

### Color Palette
| Element          | Hex Code   |
|------------------|------------|
| Sidebar          | `#0F172A`  |
| Cards            | `#1E293B`  |
| Accent Blue      | `#3B82F6`  |
| High Delay       | `#EF4444`  |
| Medium Delay     | `#F59E0B`  |
| Low Delay        | `#22C55E`  |
| Background       | `#0F172A`  |

---

## PAGE 1 – EXECUTIVE OVERVIEW

**Title:** Airline Flight Delay Dashboard  
**Subtitle:** Executive Overview | 2023–2024

### Coordinates & Sizes (X, Y, Width, Height)

#### SIDEBAR
- Rectangle: `X=0, Y=0, W=180, H=720` | Fill: `#0F172A`
- Logo / Icon (✈): `X=20, Y=18, W=40, H=40`

**Menu Buttons**
| Button                  | X  | Y   | W   | H  | Status  |
|-------------------------|----|-----|-----|----|---------|
| Executive Overview      | 15 | 90  | 150 | 38 | Active  |
| Airline Performance     | 15 | 135 | 150 | 38 |         |
| Airport & Routes        | 15 | 180 | 150 | 38 |         |
| Delay Causes            | 15 | 225 | 150 | 38 |         |

#### HEADER
- Title: `X=200, Y=15, W=500, H=30` | Font: Segoe UI Bold 20pt, Color `#F1F5F9`
- Subtitle: `X=200, Y=45, W=350, H=20` | Font: 11pt, Color `#94A3B8`

#### KPI CARDS (5 cards)
Card Size: `W=195, H=95` | Gap ≈ 12px | Start X = 200

| Card                    | X    | Y  | W   | H  |
|-------------------------|------|----|-----|----|
| Total Flights           | 200  | 75 | 195 | 95 |
| Delayed Flights         | 407  | 75 | 195 | 95 |
| On-Time %               | 614  | 75 | 195 | 95 |
| Cancellation Rate %     | 821  | 75 | 195 | 95 |
| Avg Arrival Delay       | 1028 | 75 | 195 | 95 |

#### CHARTS – ROW 1
| Chart                              | X   | Y   | W   | H   |
|------------------------------------|-----|-----|-----|-----|
| Monthly Delay Trend (Line, legend = Year) | 200 | 185 | 420 | 240 |
| Delay Rate by Day of Week (Column) | 635 | 185 | 300 | 240 |
| Delay Reasons (Donut)              | 950 | 185 | 310 | 240 |

#### CHARTS – ROW 2
| Chart                                      | X   | Y   | W   | H   |
|--------------------------------------------|-----|-----|-----|-----|
| Delay Rate by Departure Hour (Column)      | 200 | 440 | 320 | 230 |
| Delay Rate by Airline Type (Bar)           | 535 | 440 | 340 | 230 |
| Flight Status – On Time / Delayed / Cancelled (Donut) | 890 | 440 | 370 | 230 |

#### KEY INSIGHTS BOX
- `X=200, Y=680, W=1060, H=30`

#### SLICERS (Sidebar)
| Slicer         | X  | Y   | W   | H  |
|----------------|----|-----|-----|----|
| Year           | 15 | 300 | 150 | 55 |
| Month          | 15 | 370 | 150 | 55 |
| Airline        | 15 | 440 | 150 | 55 |
| Airline Type   | 15 | 510 | 150 | 55 |

---

## PAGE 2 – AIRLINE PERFORMANCE

**Title:** Airline Performance Comparison

### Coordinates & Sizes

#### SIDEBAR
Same as Page 1 (`X=0, Y=0, W=180, H=720`)

#### HEADER
- Title: `X=200, Y=15, W=500, H=30`
- Subtitle: `X=200, Y=45, W=350, H=20`

#### KPI CARDS (4 cards)
Card Size: `W=240, H=95`

| Card                          | X   | Y  | W   | H  |
|-------------------------------|-----|----|-----|----|
| Best Airline (On-Time %)      | 200 | 75 | 240 | 95 |
| Worst Airline (On-Time %)     | 455 | 75 | 240 | 95 |
| Industry On-Time %            | 710 | 75 | 240 | 95 |
| Severe Delay %                | 965 | 75 | 240 | 95 |

#### CHARTS – ROW 1
| Chart                              | X   | Y   | W   | H   |
|------------------------------------|-----|-----|-----|-----|
| On-Time % Ranking (Bar, sorted descending) | 200 | 185 | 340 | 230 |
| Avg Delay When Delayed (Bar)       | 555 | 185 | 340 | 230 |
| Cancellation Rate by Airline (Bar) | 910 | 185 | 350 | 230 |

#### CHARTS – ROW 2
| Chart                                      | X   | Y   | W   | H   |
|--------------------------------------------|-----|-----|-----|-----|
| Flights vs Delay Rate (Scatter)            | 200 | 430 | 340 | 230 |
| Airline Scorecard (Table)                  | 555 | 430 | 420 | 230 |
| Delay Rate by Airline Type (Column)        | 990 | 430 | 270 | 230 |

**Airline Scorecard Columns:** Rank | Airline | Flights | On-Time % | OTP vs Industry | Cancel %

#### KEY INSIGHTS BOX
- `X=200, Y=675, W=1060, H=35`

#### SLICERS (Sidebar)
| Slicer         | X  | Y   | W   | H  |
|----------------|----|-----|-----|----|
| Year           | 15 | 300 | 150 | 50 |
| Month          | 15 | 365 | 150 | 50 |
| Airline Type   | 15 | 430 | 150 | 50 |
| Airline        | 15 | 495 | 150 | 50 |

---

## PAGE 3 – AIRPORT & ROUTE ANALYSIS

**Title:** Airport & Route Analysis

### Coordinates & Sizes

#### SIDEBAR
Same as Page 1

#### HEADER
- Title: `X=200, Y=15, W=550, H=30`
- Subtitle: `X=200, Y=45, W=400, H=20`

#### CHARTS – ROW 1
| Chart                                      | X   | Y  | W   | H   |
|--------------------------------------------|-----|----|-----|-----|
| Map – Origin Airports (Bubble map)         | 200 | 80 | 520 | 280 |
| Top 10 Origin Airports by Delay Rate (Bar) | 740 | 80 | 520 | 280 |

#### CHARTS – ROW 2
| Chart                                              | X   | Y   | W   | H   |
|----------------------------------------------------|-----|-----|-----|-----|
| Top 10 Destination Airports by Dest Delay Rate % (Bar) | 200 | 380 | 300 | 250 |
| Busiest Routes with Most Delayed Flights (Bar, Top 10) | 515 | 380 | 300 | 250 |
| Airport Comparison (Table)                         | 830 | 380 | 430 | 250 |

**Airport Comparison Columns:** Airport | City | Flights | Delay Rate % | Avg Delay | Cancel %

#### KEY INSIGHTS BOX
- `X=200, Y=650, W=1060, H=55`

#### SLICERS (Sidebar)
| Slicer         | X  | Y   | W   | H  |
|----------------|----|-----|-----|----|
| Year           | 15 | 300 | 150 | 50 |
| Month          | 15 | 365 | 150 | 50 |
| Airline        | 15 | 430 | 150 | 50 |
| State          | 15 | 495 | 150 | 50 |

---

## PAGE 4 – DELAY CAUSES & INSIGHTS

**Title:** Delay Causes & Strategic Insights

### Coordinates & Sizes

#### SIDEBAR
Same as Page 1

#### HEADER
- Title: `X=200, Y=15, W=550, H=30`
- Subtitle: `X=200, Y=45, W=400, H=20`

#### CHARTS – ROW 1
| Chart                                      | X   | Y  | W   | H   |
|--------------------------------------------|-----|----|-----|-----|
| Delay Minutes by Cause (Bar)               | 200 | 80 | 300 | 280 |
| Delayed Flights by Length of Delay (Column)| 515 | 80 | 300 | 280 |
| Cause Mix by Airline (100% Stacked Bar)    | 830 | 80 | 430 | 280 |

#### CHARTS – ROW 2
| Chart                                      | X   | Y   | W   | H   |
|--------------------------------------------|-----|-----|-----|-----|
| Monthly Delay Minutes by Cause (Line)      | 200 | 380 | 620 | 250 |
| Severe Delay % by Airline (Bar)            | 840 | 380 | 420 | 250 |

#### STRATEGIC RECOMMENDATIONS BOX
- `X=200, Y=650, W=1060, H=55`

#### SLICERS (Sidebar)
| Slicer            | X  | Y   | W   | H  |
|-------------------|----|-----|-----|----|
| Year              | 15 | 300 | 150 | 50 |
| Month             | 15 | 365 | 150 | 50 |
| Airline           | 15 | 430 | 150 | 50 |
| Origin Airport    | 15 | 495 | 150 | 50 |

---

## PART 4 – NAVIGATION BUTTONS

On every page, sidebar menu items should be **Buttons**:
- Action → **Page navigation**

| Button                  | Target Page |
|-------------------------|-------------|
| Executive Overview      | Page 1      |
| Airline Performance     | Page 2      |
| Airport & Routes        | Page 3      |
| Delay Causes            | Page 4      |

**Active button style:**
- Lighter background (`#1E293B`)
- Left blue accent bar (`#3B82F6`)

**Sync Slicers:**  
Sync the **Year**, **Month**, and **Airline** slicers across pages (`View → Sync slicers`).

---

## PART 5 – DESIGN RULES

- Card height = **95 px**
- Chart corner radius = **8–10 px**
- Consistent left margin after sidebar = **200 px**
- Gap between cards/charts = **10–15 px**
- Font: **Segoe UI** throughout
- Sort all bars **descending** by measure
- High Delay Rate ≥ 30% → **Red**
- Medium 25–30% → **Orange**
- Low < 25% → **Green**
- Apply `Delay Color` measure via **Conditional formatting → Field value**
- No overlapping visuals

---

## FINAL CHECKLIST

- [ ] Data imported & cleaned
- [ ] Calendar and Delay Causes tables created
- [ ] Flight Status and Delay Bucket columns added
- [ ] Relationships created (Dest is inactive)
- [ ] Date table marked + sorted
- [ ] All measures created & formatted
- [ ] Page 1 complete with correct coordinates
- [ ] Page 2 complete with correct coordinates
- [ ] Page 3 complete with correct coordinates
- [ ] Page 4 complete with correct coordinates
- [ ] Sidebar navigation working
- [ ] Slicers filtering and synced correctly
- [ ] Colors & spacing match design
- [ ] KPIs show correct values (60,000 / 26.5% / 73.5% etc.)

---

## EXTRA CHECK VALUES (for validation)

| Check Item                          | Expected Value                          |
|-------------------------------------|-----------------------------------------|
| On-Time % by airline                | Delta 79.6, Alaska 79.2, American 73.7, United 73.4, Southwest 71.9, Frontier 67.2, Spirit 67.0, JetBlue 65.2 |
| Lowest-delay airport                | SLC (21.8%)                             |
| Highest-delay airport               | EWR (32.6%)                             |
| Worst weekday                       | Friday (31.6%)                          |
| Worst month                         | July (34.4%), then December (33.8%)     |
| Delay rate by hour                  | 5 AM = 17.5%, 7 PM = 33.0%              |
| Busiest delayed route               | ORD-LAX (112 delayed flights)           |
| Delay minutes share                 | Late Aircraft 33.2%, NAS 27.5%, Carrier 26.8%, Weather 11.5%, Security 1.0% |
| Total delay minutes                 | 832,098                                 |
