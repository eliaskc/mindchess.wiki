## **Meeting Agenda**

**Group:** EAEE

**Date:** 13/10 - 2020

**Chair:** Erik Wessman

**Participants:** Arvid Holmqvist, Elias Carlson, Elias Hallberg and Erik Wessman.

**Objectives (5 min)**
- Discuss State pattern
- Discuss observer structure
- Discuss next features

**Reports (15 min) from previous meeting**

- Pawn promotion added
- Possibility to end game with draw, forfeit, king being taken or time running out
- State pattern refactoring of game (TBD)
- Added minecraft style and music
- Added tests for ending game & pawn promotion

**Discussion items (35 min)**

- State pattern
  - Gets rid of Game constantly checking on itself to see what should be done. For example checking if a piece is marked etc
  - Still issues:
    - Issues with switchPlayer (has to be public for State to work)
    - pawnPromotion more hardcoded with State than without
    - Dependency issues. For example Game has state instances and the states have instances of Game (IGameContext)

- Observer structure
  - Added extra observer for ChessFacade to observe when a game has ended
  - Discussed and everyone agreed with the change

- Next features/roadmap
  - Advanced Win Conditions
  - Implement AI (probably with external library)
  - Refactoring:
    - Look over dependencies (cascading especially)
      - Could use tools to check
    - Organize/rearrange code
    - Look over/add JavaDoc
    - Add Interfaces for (most) classes. Player, Ply, Game, Piece etc...
      - (also add factory)
    - Possibly decompose ChessController (& MenuController)
  - Update RAD, SDD & UML

**Outcomes and assignments (5 min)**

-  State pattern not yet decided fully but will probably use
-  The change made to Observer pattern will stay
-  Created roadmap for the last few weeks

Assignments:

-  EC, EW: Begin AI/more win conditions implementation
-  EH, AH: Begin refactoring

**Wrap up**

Next meeting: Friday 16/10 13.15