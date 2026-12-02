# AI Robot Football 2026

3v3 autonomous robot football. Teams program robots to move, pass, score and defend using data from an organiser-provided camera system over a network. No building or soldering needed.

Full rules: [AI Robot Football Rules.pdf](<AI Robot Football Rules.pdf>)

## Rules in brief

### Setup

| Item | Detail |
|------|--------|
| Organiser provides | Field, camera system, referee computer |
| Team does | Program robots (move, pass, score, defend) |
| Team size | 3 robots: 1 goalkeeper + 2 attackers |
| Field | about 5.2 x 3.7 m |
| Goal | 0.6 m wide |
| Goal area | 1.0 m wide x 0.5 m deep |
| Ball | Orange golf ball |

### Match

- Two 5-minute halves, 5-minute break between.
- One 2-minute timeout per team per match. Request when ball is out of play or with referee permission.
- More goals wins. Draw: penalty shootout, one kick each in turns until a winner emerges.

### The 6 rules (breaking one = foul)

1. Fully autonomous. No human control or commands during play.
2. No intentional or forceful collisions or pushing other robots.
3. Only the goalkeeper may enter its own goal area. All other robots, both teams, stay out.
4. Ball hold limit: goalkeeper 10 s, other robots 3 s. Then release.
5. No excessive kick or push force. Speed limit is set in starter code. Do not change it.
6. Touch robots only when the referee permits.

### Stops and restarts

- **Game stop:** on foul or when referee halts play.
- **Kick-off:** start of each half and after each goal. Ball at center spot, players stay in own half. Team that conceded kicks off.
- **Free kick:** after a foul or ball out of play. Ball placed at least 0.2 m inside the boundary line and outside goal area. Opponents stay at least 0.5 m away.
- **Stuck ball:** no action for 10 s, referee moves ball to nearest open spot.

### Fouls

- Referee explains the foul, gives the other team a free kick.
- Repeat foul by same robot: leaves the field for 1 minute.
- Referee decision is final. Goal is learning, so a warning comes first when possible.

### Safety

- Know how to stop your robots before starting.
- No hands or feet in the field while robots move.
- Ask an adult to help with battery and charging equipment.

## Day 1: round robin (all 12 teams)

Round robin, 12 teams: every team plays every other team once = 66 matches. One field. Each slot = 3 min setup + 5 min match = 8 min. Start 09:00, lunch break 12:00 - 13:00, finish 18:52. Each team plays 11 matches. No team plays in two consecutive slots (at least one slot of rest between its matches). Side (Team A / Team B) is not balanced. Top 6 teams advance to Day 2.

