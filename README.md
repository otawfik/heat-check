# Heat Check

I built Heat Check, a workout tracker for iPhone that plays like a game. You log your sets, earn XP and level up. Train on schedule and your fighter catches fire; skip your planned days and he freezes.

**[Download on the App Store](https://apps.apple.com/us/app/heat-check-gym-workout-log/id6851287806)** (free, 100+ downloads, no account, no ads)

[![Heat Check: a gym workout tracker that plays like a game](images/cover.png)](https://apps.apple.com/us/app/heat-check-gym-workout-log/id6851287806)

Made with React Native, Expo, TypeScript and Expo Router. The source code is in a private repo; this page shows what the app does and how it's put together.

## Screenshots

<p>
  <img src="images/01-heat.png" width="24%" alt="Home screen: level, rank, week streak and today's workout">
  <img src="images/02-pr.png" width="24%" alt="Live workout with a New PR stamp and the rest timer">
  <img src="images/03-recovery.png" width="24%" alt="Body map showing how recovered each muscle is">
  <img src="images/04-badges.png" width="24%" alt="Badge collection">
</p>
<p>
  <img src="images/05-boss.png" width="24%" alt="Training tracks, weekly bounties and the monthly boss">
  <img src="images/06-strength.png" width="24%" alt="Stats screen with Strength Score and Cardio Score">
  <img src="images/07-sports.png" width="24%" alt="Picking a sport to log">
  <img src="images/08-wrapped.png" width="24%" alt="Year in review">
</p>

## Heat

Heat is a 0 to 100 streak meter. Sessions raise it and missed planned days lower it; rest days don't count against you. At 100 the fighter is on fire, and staying that way for weeks at a time unlocks new flame colors.

![Every fire level, from gone cold to the rainbow flame at 42 days](images/fire-levels.png)

The weekly colors shown here are from version 1.0.2.

## Features

- Workout logger with last session's numbers beside every set, a rest timer, a plate calculator and warm-up sets
- Coach that suggests when to add weight, using double progression
- 63 exercises with form tips, custom exercises, and 24 sports logged by minutes and intensity
- XP, 11 ranks, weekly bounties, a boss each month, badges, and an unlock at every level up to 50
- Strength Score from squat, bench and deadlift against body weight, and a Cardio Score from weekly minutes
- Recovery body map that takes longer to clear after heavier sessions
- Weekly plan with six built-in routines, a Monday recap and a year-in-review story
- English, Spanish, French and Arabic, with a right-to-left layout for Arabic
- Light and dark mode, Reduce Motion support, JSON export and one-tap erase

## How it works

Everything is stored on the phone. There is no backend and no analytics.

XP, levels, badges and Heat are calculated from the workout history instead of being saved as totals. If you delete a workout, everything it earned goes away with it, and the numbers can't drift apart.

The game rules are plain TypeScript modules, separate from the screens, so they can be tested without rendering anything. The full-history pass reruns only when the data or the calendar day changes, not on every timer tick.

State is saved to AsyncStorage with a debounced writer that also saves when the app goes to the background. Older saves load with defaults for any fields added since.

## Tests

322 unit tests cover the game rules, saving and loading, and translations. GitHub Actions runs the typecheck, lint and tests on every push.

## Links

- [App Store](https://apps.apple.com/us/app/heat-check-gym-workout-log/id6851287806)
- [Privacy policy](https://otawfik.github.io/heatcheck-site/privacy.html)
