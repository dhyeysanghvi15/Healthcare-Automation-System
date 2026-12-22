# Pediatric office workflow application

A JavaFX desktop application for patient, nurse and physician workflows. The project separates the user interface, domain objects and database access so each role can work with the same local SQLite records.

## Explore the code

- [Application entry point](src/ui/main.java) starts the JavaFX interface.
- [Data access objects](src/dao/) handle database operations for visits, prescriptions and patient information.
- [Database connector](src/db/DatabaseConnector.java) opens `database/th43.db` relative to the working directory.

## Run locally

Use a disposable copy of the database and fictional data. This is a desktop prototype for demonstrating workflows.

```bash
git clone https://github.com/dhyeysanghvi15/Healthcare-Automation-System.git
cd Healthcare-Automation-System
```

1. Import the repository as an existing Eclipse project. Configure JDK 21 and JavaFX 21 to match [the Eclipse classpath](.classpath).
2. Resolve the JavaFX library on your machine and check that SQLite JDBC 3.45.2.0, SLF4J API 2.0.12 and SLF4J Simple 2.0.12 are on the build path.
3. Set the working directory to the project root. Confirm that `database/th43.db` exists before starting the app.
4. Launch `ui.main`. With a configured test account, verify that signing in opens the appropriate role dashboard. DB Browser for SQLite is optional for inspecting a local copy.

## Scope

SQLite keeps setup local. A deployment for real patient records would require a separate review of authentication, authorization, privacy and audit controls.

## Contributing

Feel free to contribute to the project by forking it and submitting pull requests. Bug reports, feature requests, and feedback are always appreciated.

## License

This project is private and all rights are reserved. No part of this project may be reproduced, distributed, or transmitted in any form or by any means, without the prior written permission of the owner.

## Contact

darshchaurasia@gmail.com


