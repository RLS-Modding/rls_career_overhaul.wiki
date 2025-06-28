# Marketplace

Sell your vehicles to **300+ different customers** through an advanced marketplace system that analyzes vehicle performance, history, and modifications to generate realistic offers from interested buyers.

## 🏪 Marketplace Overview

The marketplace provides a **sophisticated vehicle trading platform** featuring:
- **Dynamic customer interest** based on vehicle characteristics
- **Performance-based pricing** from racing achievements
- **Real-time offer generation** with expiring deals
- **Comprehensive vehicle analysis** affecting buyer interest
- **Notification system** for new and updated offers

---

## 📋 How to List Vehicles

### Listing Process
**Simple and straightforward**

1. **Access marketplace** via computer or phone app
2. **Select vehicles** from your inventory to list
3. **Automatic listing** - No manual pricing required
4. **Wait for offers** - Customers will contact you
5. **Accept or decline** offers as they arrive

### Listing Requirements
**Vehicle eligibility**

**Eligible Vehicles:**
- Any owned vehicle in your inventory
- Vehicle value must remain above 95% of listing value
- No damage requirement (damaged vehicles accepted)

**Automatic Removal:**
- Vehicle sold through other means
- Vehicle value drops below 95% threshold
- Manual delisting by player

---

## 👥 Customer Interest System

### Interest Calculation
**Complex algorithmic assessment**

The system analyzes **multiple vehicle factors** to determine customer interest:

**Racing Performance:**
- Freeroam event completion times
- Drift scores and achievements  
- Consecutive lap performance
- Event type specialization (drag, rally, drift, etc.)

**Vehicle Specifications:**
- Power-to-weight ratio
- Engine torque and horsepower
- Vehicle age and mileage
- Current market value

**Vehicle History:**
- Police interactions (arrests, tickets, evades)
- Accident history and repairs
- Delivery work completed
- Taxi service records
- Movie rental history
- Repo mission participation

**Modifications:**
- Added performance parts
- Removed original parts
- Custom configurations
- Meet reputation bonus

### Customer Types
**Diverse buyer demographics**

**Performance Enthusiasts:**
- Interested in racing achievements
- Pay premium for proven performers
- Value power and handling modifications

**Collectors:**
- Seek rare or pristine vehicles
- Appreciate original configurations
- Pay well for low-mileage examples

**Budget Buyers:**
- Focus on value and reliability
- Less concerned with performance history
- Prefer lower-priced options

**Specialty Buyers:**
- Target specific vehicle types
- Interested in particular modifications
- May pay premium for unique features

---

## ⏰ Offer Generation System

### Timing Mechanics
**Dynamic interval calculation**

**Base Intervals:**
- **Minimum:** 60 seconds (120 in Hardcore Mode)
- **Maximum:** 450 seconds (900 in Hardcore Mode)
- **Calculation:** Based on total customer interest level

**Interest Impact:**
- **High interest:** Offers arrive every 1-2 minutes
- **Medium interest:** Offers every 3-5 minutes
- **Low interest:** Offers every 6-7 minutes

**Randomization:**
- ±30% variance applied to calculated intervals
- Prevents predictable offer timing
- Creates realistic market fluctuations

### Offer Values
**Sophisticated pricing algorithm**

**Price Calculation:**
1. **Customer interest** determines base willingness to pay
2. **Offer range** varies by customer type and interest level
3. **Random factor** within customer's acceptable range
4. **Final offer** = Vehicle Value × Calculated Multiplier

**Hardcore Mode Impact:**
- Offers reduced by approximately 25%
- Longer intervals between offers
- More challenging market conditions

### Offer Expiration
**Time-limited opportunities**

**Default TTL:** 500 seconds (8.3 minutes)
**Variance:** ±50% random adjustment per offer
**Expiration Process:**
1. Offers marked as expired after TTL
2. 3-view grace period for expired offers
3. Automatic removal after grace period

---

## 📱 Notification System

### Real-Time Updates
**Stay informed of market activity**

**New Offer Notifications:**
- Instant alerts when offers arrive
- Shows customer name and offer amount
- Displays difference from listing value
- Customizable on/off setting

**Updated Offer Notifications:**
- When customers revise their offers
- Shows old vs new offer values
- Indicates improved or reduced interest

**Notification Format:**
```
New offer for your listed vehicle
[Vehicle Name]: $[Amount] (± $[Difference])
```

