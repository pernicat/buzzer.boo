# buzzer.boo requirements

The first release should let a facilitator run a spoken quiz with people
using their own browsers. A **round** is one opportunity to buzz in.
A single question can span several rounds if the facilitator wants to
give the group another attempt.

## MVP acceptance criteria

### Create and share a room

As a facilitator, I can invite a group without setting up accounts.

- Creating a room gives me a participant link I can share.
- Opening that link lets someone join without granting facilitator controls.
- Buzzes and resets in one room have no effect on another room.

### Join a game

As a participant, I can open the link, enter a display name, and play
without installing an app or signing in.

- If my display name is taken in this room, I’m asked to choose another
  before joining. The original participant keeps their name.
- I can use **Buzz in** only when buzzing is open and I’m eligible.
- If I join a locked round, I see who buzzed in and cannot replace them.

### Decide who answers

As a facilitator, I can identify one person to answer even if several
people buzz at nearly the same time.

- The first valid buzz the server processes for an open round wins.
- Everyone connected to the room sees the same winner’s display name.
- The round locks immediately. Repeated taps and later buzzes cannot
  change the result, even if the winner disconnects.

### Control buzzing

As a facilitator, I decide when to accept buzzes and whether to continue
the current question or move on.

- New rooms start closed. The server rejects buzzes until I explicitly
  open buzzing. Only I can open, reopen, or advance to the next question.
- After a wrong answer, **Reopen buzzing** clears the winner and opens
  another round for everyone who has yet to answer this question.
  An unsuccessful buzz does not count as an answer.
- If Alex and then Sam answer incorrectly, neither can buzz on the third
  attempt. Their buttons stay disabled and the server rejects their buzzes.
- **Next question** clears the result and restores everyone’s eligibility.
  Buzzing stays closed until I open it, even if nobody answered previously.
- Delayed buzzes and duplicate controls from earlier rounds have no effect.

### Recover from a lost connection

As a player or facilitator, I can tell when my controls are unavailable.

- While disconnected, I cannot buzz or use facilitator controls.
- When I reconnect to an active room, I see its current state before
  controls become available. If someone won while I was away, I see
  that result.

## Operating constraints

- Run one server instance with rooms held in memory. A restart ends
  all rooms. Inactive rooms eventually expire.
- Use WebSockets for buzzing. Each change in room state updates connected
  browsers without a page reload.
- Network delay can affect close calls. The result is suitable for
  informal play and carries no guarantee of competitive timing accuracy.

See [Architecture](ARCHITECTURE.md) for the proposed implementation.

## Outside the first release

The facilitator supplies questions, judges answers, and keeps score.
Accounts, saved settings, question banks, automatic scoring, team
management, and coordination across servers can wait.

## Open questions

- How long can a room sit idle before it expires?
- What should happen if the facilitator refreshes or closes the tab?
