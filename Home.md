<h1>Welcome to the Walk wiki!<h1>
<p>This will hopefully become a location to find all Walk-related documentation.
I will be removing most of the explanatory comments from the code and documenting intent and processes here.<p>

<h3>Timeline of project</h3>
  <ul>
    <li>Initial structure - consisted of main.js, index.html, & messages.js. At this stage, game progressed only upon receiving input from user.</li>
    <ul>
      <li>main.js - contained original gameState variable with original switch construct layout for advance(). Small functions created to call draw() with the selected action string passed as a choice.</li>
      <li>index.html - initial index had button elements hard-coded into html</li>
      <li>messages.js - though some changes were made to the format and text was later edited, messages.js remained relatively the same throughout project</li>
    </ul>
    <li>Dual messaging was implemented</li>
    <ul>
      <li>Results of previous action were displayed on top, left-aligned.</li>
      <li>New scenario was displayed on bottom, right-aligned.</li>
    </ul>
    <li>GameState.advance was then designed and iterated on over several sessions.</li>
    <ul>
      <li>New properties for state tracking were added.</li>
      <li>Action results were scripted and appropriate messages passed back.</li>
      <li>Scenarios were then implemented as well as endgame conditions.</li>
    </ul>
    <li>As a result of extensive work on game scripting, other parts had to be refactored</li>
    <ul>
      <li>messages.js changed a few times as array vs string formats were examined.</li>
      <ul><li>Eventually a loader function was written to accept both.</li></ul>
      <li>A simple testing function was created to track state properties while playing.</li>
    </ul>
    <li>Style and falling snow added</li>
    <ul>
      <li>more...TBC</li>
    </ul>
  </ul>