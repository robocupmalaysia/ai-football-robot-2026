# AI Robot Football 2026

3v3 autonomous robot football. Teams program robots to move, pass, score and defend using data from an organiser-provided camera system over a network. No building or soldering needed.

## Table of contents

- [Rules](#rules)
- [Slides](#slides)
- [Event days](#event-days)
- [Schedule](#schedule)
- [Robot IDs](#robot-ids)
- [Scoreboard](#scoreboard)
  - [Round robin standings](#round-robin-standings)
  - [Day 4 knockout](#day-4-knockout)
  - [Final ranking](#final-ranking)
  - [Awards](#awards)

## Rules

Rules in brief: [RULES.md](RULES.md). Official rules: [AI Robot Football Rules.pdf](<AI Robot Football Rules.pdf>).

## Slides

Workshop slides: [ai-football-robot-slide.pdf](ai-football-robot-slide.pdf).

## Event days

| Day | Date | What |
|-----|------|------|
| Day 1 | 3 Dec 2026 | Setup day |
| Day 2 | 4 Dec 2026 | Workshop |
| Day 3 | 5 Dec 2026 | Competition: round robin, all 12 teams, 2 fields |
| Day 4 | 6 Dec 2026 | Competition: last 13 round robin matches from 14:00, then knockout from 15:45, top 8 teams, 2 fields |

## Schedule

Team list, full day-by-day schedule, match order and ranking rules: [SCHEDULE.md](SCHEDULE.md).

## Robot IDs

Robot IDs for each team: [ROBOT_IDS.md](ROBOT_IDS.md).

## Scoreboard

Fill in after each match. P = played, W = won, D = drawn, L = lost, GF = goals for, GA = goals against, GD = GF - GA, Pts = points (win 3, draw 1, loss 0). Penalty shootout goals do not count in GF/GA. Ranking rules are in [Round robin ranking](SCHEDULE.md#round-robin-ranking).

### Round robin standings

Top 8 (rank 1 to 8) advance to the knockout. Write the final rank in the Rank column.

All 66 round robin matches played. Values from the `official_scoreboard` sheet tab. MRSM Sultan Azlan Shah and MRSM Kuantan are level on rank 7 there, so rank 8 is not assigned.

| Rank | Team | P | W | D | L | GF | GA | GD | Pts |
|------|------|---|---|---|---|----|----|----|-----|
| 1 | MRSM Alor Gajah | 11 | 7 | 3 | 1 | 14 | 1 | 13 | 24 |
| 2 | MRSM Gerik | 11 | 5 | 6 | 0 | 8 | 0 | 8 | 21 |
| 3 | MRSM Kuala Klawang | 11 | 3 | 8 | 0 | 5 | 0 | 5 | 17 |
| 4 | MRSM Merbok | 11 | 1 | 9 | 1 | 1 | 1 | 0 | 12 |
| 5 | MRSM Jeli | 11 | 1 | 8 | 2 | 1 | 2 | -1 | 11 |
| 6 | MRSM Tun Abdul Razak | 11 | 1 | 8 | 2 | 1 | 4 | -3 | 11 |
| 7 | MRSM Sultan Azlan Shah | 11 | 1 | 8 | 2 | 1 | 5 | -4 | 11 |
| 7 | MRSM Kuantan | 11 | 1 | 8 | 2 | 1 | 5 | -4 | 11 |
| 9 | MRSM Batu Pahat | 11 | 0 | 10 | 1 | 0 | 2 | -2 | 10 |
| 10 | MRSM Gemencheh | 11 | 0 | 9 | 2 | 0 | 3 | -3 | 9 |
| 11 | MRSM Parit | 11 | 0 | 8 | 3 | 0 | 5 | -5 | 8 |
| 12 | MRSM Betong | 11 | 0 | 7 | 4 | 0 | 4 | -4 | 7 |

### Day 4 knockout

Seeds from the `official_scoreboard` sheet tab. MRSM Sultan Azlan Shah and MRSM Kuantan were tied on rank 7 there. A random draw decided: MRSM Kuantan takes seed 7, MRSM Sultan Azlan Shah takes seed 8.

| Match | Team A | Score A | Score B | Team B | Winner |
|-------|--------|---------|---------|--------|--------|
| Group A semifinal 1 | MRSM Alor Gajah (Rank 1) | 2 | 0 | MRSM Sultan Azlan Shah (Rank 8) | MRSM Alor Gajah |
| Group B semifinal 1 | MRSM Gerik (Rank 2) | 0 | 0 | MRSM Kuantan (Rank 7) | MRSM Gerik (penalties 2-1) |
| Group A semifinal 2 | MRSM Merbok (Rank 4) | 0 | 0 | MRSM Jeli (Rank 5) | MRSM Merbok (penalties 1-0) |
| Group B semifinal 2 | MRSM Kuala Klawang (Rank 3) | 1 | 0 | MRSM Tun Abdul Razak (Rank 6) | MRSM Kuala Klawang |
| Group A final | MRSM Alor Gajah | 1 | 0 | MRSM Merbok | MRSM Alor Gajah |
| Group B final | MRSM Gerik | 0 | 0 | MRSM Kuala Klawang | MRSM Gerik (penalties 1-0) |
| 3rd place | MRSM Merbok | 0 | 0 | MRSM Kuala Klawang | MRSM Kuala Klawang (golden goal) |
| Final | MRSM Alor Gajah | 0 | 0 | MRSM Gerik | MRSM Alor Gajah (golden goal) |

Bracket. Number in brackets is the round robin seed. Scores are after normal time; a drawn match is decided by penalties, or by a golden goal in the 3rd place match and the final (shown in the Winner column).

```
GROUP A                                                          DAY 4 KNOCKOUT                                                         GROUP B

Alor Gajah (1) ─────────┐                                                                                             ┌────────────── Gerik (2)
                        ├───Alor Gajah──┐                                                             ┌─────Gerik─────┤
Sultan Azlan Shah (8) ──┘               │                     Champion: Alor Gajah                    │               └──────────── Kuantan (7)
                                        ├───Alor Gajah─────────────[ FINAL ]────────────────Gerik─────┤
Merbok (4) ─────────────┐               │                                                             │               ┌────── Kuala Klawang (3)
                        ├─────Merbok────┘                          3RD PLACE                          └─Kuala Klawang─┤
Jeli (5) ───────────────┘                                    Winner: Kuala Klawang                                    └──── Tun Abdul Razak (6)
```

### Final ranking

| Place | Team |
|-------|------|
| 1st | MRSM Alor Gajah |
| 2nd | MRSM Gerik |
| 3rd | MRSM Kuala Klawang |
| 4th | MRSM Merbok |

### Awards

| Award | Team |
|-------|------|
| 1st place 🥇 | MRSM Alor Gajah |
| 2nd place 🥈 | MRSM Gerik |
| 3rd place 🥉 | MRSM Kuala Klawang |
| Golden Shoes 👟 | MRSM Alor Gajah |
| Rising Star 🌟 | MRSM Merbok |
| Best Technical 🛠️ | MRSM Gerik |