| Slot | Setup (3 min) | Match (5 min) | Team A | Team B |
|------|---------------|---------------|--------|--------|
| 1 | 09:00 - 09:03 | 09:03 - 09:08 | Team 3 | Team 10 |
| 2 | 09:08 - 09:11 | 09:11 - 09:16 | Team 1 | Team 12 |
| 3 | 09:16 - 09:19 | 09:19 - 09:24 | Team 5 | Team 8 |
| 4 | 09:24 - 09:27 | 09:27 - 09:32 | Team 6 | Team 7 |
| 5 | 09:32 - 09:35 | 09:35 - 09:40 | Team 2 | Team 11 |
| 6 | 09:40 - 09:43 | 09:43 - 09:48 | Team 4 | Team 9 |
| 7 | 09:48 - 09:51 | 09:51 - 09:56 | Team 5 | Team 6 |
| 8 | 09:56 - 09:59 | 09:59 - 10:04 | Team 3 | Team 8 |
| 9 | 10:04 - 10:07 | 10:07 - 10:12 | Team 12 | Team 10 |
| 10 | 10:12 - 10:15 | 10:15 - 10:20 | Team 2 | Team 9 |
| 11 | 10:20 - 10:23 | 10:23 - 10:28 | Team 1 | Team 11 |
| 12 | 10:28 - 10:31 | 10:31 - 10:36 | Team 4 | Team 7 |
| 13 | 10:36 - 10:39 | 10:39 - 10:44 | Team 12 | Team 8 |
| 14 | 10:44 - 10:47 | 10:47 - 10:52 | Team 1 | Team 10 |
| 15 | 10:52 - 10:55 | 10:55 - 11:00 | Team 3 | Team 6 |
| 16 | 11:00 - 11:03 | 11:03 - 11:08 | Team 2 | Team 7 |
| 17 | 11:08 - 11:11 | 11:11 - 11:16 | Team 11 | Team 9 |
| 18 | 11:16 - 11:19 | 11:19 - 11:24 | Team 4 | Team 5 |
| 19 | 11:24 - 11:27 | 11:27 - 11:32 | Team 12 | Team 6 |
| 20 | 11:32 - 11:35 | 11:35 - 11:40 | Team 11 | Team 7 |
| 21 | 11:40 - 11:43 | 11:43 - 11:48 | Team 3 | Team 4 |
| 22 | 11:48 - 11:51 | 11:51 - 11:56 | Team 1 | Team 9 |
| - | | 12:00 - 13:00 | **Lunch break** | |
| 23 | 13:00 - 13:03 | 13:03 - 13:08 | Team 2 | Team 5 |
| 24 | 13:08 - 13:11 | 13:11 - 13:16 | Team 10 | Team 8 |
| 25 | 13:16 - 13:19 | 13:19 - 13:24 | Team 9 | Team 7 |
| 26 | 13:24 - 13:27 | 13:27 - 13:32 | Team 10 | Team 6 |
| 27 | 13:32 - 13:35 | 13:35 - 13:40 | Team 12 | Team 4 |
| 28 | 13:40 - 13:43 | 13:43 - 13:48 | Team 2 | Team 3 |
| 29 | 13:48 - 13:51 | 13:51 - 13:56 | Team 1 | Team 8 |
| 30 | 13:56 - 13:59 | 13:59 - 14:04 | Team 11 | Team 5 |
| 31 | 14:04 - 14:07 | 14:07 - 14:12 | Team 12 | Team 2 |
| 32 | 14:12 - 14:15 | 14:15 - 14:20 | Team 9 | Team 5 |
| 33 | 14:20 - 14:23 | 14:23 - 14:28 | Team 11 | Team 3 |
| 34 | 14:28 - 14:31 | 14:31 - 14:36 | Team 10 | Team 4 |
| 35 | 14:36 - 14:39 | 14:39 - 14:44 | Team 1 | Team 7 |
| 36 | 14:44 - 14:47 | 14:47 - 14:52 | Team 8 | Team 6 |
| 37 | 14:52 - 14:55 | 14:55 - 15:00 | Team 9 | Team 3 |
| 38 | 15:00 - 15:03 | 15:03 - 15:08 | Team 10 | Team 2 |
| 39 | 15:08 - 15:11 | 15:11 - 15:16 | Team 1 | Team 6 |
| 40 | 15:16 - 15:19 | 15:19 - 15:24 | Team 7 | Team 5 |
| 41 | 15:24 - 15:27 | 15:27 - 15:32 | Team 8 | Team 4 |
| 42 | 15:32 - 15:35 | 15:35 - 15:40 | Team 11 | Team 12 |
| 43 | 15:40 - 15:43 | 15:43 - 15:48 | Team 6 | Team 4 |
| 44 | 15:48 - 15:51 | 15:51 - 15:56 | Team 10 | Team 11 |
| 45 | 15:56 - 15:59 | 15:59 - 16:04 | Team 8 | Team 2 |
| 46 | 16:04 - 16:07 | 16:07 - 16:12 | Team 9 | Team 12 |
| 47 | 16:12 - 16:15 | 16:15 - 16:20 | Team 1 | Team 5 |
| 48 | 16:20 - 16:23 | 16:23 - 16:28 | Team 7 | Team 3 |
| 49 | 16:28 - 16:31 | 16:31 - 16:36 | Team 1 | Team 4 |
| 50 | 16:36 - 16:39 | 16:39 - 16:44 | Team 8 | Team 11 |
| 51 | 16:44 - 16:47 | 16:47 - 16:52 | Team 6 | Team 2 |
| 52 | 16:52 - 16:55 | 16:55 - 17:00 | Team 7 | Team 12 |
| 53 | 17:00 - 17:03 | 17:03 - 17:08 | Team 9 | Team 10 |
| 54 | 17:08 - 17:11 | 17:11 - 17:16 | Team 5 | Team 3 |
| 55 | 17:16 - 17:19 | 17:19 - 17:24 | Team 8 | Team 9 |
| 56 | 17:24 - 17:27 | 17:27 - 17:32 | Team 4 | Team 2 |
| 57 | 17:32 - 17:35 | 17:35 - 17:40 | Team 6 | Team 11 |
| 58 | 17:40 - 17:43 | 17:43 - 17:48 | Team 7 | Team 10 |
| 59 | 17:48 - 17:51 | 17:51 - 17:56 | Team 5 | Team 12 |
| 60 | 17:56 - 17:59 | 17:59 - 18:04 | Team 1 | Team 3 |
| 61 | 18:04 - 18:07 | 18:07 - 18:12 | Team 4 | Team 11 |
| 62 | 18:12 - 18:15 | 18:15 - 18:20 | Team 5 | Team 10 |
| 63 | 18:20 - 18:23 | 18:23 - 18:28 | Team 1 | Team 2 |
| 64 | 18:28 - 18:31 | 18:31 - 18:36 | Team 3 | Team 12 |
| 65 | 18:36 - 18:39 | 18:39 - 18:44 | Team 6 | Team 9 |
| 66 | 18:44 - 18:47 | 18:47 - 18:52 | Team 7 | Team 8 |

