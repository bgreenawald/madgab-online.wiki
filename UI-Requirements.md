The UI for the application is similar to that of [codenames online](https://www.horsepaste.com/).

The application should be usable on screens as big as TVs and as small as mobile devices.

## Home page:
* Should include the name of the game "MadGab"
* Should include a collapsable description of the game and it's rules
* Should contain an input box where users can input the name of their game

## Game page:

The lifecycle for a turn is as follows:
1. Idle. Either the game is just booting up or the last teams turn just ended.
2. Active. A turn is currently active (the duration of a turn is monitored on the backend. Unfortunately, it will probably be too hard an accurate indicator of this on the front end, so when a turn is over, it will automatically switch back to the idle view for the next teams turn.)
3. Game over. When the game finish criteria has been reached, information on the final score and who won.

All of the following views should contain the following options
1. Option to switch between the guesser and checker views
2. Option to toggle difficult of the game

### Idle View
Should contain the score, whose turn is coming up, and an option to switch guesser and checker views (described below). If the current person is on the guesser view, there should be a button to start the turn.

### Active view
Like codenames, this page will contain two different views, guesser and checker.
Both views should have:
* What team's turn it is
* The score
* A button to end the turn early

#### Guesser view
* The current "MadGabbed" word
* A button to pass on the current word. Will call the backend to generate a new word
* A timer counting down to the end of the turn. This will only appear on the person who hit the start turn button.

#### Checker view
* The original word
* A button to press if the guesser gets the answer right. Will call the backend to generate a new word and increment the current team's score

