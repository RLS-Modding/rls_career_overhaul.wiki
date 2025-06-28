# 🎬 Vehicle Rental

Rent your high-value vehicles to **Lens Flare Studios** for movie productions and earn substantial passive income. This system provides a lucrative way to monetize premium vehicles while they're not in use.

## 🎭 Overview

The vehicle rental system allows you to loan luxury vehicles to movie studios for film productions. Studios pay premium rates for high-end vehicles, making this an excellent income source for players with valuable car collections.

### Key Features
- **Premium Vehicle Focus**: Only vehicles worth **$100,000+** qualify
- **Flexible Rental Periods**: **1-8 hours** of rental time
- **Guaranteed Returns**: Vehicles automatically return after rental period
- **Multiple Studios**: **3 studio stages** available simultaneously
- **Passive Income**: Earn money while vehicles are rented out

## 🚗 Requirements

### Vehicle Eligibility
- **Minimum Value**: **$100,000** or higher
- **Any Vehicle Type**: Cars, trucks, specialty vehicles all accepted
- **Condition**: No specific condition requirements
- **Ownership**: Must be in your career inventory

### Access Requirements
- **Career Mode**: Must be active
- **Location**: **Lens Flare Studios** (next to Residential Area)
- **Availability**: Player must not be walking or in active taxi job

## 🎯 Rental Process

### **Step 1: Arrive at Studios**
1. **Drive to Location**: Navigate to Lens Flare Studios
2. **Enter Trigger Zone**: Drive into the "preStageRental" area
3. **Vehicle Assessment**: System automatically checks vehicle value
4. **Qualification Check**: Receive confirmation if vehicle qualifies

### **Step 2: Rental Offer**
Upon qualification, you'll receive:
- **Rental Duration**: Random period between **1-8 hours**
- **Payment Amount**: Calculated based on vehicle value and time
- **Studio Assignment**: Directed to one of 3 available studio stages
- **Navigation Waypoint**: Route set to assigned studio stage

### **Step 3: Vehicle Delivery**
1. **Follow Waypoint**: Drive to assigned studio stage marker
2. **Park Vehicle**: Come to complete stop (velocity < 1 m/s)
3. **Automatic Processing**: Vehicle becomes frozen and rental begins
4. **Confirmation**: Receive payment and rental confirmation message

### **Step 4: Rental Period**
- **Vehicle Lock**: Vehicle becomes inaccessible during rental
- **Studio Occupation**: Assigned studio stage becomes unavailable
- **Automatic Return**: Vehicle returns after specified time period
- **Distance Monitoring**: Player must stay within 15m until vehicle disappears

## 💰 Payment System

### Base Payment Formula
```
Payment = (Vehicle Value × 0.25) × (Rental Time ÷ 8 Hours)
```

### Payment Components

#### **Vehicle Value Multiplier**
- **Base Rate**: **25%** of vehicle value per 8-hour period
- **Scaling**: Linear scaling for shorter/longer rentals
- **Examples**:
  - $200,000 vehicle × 25% = $50,000 per 8 hours
  - 4-hour rental = $25,000
  - 2-hour rental = $12,500

#### **Time Scaling**
- **Reference Period**: 8 hours (480 minutes)
- **Formula**: `Actual Time ÷ 480 minutes`
- **Proportional Payment**: Shorter rentals pay proportionally less

#### **Rental Duration Distribution**
- **Minimum**: 1 hour (60 minutes)
- **Maximum**: 8 hours (480 minutes)
- **Selection**: Completely random within range
- **No Influence**: Cannot control rental duration

### Hardcore Mode Effects
- **Payment Reduction**: All rental payments × **50%**
- **Same Mechanics**: All other systems function normally
- **Risk/Reward**: Lower income but maintains accessibility

## 🏢 Studio Management

### Multiple Studio System
**Lens Flare Studios** operates **3 independent stages**:

#### **Studio Availability**
- **Concurrent Rentals**: Up to 3 vehicles can be rented simultaneously
- **Stage Assignment**: Automatic assignment to available stages
- **Queue Management**: If all stages occupied, rental unavailable
- **Status Checking**: System checks availability every 60 seconds

#### **Studio Recovery**
- **Automatic Return**: Vehicles return when rental period expires
- **Stage Reset**: Studio becomes available for new rentals
- **Cleanup**: Hidden markers become visible again
- **Instant Availability**: No cooldown between rentals

