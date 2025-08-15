# 🚗 Car Meets

Join dynamic automotive gatherings across multiple locations to showcase your vehicles, meet other enthusiasts, and earn community reputation bonuses. The car meet system features intelligent scheduling, RSVP management, and vehicle value rewards.

## 🌟 Overview

Car meets are scheduled community events where players can display their vehicles alongside AI-controlled enthusiast cars. These social gatherings provide both aesthetic enjoyment and tangible gameplay benefits through vehicle value increases.

### Key Features
- **Dynamic Scheduling**: Meets generate automatically every **30 minutes**
- **RSVP System**: Reserve your spot with attendance preference
- **Multiple Locations**: Various scenic venues across the map
- **Community Benefits**: Vehicle value increases up to **10%**
- **Realistic Atmosphere**: AI vehicles with authentic configurations
- **Phone Integration**: Full management through mobile interface

## 📅 Meet Generation & Scheduling

### Automatic Meet Generation
- **Generation Interval**: New meets every **30 minutes** (1800 seconds)
- **Location Selection**: Random selection from available venues
- **Time Assignment**: One of **4 preset time slots** throughout the day
- **Meet Types**: "Showcase" and "Street Cruise"
- **Preview Images**: Location-specific promotional images

### Meet Times
The system uses **4 different time slots**:
- **Early Evening**: ~10:00 PM (0.417 time value)
- **Late Night**: ~6:30 PM (0.771 time value)  
- **Early Morning**: ~4:30 AM (0.188 time value)
- **Morning**: ~5:50 AM (0.243 time value)

### Time Window System
- **Activation Window**: **±0.01 time units** around scheduled time
- **Automatic Start**: Meets begin when time window is reached
- **Precision Timing**: System checks every **5 seconds** for activation

## 🎟️ RSVP System

### RSVP Process
1. **Meet Discovery**: Check phone for available meets
2. **RSVP Submission**: Select attendance level preference
3. **Route Setting**: Optional early arrival with navigation
4. **Attendance Confirmation**: System tracks your RSVP status
5. **Meet Participation**: Arrive during scheduled time

### Attendance Levels
Choose your expected attendance when RSVPing:

#### **LOW Attendance**
- **Vehicle Count**: **2 AI vehicles**
- **Atmosphere**: Intimate, small gathering
- **Parking**: Plenty of space available
- **Experience**: Closer interaction with fewer vehicles

#### **MEDIUM Attendance**
- **Vehicle Count**: **~50% of available spots**
- **Atmosphere**: Moderate-sized meet
- **Parking**: Balanced availability
- **Experience**: Good mix of vehicles and space

#### **HIGH Attendance**
- **Vehicle Count**: **Maximum capacity minus player spot**
- **Atmosphere**: Packed, bustling event
- **Parking**: Nearly full venue
- **Experience**: Maximum variety and energy

### RSVP Management Options
- **Change Attendance**: Modify your expected attendance level
- **Set Route**: Get navigation to parking spot before meet time
- **Cancel RSVP**: Remove reservation and reset generation timer
- **Decline Meet**: Reject current meet and trigger faster generation (2 minutes)

## 🏁 Meet Locations

### Location Discovery
- **Site System**: Uses carmeet sites file for location data
- **Zone-Based**: Each location defined by zones with parking spots
- **Tag System**: Parking spots tagged to specific meet locations
- **Position Calculation**: Automatic best spot assignment for player vehicle

### Venue Types
Meet locations include various atmospheric settings:
- **Diner**: Classic American roadside atmosphere
- **Pier**: Waterfront scenic venue
- **Gas Station**: Urban convenience store setting
- **Lighthouse**: Coastal scenic location
- **Parking Garage**: Multi-level urban venue
- **Mountain Top**: Elevated scenic overlook

### Parking Management
- **Player Spot**: Automatically assigned best available spot
- **AI Distribution**: Random assignment of remaining spots
- **Spot Reservation**: Player spot removed from AI selection pool
- **Navigation**: Orange waypoint markers guide to assigned spot

## 🚙 Vehicle Spawning System

### Vehicle Configuration Selection
The system spawns diverse vehicles using two configuration types:

#### **CarmeetRLS Configurations**
- **Purpose-Built**: Specially designed meet vehicles
- **Authentic Styling**: Realistic enthusiast modifications
- **Population Weighted**: Selection based on configuration popularity

#### **Custom Configurations**
- **Body Styles**: Sedans, Hatchbacks, SUVs, Coupes
- **Modification Variety**: Diverse custom builds
- **Community Inspired**: Player-style modifications

### Spawn Management
- **Unique Configurations**: No duplicate configs in single meet
- **Random Selection**: Varied vehicle mix each meet
- **Realistic Placement**: Proper parking orientation and positioning
- **Lighting Effects**: Headlights activated for atmosphere
- **Engine State**: Vehicles running but stationary

## 🏆 Community Reputation System

### Reputation Mechanics
Upon arriving at a car meet:

#### **Reputation Calculation**
- **Base Range**: **0.1% to 10.0%** vehicle value increase
- **Random Distribution**: Decimal precision (e.g., 3.7%, 8.2%)
- **Minimum Guarantee**: At least **1.0%** value increase
- **Hardcore Adjustment**: **50% reduction** in hardcore mode

#### **Value Application**
- **Immediate Effect**: Applied upon meet arrival
- **Permanent Bonus**: Persists with vehicle permanently
- **Career Integration**: Tracked in vehicle history statistics
- **Marketplace Impact**: Affects customer interest and offers

