# AI Robot Football Rules: brief

Summary of [AI Robot Football Rules.pdf](<AI Robot Football Rules.pdf>). The PDF is the official source.

## Setup

| Item | Detail |
|------|--------|
| Organiser provides | Field, camera system, referee computer |
| Team does | Program robots (move, pass, score, defend) |
| Team size | 3 robots: 1 goalkeeper + 2 attackers |
| Field | about 5.2 x 3.7 m |
| Goal | 0.6 m wide |
| Goal area | 1.0 m wide x 0.5 m deep |
| Ball | Orange golf ball |

## Match

- Two 5-minute halves, 5-minute break between.
- One 2-minute timeout per team per match. Request when ball is out of play or with referee permission.
- More goals wins. Draw: penalty shootout, one kick each in turns until a winner emerges.

## The 6 rules (breaking one = foul)

1. Fully autonomous. No human control or commands during play.
2. No intentional or forceful collisions or pushing other robots.
3. Only the goalkeeper may enter its own goal area. All other robots, both teams, stay out.
4. Ball hold limit: goalkeeper 10 s, other robots 3 s. Then release.
5. No excessive kick or push force. Speed limit is set in starter code. Do not change it.
6. Touch robots only when the referee permits.

## Stops and restarts

- **Game stop:** on foul or when referee halts play.
- **Kick-off:** start of each half and after each goal. Ball at center spot, players stay in own half. Team that conceded kicks off.
- **Free kick:** after a foul or ball out of play. Ball placed at least 0.2 m inside the boundary line and outside goal area. Opponents stay at least 0.5 m away.
- **Stuck ball:** no action for 10 s, referee moves ball to nearest open spot.

## No movement (event rule)

Not in the official PDF. Added for this event.

- If the robots of both teams do not move for 30 s, the match in that slot is cancelled.
- The score is recorded as 0-0.

## Fouls

- Referee explains the foul, gives the other team a free kick.
- Repeat foul by same robot: leaves the field for 1 minute.
- Referee decision is final. Goal is learning, so a warning comes first when possible.

## Safety

- Know how to stop your robots before starting.
- No hands or feet in the field while robots move.
- Ask an adult to help with battery and charging equipment.
