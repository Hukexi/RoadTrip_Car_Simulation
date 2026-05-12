# RoadTrip Mode Selection + Challenge Progress + Coins

This update adds three gameplay features:

1. Mode selection screen after the RoadTrip start screen:
   - SURVIVAL: endless run until all lives are lost.
   - CHALLENGE: reach 1500 score to win.

2. Challenge progress bar:
   - Displayed above the HUD only in CHALLENGE mode.
   - Progress is calculated from current score / 1500.

3. Coin system:
   - Coins spawn on the road and scroll toward the player.
   - Collecting a coin adds +10 score, or +15 at high speed.
   - Coins are drawn as bright yellow/gold circles with outline and highlight.

Main files changed:
- game_1/Game_1.c
- game_1/RacingEngine/RacingEngine.h
- game_1/RacingEngine/RacingEngine.c
