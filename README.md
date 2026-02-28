# EXTRACTION ECONOMY v7.1 - Sanitized Pacing Engine

**Test Link:** [https://github.com/theTotesmagoats/extraction-economy-v7.1-sanitized/blob/main/index.html](https://github.com/theTotesmagoats/extraction-economy-v7.1-sanitized/blob/main/index.html)

## What's New in v7.1

This version fixes critical state machine issues from v7.0:

### ✅ Fixed Issues
- **State Machine Scub**: Completely removed `sim_running` variable that caused silent failures
- **Memory Pacing System**: Added `state.last_speed` to cache speed preferences across modal interruptions
- **Auto-Pause/Resume**: Engine now remembers your pacing speed when opening modals and automatically resumes
- **Pacing Math Fixed**: 2x speed correctly set to 1.25 seconds (exactly half of 1x's 2.5 seconds)

### 🎮 Game Overview

**EXTRACTION ECONOMY** is a simulation where you play as the CEO of Cander Creative, maximizing extraction while balancing:
- Board fiduciary expectations
- State antitrust regulators  
- Consumer satisfaction
- Engineering morale
- Market alternative threats

### 🛠 Controls
- **Pause/1X/2X Buttons**: Control game speed (crucial for strategy!)
- **Protocols**: Choose which extraction strategies to implement
- **Inbox**: Read Advisor/Counsel conflict notifications

### 🔧 Technical Details
- Monthly cycles instead of quarterly (more granular pacing)
- Advisor/Counsel conflict system with moral dilemmas
- Memory pacing preserves your speed state during interruptions
- All financial values properly scaled for monthly gameplay

**Repository:** [theTotesmagoats/extraction-economy-v7.1-sanitized](https://github.com/theTotesmagoats/extraction-economy-v7.1-sanitized)

---

*Note: This is a simulation of monopolistic rent-seeking behavior for educational purposes.*
