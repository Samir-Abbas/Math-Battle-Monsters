# Math Battle Monsters

A Pokémon-inspired educational maths game built with Java and JavaFX for QUT's CAB302 software development group project. The game combines arithmetic practice with turn-based monster battles for younger learners.

![Game artwork](src/main/resources/images/MMLogin.png)

## Features

- Turn-based monster battles with maths questions and scoring
- Monster team selection, switching and battle items
- Local accounts, player profiles and leaderboard
- JavaFX interfaces and FXML layouts
- SQLite persistence for accounts and monster data

## My contributions

- Authored user stories to define player requirements and core features.
- Developed the initial JavaFX/FXML main menu with Play, Leaderboard, Change Team and Logout actions, prior to the team's later UI overhaul.
- Participated in collaborative planning and design, including the transition from a Yu-Gi-Oh-inspired card concept to a simpler Pokémon-inspired battle format.
- Used GitHub for collaborative development, Confluence for planning documentation and Jira for task tracking.

## Technology

Java 21 · JavaFX 21 · FXML · CSS · SQLite · Maven · JUnit 5 · GitHub Actions

## Run locally

Install JDK 21 and open the repository root in IntelliJ IDEA as a Maven project. Set the project SDK and Maven runner JDK to 21. Run the Maven `javafx:run` goal, or use the included wrapper from the repository root:

```powershell
.\mvnw.cmd clean javafx:run
```

On macOS/Linux:

```bash
./mvnw clean javafx:run
```

Register a new account using fictional details and a unique throwaway password. The local `auth.db` is created at startup; the included `mathmonsters.db` contains the five monster records needed by the game. Run from the repository root so relative database paths resolve correctly.

To run the existing unit tests:

```bash
./mvnw test
```

On Windows use `.\mvnw.cmd test` instead.

### Optional password-reset email

Configure `POKEMATH_EMAIL` and `POKEMATH_APP_PASSWORD` as environment variables in the Maven run configuration if you want to enable SMTP password-reset emails. Do not commit credentials. Email is not required for ordinary local registration and login.

## Project status and limitations

This is a university group-project snapshot, not a production service. The portfolio copy removes existing account records, embedded archives and hardcoded SMTP credentials, restores account schema initialization, and simplifies CI. The original active authentication implementation stores passwords without secure hashing, and an older login controller does not fully validate credentials. Do not use real personal details or reused passwords, or deploy this as a public service. Build and gameplay verification of this cleaned snapshot is pending.

## Credits

Developed collaboratively by **The Rejects**, QUT CAB302. The final game and later interface redesign are team work, not solely my own. Original repository: [Jae-QUT/CAB-302-Group-Project](https://github.com/Jae-QUT/CAB-302-Group-Project/). Acknowledgement to the CAB302 teaching team.

No new license is asserted for this copy. Obtain team permission and confirm rights to bundled artwork and fonts before public redistribution.