---

## 💡 Optimization Strategies

### Maximizing Vehicle Value
**Preparation for maximum returns**

**Performance Strategy:**
1. **Complete racing events** in the vehicle
2. **Set competitive times** in relevant event types
3. **Build consecutive lap records** for consistency bonuses
4. **Participate in car meets** for reputation bonuses

**Modification Strategy:**
1. **Add performance parts** that improve key metrics
2. **Keep valuable modifications** (don't strip before selling)
3. **Maintain vehicle condition** to preserve value
4. **Consider customer preferences** for modifications

**History Management:**
1. **Avoid accidents** that reduce vehicle appeal
2. **Minimize police interactions** for broader appeal
3. **Complete delivery/taxi work** for work vehicle buyers
4. **Participate in various activities** for diverse buyer interest

### Market Timing
**When to list and when to wait**

**Optimal Listing Times:**
- After achieving new racing records
- Following successful car meet participation
- When vehicle is in peak condition
- After completing significant modifications

**Hold Strategies:**
- Wait for value recovery after accidents
- Complete more performance events first
- Allow police record to "cool down"
- Finish major modification projects

---

## 📊 Performance Tracking

### Vehicle Data Analysis
**System tracks comprehensive metrics**

**Racing Performance:**
- Best times in each event type
- Drift scores and achievements
- Performance ratios vs. target times
- Event completion statistics

**Vehicle Statistics:**
- Current power, weight, torque ratings
- Power-to-weight ratio calculations
- Mileage and age factors
- Current market value assessment

**Activity History:**
- Total arrests, tickets, evades
- Accident count and repair history
- Delivery items transported
- Taxi passengers served
- Movie rental participation
- Repo missions completed
- Suspects caught (if police vehicle)

---

## 🎯 Customer Examples

### High-Performance Buyer
**"Speed enthusiast looking for proven performers"**
- **Interests:** Sub-target racing times, high power-to-weight
- **Offer Range:** 85-120% of vehicle value
- **Prefers:** Modified engines, racing achievements

### Collector Buyer
**"Seeking pristine examples for collection"**
- **Interests:** Low mileage, original parts, rare models
- **Offer Range:** 90-115% of vehicle value
- **Prefers:** Factory configurations, clean history

### Budget Buyer
**"Reliable transportation at fair price"**
- **Interests:** Value proposition, functionality
- **Offer Range:** 70-95% of vehicle value
- **Prefers:** Good condition, reasonable mileage

### Specialty Buyer
**"Looking for specific vehicle type or use"**
- **Interests:** Particular vehicle class or modifications
- **Offer Range:** 80-110% of vehicle value
- **Prefers:** Relevant work history, appropriate modifications

---

## 🔧 Technical Details

### Offer Algorithm
**Advanced calculation system**

**Interest Weighting:**
- Performance achievements: High impact
- Modification quality: Medium impact
- Vehicle condition: Medium impact
- Activity history: Variable impact
- Meet reputation: Moderate impact

**Price Calculation:**
```
Final Offer = Base Value × (Customer Interest Factor + Random Variance)
```

**Hardcore Adjustments:**
- Offer values multiplied by ~0.75
- Offer intervals doubled
- Reduced customer interest overall

### Data Persistence
**Marketplace state management**

**Saved Data:**
- Listed vehicles and timestamps
- Pending offers and expiration times
- Customer interest calculations
- Notification preferences

**Real-Time Updates:**
- Offer generation continues while playing
- Expired offers automatically cleaned up
- Vehicle value changes monitored
- Customer interest recalculated as needed

---

## 🚫 Common Issues

### Low Offer Values
**Improving marketplace performance**

**Causes:**
- Poor racing performance history
- Extensive accident/police record
- Heavily modified vehicles (sometimes)
- High mileage or age

**Solutions:**
- Improve racing times before listing
- Allow "cooling off" period for violations
- Consider returning to stock configuration
- Time listings strategically

### Few or No Offers
**Increasing buyer interest**

**Causes:**
- Limited performance data
- Niche vehicle with narrow appeal
- Very high or very low value
- Recent significant value loss

**Solutions:**
- Complete more varied racing events
- Participate in community activities
- Wait for value stabilization
- Consider different vehicle types

---

**Transform your garage management with intelligent vehicle marketplace trading!** 🚗💰 