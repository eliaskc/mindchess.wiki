## **Meeting Agenda**

**Group:** EAEE

**Date:** 14/09 - 2020

**Chair:** Arvid Holmqvist

**Participants:** Arvid Holmqvist, Elias Carlson, Elias Hallberg and Erik Wessman.

**Objectives (5 min)**

- Define each square as an area on the board, and find clicks that way instead?
- Move, finding click etc should be in board?
- Images should belong to view and not model?
- Decide stories for next sprint

**Reports (15 min) from previous meeting**

- Finished User Stories "Start program", "See/use Menu", "See board" and "Move pieces"
- Runnable version done
- Have not yet created any tests


**Discussion items (35 min)**

- Finding clicks should find what square is being pressed instead of just fetching the coordinates and checking every time
- Movement etc should be handled by Board to avoid Chess being dependent on Piece & Square
- Image locations need to be reworked so that they are not handled by the model. Rework MVC
  - Model should be able to be run without the images. The images are application specific and should therefore be handled my V, C & A
- User Stories for next sprint (1 week):
  - Start Game
  - Apply Basic Rules
  - See Timer (if there is time)

**Outcomes and assignments (5 min)**

- Discussed the design of the application
- Decided new User Stories

Assignments:

- Create tests for current progress
- Create tasks for next sprint's User Stories

- Refactor movement and input-checking methods
- Rework drawing and location of images so that they are not in the model
- Work on User Stories


**Wrap up**

Next meeting: Friday 18/9 13.15



