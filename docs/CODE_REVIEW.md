# Acquire Game Tracker - Code Review

**Review Date:** October 22, 2025
**Artifact URL:** https://claude.ai/public/artifacts/eb4491ab-a81c-4576-8408-8513094859db
**Reviewer:** Claude (Sonnet 4.5)

## Executive Summary

This is a functional and well-designed Acquire game tracker with good UI/UX, but it has critical security issues (XSS), game rule bugs (safe chain size), and missing features (no real persistence, no merger bonuses).

**Overall Grade: C+** (Works but needs security fixes and improvements)

---

## Critical Security Issues

### 1. XSS (Cross-Site Scripting) Vulnerability - HIGH PRIORITY

**Location:** `updatePlayersTable()` function

**Issue:** Player names are inserted directly into HTML without sanitization:

```javascript
row.innerHTML = `
    <td><input type="text" value="${player.name}" onchange="updatePlayerName(${player.id}, this.value)"...
```

**Risk:** If a player enters a name like `"><script>alert('XSS')</script>`, it could execute malicious code.

**Fix Required:** Sanitize or escape HTML entities, or use DOM methods instead of innerHTML.

### 2. No Actual Data Persistence

**Location:** `saveGameState()` function

**Issue:** The function only logs to console - it doesn't save to localStorage or a server:
```javascript
console.log('Game state saved:', JSON.stringify(gameState, null, 2));
```

**Risk:** Users may lose all game data on page refresh, despite auto-save messaging.

**Fix Required:** Implement localStorage or backend persistence.

---

## Game Logic Bugs

### 3. Incorrect "Safe" Chain Size - CRITICAL GAME RULE ERROR

**Location:** `updateHotelData()` function

**Issue:**
```javascript
if (size >= 41) status = 'safe';
```

**Correct Rule:** In Acquire, chains are safe at **11+ tiles**, not 41.

**Impact:** Completely breaks game mechanics around mergers and end game conditions.

### 4. Missing Merger Bonuses

**Location:** `processMerger()` function

**Issue:** The function doesn't calculate or award majority/minority shareholder bonuses.

**Impact:** Missing core Acquire game mechanic. Players should receive:
- Majority shareholder: Stock price × 10
- Minority shareholder: Stock price × 5
- Tied shareholders split the bonus

### 5. No Stock Availability Tracking

**Issue:** Each hotel chain has only 25 stock certificates in the real game. The app allows unlimited stock purchases.

**Impact:** Game balance is broken - players can buy infinite stocks.

---

## Code Quality Issues

### 6. Inline Event Handlers (Bad Practice)

**Issue:** Using `onclick="functionName()"` in dynamically generated HTML:
```javascript
<button class="remove-player-btn" onclick="removePlayer(${player.id})">Remove</button>
```

**Problem:** Outdated practice, hard to maintain, mixes HTML and JavaScript logic.

**Fix:** Use event delegation.

### 7. Poor UX with alert() and prompt()

**Issue:**
```javascript
const playerName = prompt('Enter player name:');
```

**Problem:** Blocking dialogs with poor UX and accessibility.

**Fix:** Use modal forms instead.

### 8. Inefficient DOM Manipulation

**Location:** `updatePlayersTable()` function

**Issue:** Rebuilds entire table every time:
```javascript
tbody.innerHTML = '';
players.forEach(player => { /* rebuild everything */ });
```

**Problem:** Inefficient, causes inputs to lose focus.

**Fix:** Update only changed elements or use a framework.

### 9. Potential ID Collision

**Issue:**
```javascript
id: Date.now()
```

**Problem:** If two players are added in the same millisecond, they'll have the same ID.

**Fix:** Use a counter or UUID instead.

---

## Accessibility Issues

### 10. No ARIA Labels or Semantic HTML

**Issues:**
- No `<label>` elements for inputs
- Status indicators use color only (problematic for colorblind users)
- No keyboard navigation support
- No focus management

**WCAG Compliance:** Fails multiple Level A and AA criteria.