> Note: official match length is 2 x 5 min halves + 5 min break (15 min). A 5-minute match is shorter than that, so it fits only a shortened format. Slot 22 ends 11:56. Slot 23 would run past 12:00, so it starts after lunch at 13:00. No other breaks.

### Day 1 ranking

Win = 3 points, loss = 0 (a draw goes to a penalty shootout, so every match has a winner). Rank by points. Ties broken by head-to-head result, then goal difference, then goals scored.

## Day 2: group stage and final (top 6 teams)

Top 6 teams from Day 1 are seeded by Day 1 rank and split into 2 groups of 3 (snake seeding so groups are even):

| Group A | Group B |
|---------|---------|
| Rank 1 | Rank 2 |
| Rank 4 | Rank 3 |
| Rank 5 | Rank 6 |

- Each group plays round robin: 3 matches per group, each team plays 2.
- Group winner (same points and tie-break as Day 1) goes to the final.
- Same slot format as Day 1: 3 min setup + 5 min match = 8 min. Start 09:00, finish 09:56. No lunch break needed.
- Group A and Group B matches alternate, so no team plays in two consecutive slots.

| Slot | Setup (3 min) | Match (5 min) | Stage | Team A | Team B |
|------|---------------|---------------|-------|--------|--------|
| 1 | 09:00 - 09:03 | 09:03 - 09:08 | Group A | Rank 1 | Rank 4 |
| 2 | 09:08 - 09:11 | 09:11 - 09:16 | Group B | Rank 2 | Rank 3 |
| 3 | 09:16 - 09:19 | 09:19 - 09:24 | Group A | Rank 1 | Rank 5 |
| 4 | 09:24 - 09:27 | 09:27 - 09:32 | Group B | Rank 2 | Rank 6 |
| 5 | 09:32 - 09:35 | 09:35 - 09:40 | Group A | Rank 4 | Rank 5 |
| 6 | 09:40 - 09:43 | 09:43 - 09:48 | Group B | Rank 3 | Rank 6 |
| 7 | 09:48 - 09:51 | 09:51 - 09:56 | **Final** | Group A winner | Group B winner |
