# Weekly Food Hunting 🍽️

Automated weekly restaurant recommendations for Singapore weekend dining.

## How it works
- Every **Thursday at 8:30 AM SGT**, a Claude AI remote task:
  1. Reads `dining_history.md` to check past choices
  2. Searches for trending, new, and well-reviewed restaurants in Singapore
  3. Picks 3 options (mix of safe & adventurous)
  4. Sends recommendations via Gmail
- After each weekend, feedback is logged to `dining_history.md`

## Files
- `user_profile.md` — Dining preferences, allergies, budget
- `dining_history.md` — Running log of weekly picks and feedback
