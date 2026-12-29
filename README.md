# Mini Football

A 3D football game that combines sports and action. Players must defeat opponents, collect coins and score a goal to win.

[Play on itch.io](https://jagung-production.itch.io/mini-football) · [Trailer](https://youtu.be/PfT0BMlK3Bw) · [Portfolio](https://afriza-jein.vercel.app/en/)

[![Mini Football gameplay](https://afriza-jein.vercel.app/media/football.webp)](https://youtu.be/PfT0BMlK3Bw)

## My contribution and use of AI

I used AI throughout the development of Mini Football, from planning concepts and designing mechanics to creating assets, designing interfaces, writing code, testing in Unity and publishing on itch.io. I guided the AI according to each game’s goals, reviewed the results and refined anything that felt off during playtesting.

## When does a goal count?

Players unlock the goal by defeating opponents and collecting their coins.

| Event | Mission response |
| --- | --- |
| An opponent falls | Record the defeat and drop a coin. |
| A player collects a coin | Update the counter and check both objectives. |
| The ball reaches the goal | Award the win only when both objectives are complete. |

## Why keep two counters?

Defeating the last opponent can leave a coin on the field. If the goal opened on the last defeat, players could skip the pickup. The mission tracks defeats and pickups separately. Both totals must reach the enemy count before the goal unlocks.

The HUD shows health, time, coins and score. The mission decides whether scoring is allowed.

**Try it:** Leave one coin behind after defeating the last opponent. Check the goal, collect the remaining coin, then try scoring again.

[Muhammad Afriza Jein](https://github.com/jajajagung) · [Independent C# demo](https://github.com/jajajagung/unity-gameplay-showcase)
