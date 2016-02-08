For a while I've been aware that having my gameState var as a global object is less than ideal. As the project's scope was (and still remains) small I wasn't too concerned with finding a better solution. Now that I'm looking at ways to implement a "Reset" button, one of my potential implementations has created a domino effect and caused me to re-evaluate my design.

### Initial thoughts
To reset the game I can just display a button that calls for a refresh. I would prefer to have a more hands-on method of resetting the gameState however its nice to know I have ```window.location.reload()``` as a fallback.

### Option 1: createButton()
One of the main goals of this project was to acquaint myself with the ways in which JavaScript can access the DOM and manipulate it. The way that the Canvas tutorial built up integration was to have some js built into the index.html file for triggering the main loop and a few other functions.<br>

The challenge then became: could I remove all js from my DOM and instead populate the page with elements created in the code.<br>