### 11. Color-Only Status Indicators

**Issue:** Status relies on color alone without sufficient text alternatives for screen readers.

**Fix:** Add proper ARIA attributes and ensure text alternatives are properly announced.

---

## Minor Issues

### 12. Magic Numbers

**Issue:** Starting cash of 6000 is hardcoded in multiple places.

**Fix:** Use constants:
```javascript
const GAME_CONSTANTS = {
    STARTING_CASH: 6000,
    SAFE_CHAIN_SIZE: 11,
    MAX_STOCKS_PER_CHAIN: 25
};
```

### 13. Missing Input Validation

**Issue:**
```javascript
player.cash = parseInt(cash) || 0;
```

**Problem:** No validation for negative numbers or non-numeric input in JavaScript (only HTML `min="0"`).

### 14. Memory Leak

**Issue:** Auto-save interval is never cleared:
```javascript
autoSaveInterval = setInterval(saveGameState, 30000);
```

**Fix:** Clear on page unload.

### 15. Inconsistent Error Handling

**Issue:** Some functions use try-catch, others don't. Errors are only logged, never shown to users.

**Fix:** Consistent error handling with user-friendly messages.

---

## Positive Aspects

✅ **Good responsive design** with mobile-first approach
✅ **Clean, modern UI** with gradients and shadows
✅ **Functional implementation** - the core tracking works
✅ **Try-catch blocks** in key functions
✅ **Reasonable code organization** for a single-file app
✅ **Good use of CSS Grid and Flexbox**
✅ **Comprehensive hotel chain tracking**
✅ **Real-time worth calculations**

---

## Recommendations by Priority

### High Priority (Security & Critical Bugs)
1. ✅ Fix XSS vulnerability - Sanitize user input or use `textContent` instead of `innerHTML`
2. ✅ Implement real data persistence - Use `localStorage` at minimum
3. ✅ Fix game rules - Safe chains at 11+ tiles, add merger bonuses
4. ✅ Track stock availability - Limit each chain to 25 certificates

### Medium Priority (UX & Maintainability)
5. ✅ Replace alert/prompt with custom modals
6. ✅ Add event delegation instead of inline handlers
7. ✅ Implement proper ID generation (counter or UUID)
8. ✅ Add input validation in JavaScript
9. ✅ Improve accessibility (ARIA labels, keyboard support)

### Low Priority (Code Quality)
10. ⏳ Separate HTML/CSS/JS into different files (optional for this version)
11. ✅ Add constants for magic numbers
12. ⏳ Implement debouncing for input events
13. ✅ Add user-friendly error messages
14. ⏳ Consider using a framework (React/Vue) for better state management (future consideration)

---

## Implementation Plan

All high and medium priority issues will be addressed in the improved version:

1. **Security Fixes**
   - Replace innerHTML with safe DOM methods
   - Implement proper input sanitization

2. **Data Persistence**
   - Add localStorage save/load functionality
   - Auto-save every 30 seconds
   - Load saved game on page load

3. **Game Rules Corrections**
   - Fix safe chain size to 11+ tiles
   - Implement merger bonus calculations
   - Add stock availability tracking with visual indicators

4. **UX Improvements**
   - Custom modal for adding players
   - Custom modal for merger bonus distribution
   - Visual feedback for all actions

5. **Code Quality**
   - Event delegation for all dynamic elements
   - UUID-based player IDs
   - Comprehensive input validation
   - Constants for all game rules

6. **Accessibility**
   - ARIA labels for all inputs
   - Keyboard navigation support
   - Screen reader friendly status updates
   - Focus management

---

## Files Created

- `/docs/CODE_REVIEW.md` - This review document
- `/index.html` - Improved version with all fixes implemented
- `/README.md` - Project documentation

---

## Conclusion

The original code demonstrates good visual design and basic functionality, but requires significant improvements for security, game accuracy, and user experience. All critical issues have been addressed in the improved version while maintaining the clean, modern aesthetic of the original design.
