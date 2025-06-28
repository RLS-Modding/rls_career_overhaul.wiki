# 💰 Vehicle Values & Depreciation

The vehicle value system determines how much your cars are worth based on age, mileage, condition, modifications, and history. Understanding depreciation mechanics helps you make informed purchasing and selling decisions.

## 📊 Overview

Vehicle values in RLS Career Overhaul follow realistic depreciation patterns with multiple factors affecting final worth. The system considers everything from basic wear to accident history, creating a dynamic economy where vehicle maintenance and care directly impact your financial success.

### Key Factors
- **Age-Based Depreciation**: Year-over-year value loss with power considerations
- **Mileage Impact**: Kilometer-driven effects on overall value
- **Part Condition**: Individual component wear and replacement value
- **Modification History**: Added/removed parts affect total worth
- **Reputation Bonuses**: Car meet performance increases value
- **Accident Penalties**: Crash history reduces resale value
- **Repair Requirements**: Broken parts subtract from total value

## 🏎️ Age-Based Depreciation

### Power Factor System
Vehicle depreciation varies significantly based on engine power, with high-performance cars maintaining value better than economy vehicles.

#### **Power Categories**
- **Economy Cars**: <275 HP (additional 2.5% annual depreciation)
- **Standard Cars**: 275-400 HP (baseline depreciation)
- **Performance Cars**: >400 HP (reduced depreciation rates)

#### **Depreciation Schedule**

| Vehicle Age | Standard Depreciation | High-Power Bonus | Economy Penalty |
|-------------|----------------------|------------------|-----------------|
| **Year 1** | 15% ÷ PowerFactor | Reduced Loss | +2.5% Additional |
| **Year 2** | 10% ÷ PowerFactor | Better Retention | +2.5% Additional |
| **Years 3-12** | 5% × exp(-0.15×(year-2)) ÷ PowerFactor | Exponential Decay | +2.5% Additional |
| **Years 13-20** | +1% × exp(0.03×(year-12)) × PowerFactor | **Appreciation** | Still Depreciating |
| **Years 21-30** | +1.5% × exp(0.01×(year-20)) × PowerFactor | **Strong Gains** | Minimal Gains |
| **Years 31+** | -1% × exp(-0.05×(year-30)) ÷ PowerFactor | Slight Decline | Continued Loss |

### **Power Factor Formula**
```
Power Factor = Vehicle HP ÷ 300
```

#### **Appreciation Zone (Years 13-30)**
High-performance vehicles (>300 HP) can actually **increase** in value during their classic car years, while economy cars continue depreciating.

**Example Scenarios:**
- **500 HP Sports Car**: Gains value from years 13-30
- **150 HP Economy Car**: Loses value every year
- **300 HP Standard Car**: Minimal changes in classic years

## 🛣️ Mileage Depreciation

### Distance-Based Value Loss
Every kilometer driven reduces vehicle value through a linear depreciation system.

#### **Mileage Formula**
```
Value Loss = Base Value × (Mileage ÷ 1000) × 0.0000025
```

#### **Practical Examples**

| Mileage | $50,000 Car Loss | $20,000 Car Loss | Percentage |
|---------|------------------|------------------|------------|
| **10,000 km** | $1,250 | $500 | 2.5% |
| **50,000 km** | $6,250 | $2,500 | 12.5% |
| **100,000 km** | $12,500 | $5,000 | 25% |
| **200,000 km** | $25,000 | $10,000 | 50% |

### **Scrap Value Protection**
No vehicle can depreciate below **50%** of its age-adjusted value, ensuring even high-mileage cars retain some worth.

## 🔧 Part Condition & Values

### Individual Part Depreciation
Each vehicle component depreciates independently based on its mileage and condition.

#### **Part Value Formula**
For parts with >50 miles (80 km):
```
Part Value = Base Value × 0.75 × (0.99^(miles_over_50 ÷ 1500))
```

#### **Minimum Value Protection**
- **Floor**: 10% of original part value
- **Hardcore Mode**: 66% of calculated depreciated value
- **Protection**: Prevents parts from becoming worthless

#### **Condition Modifiers**

| Condition | Value Multiplier | Effect |
|-----------|------------------|--------|
| **Primered** | ×0.95 | 5% reduction |
| **Damaged** | Variable | Repair cost deducted |
| **Replaced** | ×0.90 | 10% reduction when resold |

### **Repair Cost Calculation**

#### **Damage Threshold**
- **Repair Needed**: 3+ completely broken parts
- **Part Replacement**: 0% integrity parts must be replaced
- **Labor Time**: 60 seconds per part replaced

#### **Repair Pricing**
- **Normal Mode**: 90% of part value
- **Hardcore Mode**: 125% of part value

## 🏁 Modification Impact

### Added Parts Value
When you modify vehicles, added parts contribute to total value but at reduced rates.

#### **Value Contribution**
- **Original Parts**: 100% of depreciated value
- **Added Parts**: 90% of depreciated value
- **Removed Parts**: Subtracted from total value

