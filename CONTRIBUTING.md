# Contributing to REAL SPORTS ARCADE

Thanks for wanting to build with us! Adding a new webcam motion-controlled 3D mini-game takes just 3 steps:

1. **Create a Sport Class** in `index.html` implementing `constructor(scene, camera, sfx, tracker, onEnd)`, `update(dt)`, `triggerServe()`, and `dispose()`.
2. **Read Live Webcam Pose Data** from `this.tracker.pose`:
   - Dominant hand: `handX`, `handY`, `velX`, `velY`, `speed`, `wristTilt`
   - Dual hands: `lHandX`, `lHandY`, `rHandX`, `rHandY`
   - Upper body / leaning / crouching: `headX`, `headY` compared against `tracker.neutralHeadX` and `tracker.neutralHeadY`
3. **Register Your Game**:
   - Add a `.game-card` in `#screen-hub` with `data-play="YOUR_SPORT_KEY"`
   - Wire `YOUR_SPORT_KEY` inside `RealSportsArcade.launchSport()`

### Good First Issues
- Add a 2-player local split-screen mode for Table Tennis or Air Hockey
- Add custom arena lighting themes (Day / Sunset / Cyberpunk Neon)
- Add a new mini-game (e.g., Golf Putting, Darts, Kayak Rowing, or Volleyball)
