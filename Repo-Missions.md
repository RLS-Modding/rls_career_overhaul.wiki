# 🚛 Repo Missions

Vehicle repossession missions provide an exciting way to earn money by recovering vehicles from defaulted loans. This system features dynamic vehicle spawning, sophisticated job management, and performance-based rewards.

## 🚗 Getting Started

### Requirements
- **Repo Vehicle**: Any vehicle capable of towing (tilt decks recommended)
- **License Plate**: Set your towing vehicle's license plate to **"repo"**
- **Career Mode**: Must be active for full functionality

### Setting Up Your Repo Vehicle
1. **Purchase Towing Vehicle**: Buy a vehicle with towing capabilities
2. **Customize License**: Change license plate text to exactly **"repo"** (case-insensitive)
3. **Enter Vehicle**: Get in your repo vehicle to trigger job generation
4. **Wait for Assignment**: Jobs generate automatically after a few seconds

## 🎯 Mission System

### Job Generation Process
The system uses a **coroutine-based approach** for smooth job creation:

1. **Player Vehicle Check**: Validates repo vehicle status
2. **Parking Spot Discovery**: Scans map for available parking locations
3. **Dealership Selection**: Randomly chooses delivery destination
4. **Location Filtering**: Ensures proper distance requirements
5. **Vehicle Configuration**: Generates random vehicle to repossess
6. **Spawn Timing**: Waits for player to be stationary before spawning

### Distance Requirements
- **Minimum Distance from Player**: **300m** (prevents easy jobs)
- **Minimum Distance from Dealership**: **600m** (ensures meaningful trips)
- **Proximity Detection**: **20m** range for pickup initiation
- **Completion Range**: **3m** from delivery spot with velocity ≤ 1 m/s

## 🚦 Mission Phases

### **Phase 1: Job Assignment**
- **Notification**: UI message appears with vehicle details
- **Target Marking**: Waypoint set to vehicle location
- **Status**: "Picking Up" state activated

### **Phase 2: Vehicle Pickup**
- **Approach**: Drive within **20m** of target vehicle
- **Activation**: Parking brake automatically engaged on target
- **Traffic Integration**: Vehicle inserted into traffic system as "empty"
- **Destination Marker**: Green checkpoint marker appears at dealership
- **Status**: "Dropping Off" state activated

### **Phase 3: Transportation**
- **Towing**: Transport vehicle to designated dealership
- **Distance Monitoring**: System tracks proximity to both vehicles
- **Navigation**: Waypoints guide to delivery location
- **Safety Features**: Target vehicle shuts off if too far from repo vehicle

### **Phase 4: Delivery**
- **Parking**: Position vehicle within **3m** of delivery spot
- **Completion**: Stop (velocity ≤ 1 m/s) to trigger completion
- **Fadeout**: Screen transition effect during processing
- **Reward**: Payment and experience awarded

## 💰 Reward Calculation

### Base Reward Formula
```
Reward = [((5 × √Vehicle Value) + Distance Multiplier) × Time Multiplier] ÷ 4 × 1.25 + $1,000
```

### Reward Components

#### **Vehicle Value Factor**
- **Base**: `5 × √Vehicle Value`
- **Scaling**: Higher value vehicles = better base rewards
- **Floor**: Minimum $1,000 base regardless of vehicle value

#### **Distance Multiplier**
- **Formula**: `Total Distance × 2`
- **Measurement**: Sum of pickup route + delivery route
- **Encourages**: Longer, more challenging assignments

#### **Time Multiplier**
- **Formula**: `Total Distance ÷ (Time Taken × 10)`
- **Efficiency Bonus**: Faster completion = higher multiplier
- **Performance Reward**: Encourages skilled driving

#### **Base Adjustments**
- **Standard Bonus**: All rewards × 1.25 + $1,000
- **Minimum Payout**: Ensures worthwhile compensation

### Hardcore Mode Effects
- **Severe Reduction**: All rewards × **40%** (60% penalty)
- **Increased Challenge**: Maintains difficulty with lower pay
- **Risk/Reward**: Higher stakes for repo missions

## 🏆 Career Integration

### Rewards & Experience
- **Money**: Calculated reward amount
- **BeamXP**: Reward ÷ 20 (rounded down)
- **Labourer XP**: Reward ÷ 20 (rounded down)
- **Vehicle History**: Adds repossession count to repo vehicle stats

