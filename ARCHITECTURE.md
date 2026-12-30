# buzzer.boo architecture

The first release should let a group start playing from a shared link and give the facilitator a single answer to “Who buzzed first?” The facilitator handles questions, judging, and scoring.

## Technology decisions

| Component | Decided | Still open |
| --- | --- | --- |
| Backend (`backend/`) | Rust | Web framework |
| Deployment | Single backend instance with all room state in memory | Hosting provider |
| Frontend (`frontend/`) | TypeScript and React | Build system and CSS framework |
| Real-time communication | WebSockets for buzzing | Message format |

The rest of this document describes a proposed MVP design.

## Room lifecycle

One Rust server keeps active rooms in memory. The facilitator receives a private session and a separate participant link. On join, the server checks and reserves the display name in one operation. If the name is taken, the newcomer must choose another. The server associates each participant’s room-local ID with their WebSocket connection.

Each room tracks a round number, a set of participant IDs that have answered the current question, and one of three states.

- **Closed** — The initial state and the state after moving to the next question. Only the facilitator can open buzzing.
- **Open** — The server accepts buzzes from eligible participants.
- **Locked** — The first valid buzz identifies the winner. After a wrong answer, the facilitator can explicitly reopen buzzing for the remaining participants.

## Choosing the first buzz

The server processes events one at a time within each room. The first valid buzz it processes wins. Checking that the round is open and recording the winner happen in the same operation, before the server broadcasts the result.

| Message | Direction | Behavior |
| --- | --- | --- |
| `open(round)` | Facilitator → server | Open a closed round. |
| `buzz(round)` | Participant → server | In an open round, reject anyone who already answered. Otherwise lock the round and record the winner. |
| `reopen(round)` | Facilitator → server | In a locked round, add the winner to the answered set, clear the winner, and open a new round for the same question. |
| `next_question(round)` | Facilitator → server | From any state, clear the winner and answered set and start a new closed round. |
| `state(round, status, winner, can_buzz)` | Server → client | Send the current result and the recipient’s eligibility on join, reconnect, and every state change. |

Verify the sender’s role and round number on every command. Both reopening and advancing increment the room’s round number, so stale buzzes and duplicate resets cannot affect the new round. Preserve a returning participant’s ID across reconnects so a dropped connection cannot restore eligibility.

Network delay and server scheduling can affect close calls. The server uses its own processing order without comparing device clocks. This trade-off suits informal games where precise timing is unnecessary.

## Disconnects and storage

Clients disable controls while disconnected and wait for fresh room state after reconnecting. A winning buzz stands even if the winner disconnects. The facilitator can still reset the round.

The server expires abandoned rooms after a period of inactivity. A server restart ends all rooms. This keeps the MVP small enough to run as a single process without a database.

## Keeping future changes small

Keep the MVP concrete. Add a queue, database, or abstraction over either only when a feature needs it.

### Multiple instances

Keep the winner selection rule in the room logic. WebSocket handlers identify the sender and pass the buzz to the room. This gives us one place to change how buzzes are ranked.

If multiple instances later accept buzzes for the same room, each server could timestamp a buzz as soon as it receives it, before putting it on a queue. A single coordinator for the room would choose the earliest valid server receipt time, regardless of queue delivery order. Before adopting that design, decide how closely server clocks must agree, how long to wait for delayed messages, and how to break ties. The MVP needs no timestamps or waiting period for arbitration.

### Question banks and saved settings

Track eligibility without storing question content. A facilitator can reopen buzzing for the same question, and a future question bank could supply content without changing the buzzer protocol.

Keep participant IDs local to a room. If saved settings later require accounts, associate a participant with a user at join time. The room can use the relevant settings without looking up a user on each buzz. Defer database schemas, storage interfaces, and account models until needed.

## Open questions

- How long should an inactive room stay available?
- How should the facilitator recover control after refreshing or closing the tab?
- Where will the frontend and WebSocket server be hosted?