### Location Details
- **Map Location**: Next to Residential Area
- **Trigger Zones**: Pre-stage area for initial assessment
- **Studio Markers**: 3 numbered delivery locations
- **Navigation**: Automatic waypoint generation to assigned stage

## 🎮 Gameplay Integration

### Career System Integration
- **Inventory Locking**: Rented vehicles become temporarily inaccessible
- **Save Integration**: Rental status persists across game sessions
- **Vehicle History**: Adds movie rental count to vehicle statistics
- **Value Impact**: Rental history affects marketplace customer interest

### Conflict Prevention
- **Taxi Job Check**: Cannot rent while active taxi driver
- **Walking Mode**: Disabled while walking (prevents conflicts)
- **Single Action**: One rental action per vehicle visit
- **State Validation**: Prevents multiple simultaneous rental attempts

### Player Proximity System
During rental processing:
- **15m Range**: Must stay within 15 meters of rented vehicle
- **Automatic Removal**: Vehicle disappears when player moves away
- **Save Trigger**: Game saves automatically when vehicle is removed
- **Clean Transition**: Smooth handoff to studio possession

## 📊 Optimization Strategies

### Maximizing Rental Income

#### **Vehicle Selection**
- **High-Value Focus**: Prioritize most expensive vehicles
- **Diversified Portfolio**: Multiple luxury vehicles for concurrent rentals
- **Value Assessment**: Use career value calculator for optimization

#### **Timing Strategies**
- **Regular Visits**: Check studios frequently for availability
- **Session Planning**: Plan rentals around active gameplay sessions
- **Portfolio Rotation**: Cycle through different luxury vehicles

#### **Financial Planning**
- **Passive Income**: Treat as supplementary income stream
- **Reinvestment**: Use rental income to purchase more luxury vehicles
- **Risk Management**: Maintain active vehicles for other activities

### Studio Efficiency
- **Multi-Vehicle Approach**: Rent multiple vehicles simultaneously
- **Availability Monitoring**: Return when studios become available
- **Queue Awareness**: Time visits when studios likely to be free

## 💡 Tips & Strategies

### **Vehicle Acquisition for Rentals**
1. **Target High-Value Dealers**: Focus on Rich's Motor Company, Fast Automotive
2. **Marketplace Opportunities**: Buy undervalued luxury vehicles
3. **Value Modifications**: Enhance vehicle worth through upgrades
4. **Collection Building**: Develop stable of rental-worthy vehicles

### **Operational Efficiency**
1. **Location Memory**: Learn studio layout for faster deliveries
2. **Value Tracking**: Monitor which vehicles provide best returns
3. **Timing Optimization**: Visit during off-peak gaming hours
4. **Save Management**: Ensure proper save after rental completion

### **Advanced Strategies**
1. **Portfolio Management**: Balance rental income vs. active use
2. **Market Timing**: Rent vehicles during extended play sessions
3. **Value Optimization**: Focus on highest value-to-cost ratio vehicles
4. **Risk Distribution**: Don't rent all luxury vehicles simultaneously

## ⚠️ Important Considerations

### **Limitations**
- **Value Threshold**: Strict $100,000 minimum requirement
- **Studio Capacity**: Maximum 3 simultaneous rentals
- **Random Duration**: Cannot control rental length
- **Proximity Required**: Must stay near vehicle during processing

### **Technical Requirements**
- **Career Mode Only**: Rental system requires active career
- **Vehicle Ownership**: Must own vehicle in career inventory
- **Location Access**: Must physically visit Lens Flare Studios
- **State Management**: Various gameplay states prevent rentals

### **Risk Factors**
- **Temporary Loss**: Vehicle unavailable during rental period
- **Distance Sensitivity**: Vehicle lost if player moves too far
- **Studio Competition**: Limited availability with multiple vehicles
- **Random Elements**: Cannot predict or control rental duration

## 🏆 Benefits & Rewards

### **Financial Benefits**
- **High Returns**: 25% of vehicle value potential income
- **Passive Income**: Money earned while vehicle unavailable
- **No Risk**: Guaranteed vehicle return
- **Multiple Streams**: Up to 3 concurrent rental incomes

### **Career Progression**
- **Vehicle Statistics**: Builds rental history for marketplace value
- **Income Diversification**: Reduces reliance on active earning methods
- **Collection Incentive**: Encourages luxury vehicle acquisition
- **Long-term Investment**: Rental history compounds vehicle values

The vehicle rental system provides an excellent passive income opportunity for players with luxury vehicle collections, offering substantial returns with minimal risk while encouraging strategic vehicle acquisition and portfolio management. 