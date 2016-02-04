For a while I've been aware that having my gameState var as a global object is less than ideal. As the project's scope was (and still remains) small I wasn't too concerned with finding a better solution. Now that I'm looking at ways to implement a "Reset" button, one of my potential implementations has created a domino effect and caused me to re-evaluate my design.

### Initial thoughts
To reset the game I can just display a button that calls for a refresh.