#### **Total Vehicle Calculation**
```
Final Value = MAX(Adjusted Base Value, Sum of All Part Values) - Repair Costs
```

### **Major Modification Penalty**
If more than **50%** of original parts are removed, vehicle value defaults to sum of remaining parts only (essentially becoming a "parts car").

## 🏆 Reputation & History Modifiers

### Car Meet Reputation
Vehicle values increase based on car meet performance and reputation.

#### **Reputation Bonus**
```
Value Multiplier = 1 + (Meet Reputation × 0.01)
```

**Example:**
- **+50 Reputation**: +50% value increase
- **+20 Reputation**: +20% value increase
- **+5 Reputation**: +5% value increase

### Accident History
Vehicle accidents permanently reduce value through multiplicative penalties.

#### **Accident Penalties**
- **Normal Mode**: 5% reduction per accident
- **Hardcore Mode**: 10% reduction per accident

#### **Cumulative Effect**
```
Accident Multiplier = (0.95 or 0.90)^Number_of_Accidents
```

**Impact Examples:**
| Accidents | Normal Mode | Hardcore Mode |
|-----------|-------------|---------------|
| **1** | -5% | -10% |
| **2** | -9.75% | -19% |
| **3** | -14.26% | -27.1% |
| **5** | -22.62% | -40.95% |

## 💡 Value Optimization Strategies

### Maximizing Vehicle Worth

#### **Purchase Timing**
1. **Sweet Spot**: 2-5 year old vehicles (past initial depreciation)
2. **Avoid**: Brand new cars (immediate 15% loss)
3. **Consider**: 13-30 year classics for appreciation potential
4. **Target**: High-power vehicles for better retention

#### **Maintenance Strategy**
1. **Prevent Damage**: Avoid accidents and careful driving
2. **Quick Repairs**: Fix damage before it accumulates
3. **Part Quality**: Use quality replacement parts
4. **Meet Participation**: Build reputation for value bonuses

#### **Modification Approach**
1. **Strategic Adds**: High-value performance parts
2. **Avoid Over-Modification**: Keep >50% original parts
3. **Quality Focus**: Premium parts retain value better
4. **Documentation**: Track part history for transparency

### **Selling Optimization**

#### **Timing Considerations**
1. **Before Major Repairs**: Sell before expensive part failures
2. **After Reputation Gains**: Maximize meet bonuses
3. **Mileage Milestones**: Sell before major mileage thresholds
4. **Market Timing**: Consider seasonal demand patterns

#### **Preparation Steps**
1. **Complete Repairs**: Fix all damage before listing
2. **Clean History**: Avoid recent accidents or tickets
3. **Documentation**: Maintain modification records
4. **Reputation Building**: Participate in meets before selling

## 📈 Advanced Valuation Examples

### Scenario Analysis

#### **Example 1: Sports Car Investment**
- **Vehicle**: $80,000 Supercar, 450 HP
- **Age**: 15 years (appreciation zone)
- **Mileage**: 30,000 km
- **Reputation**: +25 meet points
- **Accidents**: 0

**Calculation:**
1. Base depreciation: Potential appreciation due to high power
2. Mileage loss: $80,000 × (30 ÷ 1000) × 0.0000025 = $6,000
3. Meet bonus: +25% value increase
4. **Result**: Potentially worth more than purchase price

#### **Example 2: Economy Car Reality**
- **Vehicle**: $15,000 Compact, 120 HP
- **Age**: 8 years
- **Mileage**: 150,000 km
- **Reputation**: +2 meet points
- **Accidents**: 1

**Calculation:**
1. Age depreciation: Heavy due to low power + economy penalty
2. Mileage loss: $15,000 × (150 ÷ 1000) × 0.0000025 = $5,625
3. Meet bonus: +2% minimal impact
4. Accident penalty: -5% reduction
5. **Result**: Likely worth <$5,000

## ⚠️ Important Considerations

### **Hardcore Mode Effects**
- **Repair Costs**: +39% increase (125% vs 90%)
- **Part Values**: -34% reduction (66% multiplier)
- **Accident Penalties**: Double impact (10% vs 5%)
- **Strategic Impact**: Makes vehicle care much more critical

### **Value Protection Minimums**
- **Absolute Floor**: $500 minimum vehicle value
- **Relative Floor**: 5% of original new value
- **Scrap Protection**: 50% of age-adjusted value
- **Part Minimums**: 10% of original part value

### **System Limitations**
- **Real-Time Updates**: Values change with every modification
- **Accurate Tracking**: System monitors all vehicle interactions
- **No Manipulation**: Values calculated automatically
- **Market Reality**: Reflects realistic automotive depreciation

The vehicle value system rewards careful ownership, strategic modifications, and performance achievements while penalizing neglect and accidents. Understanding these mechanics helps you make informed decisions about vehicle purchases, modifications, and sales timing to maximize your automotive investments. 