### Reputation Benefits
- **Vehicle Value**: Direct monetary value increase
- **Marketplace Appeal**: Enhanced customer interest
- **Collection Building**: Incentive for meet participation
- **Social Validation**: Community approval simulation

## 🎭 Meet Experience Phases

### **Phase 1: Arrival**
- **Navigation**: Follow orange waypoints to assigned spot
- **Proximity Detection**: **10m range** triggers arrival recognition
- **Welcome Message**: Community feedback notification
- **Reputation Award**: Instant vehicle value increase
- **Status Update**: Marked as "arrived" in system

### **Phase 2: Participation**
- **Duration**: Showcase meets run **~60s**; Street Cruise meets run a short **~10s** showcase before cruising
- **Social Atmosphere**: Observe AI vehicles and configurations
- **Free Roaming**: Explore meet area and view other vehicles
- **No Requirements**: Simply enjoy the automotive gathering

### **Phase 2b: Cruise (Street Cruise only)**
- **Route Guidance**: Green waypoints guide the cruise route
- **Destination Logic**: Route targets a destination **2–20 km** from meet center
- **Group Movement**: AI vehicles follow the planned path in-lane
- **Traffic Reduction**: Ambient traffic temporarily reduced for cruising
- **Arrival Check**: Reaching within **50m** of the route end advances the event

### **Phase 3: Departure**
- **Departure Trigger**: After 60-second minimum participation
- **Gradual Exit**: AI vehicles leave one at a time
- **Exit Interval**: **5-second spacing** between vehicle departures
- **Cleanup Distance**: Vehicles removed when **100m** from player
- **Event Conclusion**: Meet officially ends when all vehicles gone

## 📱 Phone Integration

### Car Meets App Features
- **Meet Discovery**: View available meets and details
- **RSVP Interface**: Submit and manage reservations
- **Attendance Selection**: Choose expected turnout level
- **Route Planning**: Navigation to meet locations
- **Status Tracking**: Monitor current RSVP status

### User Interface Elements
- **Meet Details**: Time, location, type, preview image
- **RSVP Options**: Attendance levels with descriptions
- **Action Buttons**: RSVP, route, change, cancel options
- **Status Indicators**: Current reservation and attendance status

## 💡 Optimization Strategies

### Maximizing Reputation Gains

#### **Meet Selection**
- **Consistent Participation**: Attend regularly for steady value increases
- **Vehicle Rotation**: Bring different vehicles to spread benefits
- **Timing Strategy**: Plan around optimal meet times for your schedule

#### **Vehicle Preparation**
- **Show-Ready Condition**: Clean, well-maintained vehicles
- **Unique Builds**: Stand out with distinctive modifications
- **Value Consideration**: Higher value vehicles gain more absolute benefit

### Strategic Planning

#### **Session Management**
- **Early RSVP**: Reserve spots for preferred attendance levels
- **Route Setting**: Arrive early to secure parking and observe setup
- **Extended Participation**: Stay longer to enjoy full meet experience

#### **Portfolio Building**
- **Collection Development**: Build diverse vehicle collection for meets
- **Value Tracking**: Monitor which vehicles benefit most from meets
- **Long-term Investment**: Regular participation compounds vehicle values

## ⚠️ Technical Considerations

### System Limitations
- **Single RSVP**: Only one active reservation at a time
- **Career Mode Only**: Requires active career for full functionality
- **Real-Time Generation**: Meet times based on actual game time
- **Location Dependency**: Must have carmeet sites data for current map

### Performance Features
- **Efficient Spawning**: Coroutine-based vehicle generation
- **Smart Cleanup**: Distance-based vehicle removal
- **Memory Management**: Proper cleanup of spawned vehicles
- **Save Integration**: RSVP data persists across sessions
- **Visibility Optimizations**: Vehicles toggle visibility based on line-of-sight

### Conflict Prevention
- **Walking Mode**: Disabled during active walking
- **State Validation**: Prevents conflicts with other gameplay systems
- **Proper Cleanup**: Ensures clean transitions between meets

## 🎯 Advanced Features

### **Meet Photography & Documentation**
- **Scenic Locations**: Multiple photogenic venues
- **Vehicle Variety**: Diverse AI configurations for visual interest
- **Lighting Effects**: Atmospheric headlight illumination
- **Realistic Atmosphere**: Authentic car meet ambiance

### **Community Simulation**
- **Realistic Behavior**: AI vehicles properly positioned and running
- **Departure Realism**: Gradual exodus simulation
- **Social Dynamics**: Varied attendance levels create different experiences
- **Event Lifecycle**: Complete meet experience from arrival to departure

### **Economic Integration**
- **Value Appreciation**: Meaningful vehicle value increases
- **Career Benefits**: Integration with broader progression systems
- **Investment Strategy**: Car meets as vehicle portfolio enhancement
- **Risk-Free Rewards**: No downside to participation

## 🏁 Best Practices

### **Newcomer Tips**
1. **Start Small**: Begin with LOW attendance meets to learn system
2. **Explore Venues**: Visit different locations for varied experiences
3. **Regular Participation**: Attend consistently for steady reputation gains
4. **Phone Management**: Learn RSVP interface for efficient planning

### **Advanced Strategies**
1. **Portfolio Rotation**: Systematically bring different vehicles
2. **Timing Optimization**: Find meet times that fit your playstyle
3. **Value Maximization**: Focus on vehicles with highest absolute gain potential
4. **Collection Building**: Use meets as incentive for vehicle diversity

The car meet system provides an engaging social experience that rewards vehicle ownership and customization while creating realistic automotive community atmosphere throughout the game world. 