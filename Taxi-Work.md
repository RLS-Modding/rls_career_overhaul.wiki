# 🚕 Taxi Work

Transform your vehicle into a taxi and earn money by providing passenger transport services across the map. The taxi system offers dynamic fare generation, passenger management, and performance-based rewards.

## 📱 Getting Started

### Requirements
- Any vehicle with passenger seating capacity
- Access to the **Phone UI** (Taxi App)
- Vehicle must be stationary to accept new jobs

### Starting Taxi Service
1. **Open Phone**: Press the phone hotkey while stationary
2. **Navigate to Taxi App**: Select the taxi icon
3. **Set Available**: Choose "Set Available" to begin receiving job offers
4. **Wait for Jobs**: Jobs will be offered every 5-45 seconds randomly

## 🎯 Job System

### Job Generation
- **Pickup Range**: Jobs spawn within **500m** of your current position
- **Minimum Distance**: Dropoff locations are at least **600m** from pickup
- **Random Intervals**: New job offers every **5-45 seconds** when available
- **Automatic Fallback**: If no valid dropoff spots, generates random destination 600-2000m away

### Job Flow
1. **Job Offer**: Receive notification with fare details
2. **Accept/Reject**: Choose to accept the job or wait for next offer
3. **Pickup Phase**: Drive to pickup location (marked with waypoint)
4. **Passenger Pickup**: Arrive within **5m** of pickup spot
5. **Dropoff Phase**: Transport passengers to destination
6. **Completion**: Arrive within **5m** of dropoff location

## 💰 Fare Calculation System

### Base Fare Formula
```
Base Fare = Fare Multiplier × $100 × √(Passengers) × Vehicle Multiplier × Distance Multiplier × √(Streak + 1)
```

### Fare Components

#### **Fare Multiplier** (Weighted Random)
- **Budget Tier** (0.5-0.8x): 30% chance
- **Standard Tier** (0.8-1.2x): 50% chance  
- **Premium Tier** (1.2-1.5x): 20% chance

#### **Vehicle Multiplier**
- Based on vehicle value: `√(Vehicle Value ÷ $30,000)`
- Higher value vehicles = better fares
- Luxury vehicles command premium rates

#### **Distance Multiplier**
- Fixed at **4.5x** base rate
- Encourages longer distance trips

#### **Passenger Count**
- Uses square root scaling: `√(Passenger Count)`
- More passengers = higher base fare
- Weighted toward fewer passengers (more realistic)

#### **Streak Bonus**
- Consecutive completed fares: `√(Streak + 1)`
- Builds customer loyalty and repeat business
- Resets when stopping taxi service or rejecting jobs

### Final Payment Calculation
```
Final Payment = Base Fare × (Total Distance in km) × Speed Factor
```

#### **Speed Factor**
- **Speed Bonus**: Complete trips faster than suggested speed (18 km/h)
- **Time Penalty**: Complete trips slower than suggested speed
- **Formula**: `(Actual Speed - 18) ÷ 18`
- Displayed as multiplier (e.g., "Speed Bonus: x1.25" or "Time Penalty: x0.85")

## 👥 Passenger System

### Passenger Count Generation
Uses **inverse weighting** - fewer passengers more likely:
- **1 Passenger**: Highest probability
- **Maximum Passengers**: Lowest probability
- Based on available seating capacity (total seats - 1 for driver)

### Passenger Ratings
- **Range**: 1.0 - 5.0 stars
- **Based on**: Fare tier multiplier scaled to rating system
- **Display**: Shows passenger rating in job offer

### Vehicle Capacity Detection
Automatically calculates seating from vehicle configuration:
- **Regular Seats**: 1 person each
- **Bench Seats**: 3 people each  
- **Extended Seats**: 2 people each
- **Bus Configurations**: Special handling for city buses (44+ capacity)
- **Pickup Trucks**: Minimum 7 passenger capacity when detected

## 🏆 Rewards & Experience

### Career Mode Integration
- **Money**: Rounded down final payment amount
- **BeamXP**: Payment ÷ 10 (rounded down)
- **Vehicle History**: Tracks passenger dropoffs for marketplace value

### Hardcore Mode Effects
- **Reduced Earnings**: All fares pay **66%** of normal rate
- **Maintained Mechanics**: All other systems function normally

### Streak Benefits
- **Cumulative Rewards**: Track total earnings across session
- **Consecutive Bonus**: Each completed fare increases streak multiplier
- **Reset Conditions**: 
  - Rejecting any job offer
  - Switching vehicles
  - Stopping taxi service

## 📊 Performance Optimization

### Maximizing Earnings

#### **Vehicle Selection**
- **Luxury Vehicles**: Higher value = better vehicle multiplier
- **High Capacity**: Buses and large vehicles for group fares
- **Balanced Approach**: Mid-range luxury with good capacity

#### **Route Strategy**
- **Speed Management**: Maintain pace slightly above 18 km/h
- **Traffic Navigation**: Use fastest routes, avoid heavy traffic
- **Fuel Efficiency**: Balance speed with vehicle capabilities

#### **Streak Management**
- **Accept All Jobs**: Rejecting breaks streak progression
- **Continuous Operation**: Longer sessions build higher multipliers
- **Location Strategy**: Position near dense parking spot areas

### Fare Tier Optimization
- **Premium Zones**: Areas with luxury vehicle demand
- **High-Capacity Demand**: Airport, events, group transport needs
- **Consistent Service**: Regular availability builds better job offers

## 🛠️ Technical Features

### Phone Integration
- **Speed Restriction**: Cannot open phone while driving
- **Auto-Close**: Phone closes automatically at higher speeds
- **Real-Time Updates**: Live fare tracking and status updates

### Navigation System
- **Dynamic Waypoints**: Automatic route generation to pickup/dropoff
- **Distance Tracking**: Real-time measurement for fare calculation
- **Path Optimization**: Uses best available routes

### Job Management
- **State Tracking**: Monitors pickup, dropoff, completion phases
- **Timer Systems**: Tracks trip duration for speed calculations
- **Error Handling**: Graceful failure recovery for edge cases

## 💡 Tips & Strategies

### **New Driver Tips**
1. Start with mid-range vehicles for balanced earnings
2. Learn parking spot locations for better job positioning
3. Focus on maintaining steady speed rather than racing
4. Build streaks gradually - consistency pays off

### **Advanced Strategies**
1. **Zone Positioning**: Park near dense parking spot clusters
2. **Vehicle Rotation**: Switch between different capacity vehicles based on demand
3. **Speed Mastery**: Learn optimal speeds for different route types
4. **Session Planning**: Longer continuous sessions maximize streak benefits

### **Vehicle Recommendations**
- **Budget**: Standard sedans with good capacity
- **Mid-Range**: Luxury sedans for balanced multiplier/capacity
- **High-End**: Luxury buses for maximum earnings potential
- **Specialized**: Consider vehicle value vs. operating costs

## ⚠️ Important Notes

### **Limitations**
- Must be stationary to receive job offers
- Phone cannot be accessed while driving
- Jobs auto-generate only when marked as available

### **Career Mode Features**
- Integrates with vehicle history tracking
- Affects vehicle marketplace value
- Contributes to overall career progression

### **Performance Considerations**
- System optimized for realistic taxi operations
- Fare calculations encourage efficient driving
- Streak system rewards consistent service

The taxi system provides a realistic and engaging way to earn money while exploring the map, with sophisticated mechanics that reward both efficiency and consistency. 