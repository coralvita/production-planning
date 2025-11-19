# 🪸 Coral Farm Simulator

A simple HTML-based farming simulation game where you manage coral production through multiple stages and fulfill orders.

## How to Play

### Desktop
1. Open `index.html` in any web browser
2. Double-click the file or drag it into your browser

### Mobile
1. Host the file on a simple web server, or
2. Upload to GitHub Pages / Netlify for free hosting, or
3. Use Python's built-in server:
   ```bash
   cd farming-game
   python3 -m http.server 8000
   ```
   Then visit `http://localhost:8000` on your phone (use your computer's IP address if on same network)

## Game Objective

Complete 10 orders before going bankrupt!

## How It Works

### Production Pipeline
1. **Broodstock (BS)** - 28 days → Buy new coral stock
2. **Mid-Finish (MF)** - 30 days → Growing stage
3. **Final Sale (FS)** - 90 days → Ready to sell

### Actions
- **Buy Broodstock** - Costs $200, adds 100 corals to BS stage
- **Clean Tanks** - Takes 3 days, but restores full capacity (capacity reduced 50% when dirty)
- **Move Batches** - Manually move ready batches to the next stage
- **Fulfill Orders** - Complete orders from your FS inventory for money

### Strategy Tips
- Keep buying broodstock early to build up your pipeline
- Watch order deadlines - urgent orders (≤10 days) pulse red
- Clean tanks regularly to maintain capacity
- Balance cash flow - don't spend all your money at once!

## Game Features
- ⏱️ Time system with pause and speed controls (1x, 2x, 4x)
- 📦 Order system with deadlines and rewards
- 🏭 Capacity management across 3 production stages
- 💰 Resource management (money vs production capacity)
- ⚙️ **Comprehensive settings system** - customize all game parameters
- 💾 Settings persistence - your preferences are saved
- 📱 Mobile-friendly responsive design

## ⚙️ Customizable Settings

Click the **Settings** button to customize your game experience:

### Economy
- Starting money
- Broodstock cost and quantity
- Orders needed to win

### Cycle Times
- Broodstock (BS) duration
- Mid-Finish (MF) duration
- Final Sale (FS) duration

### Capacity
- Total farm capacity
- Per-stage capacities (BS, MF, FS)

### Cleaning
- Cleaning duration
- Capacity penalty when dirty

### Orders
- Order quantity ranges
- Deadline ranges
- Reward multiplier
- Order generation frequency
- Max simultaneous orders

**Note:** Changes to settings require a game restart to apply. Your settings are automatically saved to your browser's localStorage.

## Technical Details
- Pure HTML/CSS/JavaScript - no dependencies
- Works offline once loaded
- Responsive design for mobile and desktop
- Single file - easy to share!

Enjoy managing your coral farm! 🪸