### Vehicle Value Calculation
Uses career system's **adjusted vehicle base value**:
- **Mileage Impact**: Higher mileage reduces value
- **Age Factor**: Older vehicles worth less
- **Market Adjustment**: Reflects realistic depreciation

## 🚨 Monitoring & Safety Systems

### Proximity Monitoring
The system tracks multiple distance relationships:

#### **Player-to-Repo Vehicle** (Before Pickup)
- **Warning Range**: 90-100m distance triggers warning
- **Timeout Range**: >100m starts 10-second countdown
- **Abandonment**: Countdown expiration fails mission
- **Recovery**: Returning within range cancels countdown

#### **Repo Vehicle-to-Target** (During Transport)
- **Warning Range**: 90-100m distance triggers warning  
- **Timeout Range**: >100m starts 10-second countdown
- **Mission Failure**: Someone else "picks up" the vehicle
- **Recovery**: Returning within range resets mission state

### Anti-Exploit Measures
- **Engine Shutoff**: Target vehicle disables if repo vehicle goes >50m away
- **Traffic Integration**: Prevents AI interference with target vehicle
- **State Validation**: Continuous monitoring prevents mission bypassing
- **Distance Verification**: All measurements use actual 3D distances

## 🛠️ Technical Features

### Coroutine-Based Generation
- **Non-Blocking**: Job generation doesn't freeze gameplay
- **Staged Process**: 5-frame yields between major operations
- **Error Recovery**: Graceful handling of generation failures
- **Performance**: Optimized for smooth operation

### Vehicle Management
- **Dynamic Spawning**: Vehicles appear based on dealership inventory
- **Configuration Variety**: Uses full vehicle configuration system
- **Paint Randomization**: Random colors for visual variety
- **Parking Brake**: Automatic safety features

### UI Integration
- **Phone App**: Real-time mission status updates
- **State Broadcasting**: Continuous progress updates
- **Distance Tracking**: Live distance monitoring
- **Status Indicators**: Clear mission phase communication

## 💡 Optimization Strategies

### Vehicle Selection
#### **Recommended Towing Vehicles**
- **Tilt Deck Trucks**: Ideal for car transport
- **Heavy Duty Trucks**: Better for larger vehicles
- **Specialized Haulers**: Maximum efficiency

#### **Performance Factors**
- **Towing Capacity**: Handle heavier target vehicles
- **Maneuverability**: Navigate tight spaces efficiently
- **Fuel Efficiency**: Reduce operational costs

### Route Planning
#### **Efficiency Tips**
1. **Learn Dealership Locations**: Faster navigation to delivery points
2. **Optimize Approach**: Plan pickup routes to minimize maneuvering
3. **Traffic Awareness**: Avoid congested areas during transport
4. **Speed Management**: Balance speed with safety for time bonuses

### Mission Management
#### **Consistency Strategies**
- **Vehicle Maintenance**: Keep repo vehicle in good condition
- **Area Knowledge**: Learn high-spawn probability zones
- **Session Planning**: Continuous operation for better job frequency

## ⚠️ Important Limitations

### Setup Requirements
- **License Plate Critical**: Must be exactly "repo" (case-insensitive)
- **Career Mode Only**: Full features require active career
- **Towing Capability**: Vehicle must support towing mechanics

### Mission Constraints
- **Single Job Limit**: Only one active mission at a time
- **Proximity Sensitive**: Distance monitoring strictly enforced
- **State Dependent**: Mission phases must be completed in order

### Technical Considerations
- **Save Integration**: Missions save with career progress
- **Vehicle Cleanup**: Target vehicles properly disposed after completion
- **Memory Management**: Coroutines and markers cleaned up automatically

## 🎯 Advanced Techniques

### **Professional Repo Strategies**
1. **Zone Familiarity**: Learn parking spot distributions
2. **Vehicle Positioning**: Strategic placement for faster pickups
3. **Route Memorization**: Know fastest paths between key locations
4. **Equipment Optimization**: Choose ideal repo vehicle for mission types

### **Risk Management**
- **Timeout Awareness**: Monitor proximity warnings carefully
- **Recovery Planning**: Know how to quickly return to mission area
- **Mission Assessment**: Evaluate risk vs. reward for each job

### **Performance Maximization**
- **Speed Optimization**: Find optimal driving pace for time bonuses
- **Efficiency Focus**: Minimize unnecessary movements and delays
- **Consistency Building**: Develop reliable completion techniques

The repo mission system provides a challenging and rewarding experience that combines driving skill, time management, and strategic thinking for substantial financial rewards. 