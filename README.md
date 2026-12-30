# buzzer.boo

A browser-based buzzer for informal quiz bowl games in classrooms and at social gatherings. Share a room link, let everyone buzz in from their own device, and see who gets to answer.

**Project status** — Planning the first release. This repository currently contains the requirements and proposed design. There’s no app to run yet.

## Why I’m building buzzer.boo

My wife is a nursing instructor. Her students love quiz games, but they don’t have a good way to buzz in when they know an answer. I want her to be able to share a link with the class and see who gets to answer without trying to spot whose hand went up first.

## How a game works

1. The facilitator creates a room and shares its link. Buzzers start closed.
2. Participants open the link and choose a display name. If it’s taken, they’re asked to choose another. No account or installation is required.
3. The facilitator reads a question aloud and opens buzzing when ready.
4. Participants tap **Buzz in**. The first valid buzz the server processes locks the buzzers and shows everyone who gets to answer.
5. After a wrong answer, the facilitator can **Reopen buzzing** for anyone who hasn’t answered this question yet.
6. **Next question** makes everyone eligible again. Buzzers stay closed until the facilitator opens them.

## How close calls are handled

Network delay can change the order in which the server processes buzzes. In a close call, someone who tapped a little later could still come through first. The app is intended for casual games where that margin of error is acceptable. For competitions that require precise timing, use a dedicated quiz bowl buzzer system.

## First release

The facilitator brings the questions, judges answers, and keeps score. Accounts, question banks, automatic scoring, and team management can wait until feedback from real games shows what would help.

## Technical overview

The planned React and TypeScript client will use WebSockets to send buzzes to a Rust server. The server will decide who gets to answer and share that result with everyone in the room. The first release will run on a single server instance and keep rooms in memory, so a restart will end active games.

- [MVP requirements](REQUIREMENTS.md) describe player and facilitator actions, acceptance criteria, and open questions.
- [Architecture](ARCHITECTURE.md) explains how the server will handle simultaneous buzzes, late messages, and reconnects.

## Author and license

Copyright © 2026 Tony Pernicano. All rights reserved.

Prospective employers and their hiring teams may review the source code and documentation to evaluate Tony Pernicano for employment. For other uses, see the [proprietary license](LICENSE) and [contact Tony](mailto:pernicat@gmail.com) to request a written agreement.
