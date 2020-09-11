## **Meeting Agenda**

**Group:** EAEE

**Date:** 11/09 - 2020

**Chair:** Erik Wessman

**Participants:** Arvid Holmqvist, Elias Carlson, Elias Hallberg and Erik Wessman.

**Objectives (5 min)**

- Start creating design model class diagram (UML)
- Break down User Stories into tasks and/or smaller stories
- Work on “Start Program” user story
- Discuss implementation for the movement of pieces




**Reports (15 min) from previous meeting**

- N/A


**Discussion items (35 min)**

* Regarding design model:
     * Discussed whether Piece should be an interface or an abstract class
     * Decided MVC-design
       * 2 views, and 2 controllers
       * Observer pattern
     * Decided to use a Factory class for the creation of the unique pieces to avoid dependency from model -> unique pieces
* User Stories:
     * Decided what User Stories we wanted to get done for the first runnable version
     * Broke down “Move Chess Pieces” into “Move Chess Pieces” and “Apply Basic Rules”
* Implementation of movement according to rules:
     * Each piece checks legal moves
     * The Board checks legal moves
       * By one method per piece that checks legal moves in each direction and returns possible squares
       * By one method per direction and max length, called by methods per piece




**Outcomes and assignments (5 min)**

* User Stories:
     * Decided what User Stories we wanted to get done for the first runnable version
     * Broke down “Move Chess Pieces” into “Move Chess Pieces” and “Apply Basic Rules”
* Implementation of movement according to rules:
     * The Board checks legal moves
       * By one method per direction and max length, called by methods per piece




![UML](https://i.imgur.com/8PY1zOT.png)


**Wrap up**

Next meeting: Monday 14/9 10.00
Assignments:

* Elias H & Arvid:
  * See/use Menu & See Board
* Elias C & Erik:
  * Create & Draw Piece



