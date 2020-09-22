## **Meeting Agenda**

**Group:** EAEE

**Date:** 22/09 - 2020

**Chair:** Elias Hallberg

**Participants:** Arvid Holmqvist, Elias Carlson, Elias Hallberg and Erik Wessman.

**Objectives (5 min)**

- Discuss pull requests and branches
- Begin planning work on SDD
- Discuss how to refactor code
- Discuss controller problems and square-piece relationship

**Reports (15 min) from previous meeting**

- Singleton chess, will continue to use singleton pattern
- Refactored code, added JavaDoc to some methods
- Implemented tests and Travis CI

**Discussion items (35 min)**

- Pull requests and branches
  - Decided that we will use pull requests in the future and use unique branches for features
- Controllers
  - Can controllers be dependent on one another (chessController dependent on menuController?)
  - Should menuController and chessController have mutual dependencies?
- Refactoring
  - Should chessController start a new game of chess when it is initiated or reset current instance?
  - ChessFacade to interface, add "Game" class
  - Board class is too big
- Square-Piece relationship
  - Should Piece have a Square or vice versa?
  - Should Square have "occupied variable"?
- Begin work on SDD next week

**Outcomes and assignments (5 min)**



Assignments:

- Continue working on user stories
  - Break down into smaller tasks

**Wrap up**

Next meeting: Friday 25/9 13.15



