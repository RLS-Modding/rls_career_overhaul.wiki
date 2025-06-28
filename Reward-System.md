# Reward System

Understanding the **complex reward calculation system** that determines your earnings from freeroam racing events, including base rewards, multipliers, bonuses, and experience points.

## 💰 Base Reward Calculation

### Event Types
**Two primary reward calculation methods:**

**Standard Racing Events:**
- Rewards based on **time performance** vs. target time
- Better times = higher rewards
- Uses `utils.raceReward(time, reward, in_race_time)` function

**Drift Events:**
- Rewards based on **drift score** AND time
- Must meet minimum drift score requirement
- Uses `utils.driftReward(mActiveRace, time, driftScore)` function

---

## 🏁 Performance Modifiers

### New Best Time Bonus
**First-time achievement rewards**

**Condition:** Setting a new personal best time
**Effect:** Full base reward (100%)
**Duration:** One-time bonus per new record

**Without New Best:**
- **Standard runs:** 50% of base reward
- **Hotlap sessions:** 50% of base reward

### Invalid Lap Penalties
**Lap invalidation consequences**

**Triggers:**
- Missing checkpoints
- Cutting corners excessively
- Technical violations

**Penalties:**
- **Reward:** $0 (complete loss)
- **Lap count:** Reset to 1
- **Message:** "Lap Invalidated" displayed

---

## 🔥 Hotlap Multiplier System

### Dynamic Scaling Formula
**Complex mathematical progression**

**Formula:** `(10 / (1 + exp(-0.07 × (lapCount - 17)))) - 1.35`

**How it Works:**
- **Early laps (1-10):** Lower multipliers (~0.5-0.8x)
- **Mid laps (11-20):** Building multipliers (~0.8-1.2x)
- **Extended sessions (21+):** High multipliers (~1.5-3.0x)
- **Peak efficiency:** Around lap 25-30

**Example Multipliers:**
- **Lap 5:** 0.6x reward
- **Lap 15:** 1.0x reward  
- **Lap 25:** 2.1x reward
- **Lap 35:** 2.8x reward

### Hotlap Requirements
**Only certain events support hotlapping:**
- Must have `"hotlap"` time defined in race data
- Continuous lap-based events (circuits, ovals)
- **Not available** for point-to-point events (drag, rally)

---

## ⭐ Session Bonus System

### New Best Session Bonus
**Sustained performance reward**

**Activation:** Achieve any new best time during session
**Effect:** 20% increase for ALL subsequent laps
**Duration:** Entire session after first new best
**Stacking:** Combines with other bonuses

**Display:** "New Best Session Bonus: 20%"

### Range Bonus
**Consistency reward system**

**Condition:** Finish within 2.5% of your personal best time
**Calculation:** `newTime - (bestTime × 0.025) < bestTime`
**Effect:** 5% bonus for that specific lap
**Stacking:** Combines with session bonus

**Example:**
- Best time: 60.00 seconds
- Range threshold: 61.50 seconds
- Lap time: 61.20 seconds = 5% bonus

**Display:** "In Range Bonus: 5%"

---

## 🎮 Hardcore Mode Impact

### Reward Reduction
**Global modifier for challenge mode**

**Effect:** All rewards divided by 2 (50% reduction)
**Application:** After all other bonuses calculated
**Display:** "Hardcore mode is enabled, all rewards are halved."

**Example Calculation:**
1. Base reward: $2,000
2. Hotlap multiplier: 1.5x = $3,000
3. Session bonus: 1.2x = $3,600
4. Hardcore mode: ÷2 = $1,800 final

---

## 📊 Experience Points (XP)

### XP Calculation
**Dual experience system**

**Base XP:** `reward ÷ 20`
**BeamXP:** `baseXP ÷ 10`

**Example:**
- Reward: $2,000
- Base XP: 100 points
- BeamXP: 10 points

### Category-Specific XP
**Event type determines XP distribution**

**Event Types from Race Data:**
- **Drag:** Pure acceleration events
- **Rally:** Mixed terrain events  
- **Offroad:** Off-road capable events
- **Motorsport:** Professional racing
- **Drift:** Drifting events
- **Oval:** Oval track racing
- **Crawl:** Rock crawling events
- **Mud:** Mud-specific events
- **ApexRacing:** Precision racing

**XP Distribution:**
Each event type listed in race data awards XP in that category

---

## 🎯 Reward Optimization Strategies

### Maximizing Earnings
**Strategic approaches for different goals**

### Quick Money Strategy
1. **Focus on new best times** - 100% vs 50% rewards
2. **Target high-value events** - Rally Stage 3 ($3,000), Island Touge ($3,000)
3. **Avoid invalid laps** - Perfect runs pay full rewards

### Hotlap Grinding Strategy
1. **Choose hotlap-enabled events** - Sustained earning potential
2. **Build up lap count** - Exponential multiplier growth
3. **Maintain consistency** - Range bonuses add up
4. **Long sessions** - New best session bonus lasts entire session

### XP Farming Strategy
1. **High-reward events** - More money = more XP
2. **Category targeting** - Focus on specific skill types
3. **Consistent participation** - Regular progression

---

## 📈 Reward Examples

### Scenario 1: First-Time Rally Stage 3
- **Base reward:** $3,000
- **New best time:** 100% = $3,000
- **XP:** 150 base, 15 BeamXP
- **Categories:** Rally XP

### Scenario 2: Hotlap Circuit (Lap 25)
- **Base reward:** $1,000 
- **Not new best:** 50% = $500
- **Hotlap multiplier:** 2.1x = $1,050
- **Session bonus:** 20% = $1,260
- **Range bonus:** 5% = $1,323
- **Final reward:** $1,323

### Scenario 3: Hardcore Mode Drift
- **Base reward:** $1,500
- **New best:** 100% = $1,500
- **Hardcore mode:** ÷2 = $750
- **XP:** 37.5 base, 3.75 BeamXP
- **Categories:** Drift XP

---

## 💡 Pro Tips

### Timing Your Sessions
- **Start with easy events** to establish new bests
- **Build session bonuses** before attempting difficult challenges
- **Save high-value events** for when you have bonuses active

### Performance Consistency
- **Learn optimal racing lines** for range bonuses
- **Practice regularly** to maintain consistent times
- **Focus on clean laps** to avoid invalidation

### Event Selection
- **Hotlap events** for sustained grinding
- **High-value events** for quick money
- **Diverse event types** for balanced XP progression

---

**Master the reward system to maximize your racing career earnings!** 🏆💸 