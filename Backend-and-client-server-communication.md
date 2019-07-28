## Architecture:

The general architecture of the application is a mixture of event-driven programming with REST concepts. Essentially, each game is managed by a single object on the backend, one object per game. The front end can trigger a number of different events which are communicated to the backend of socket IO. The data passed through those events determine how the backend updates the state of the game. The entire state of the game is then passed back to the front end (through socket IO), which decides how to render the new state of the game. In this way, the front and back ends are compartmentalized.

## Client events:

The client can trigger a number of named events, described below. NO MATTER WHAT EVENT IS CALLED, EACH EVENT SHOULD PASS THE NAME OF THE GAME NO MATTER WHAT. If this variable is not provided, a message will be printed on the server and nothing else will happen. The client will receive no response, not even an error. The name of the game is the last section of the URL. This should just be a parameter called 'name'. Without this information, the back end cannot return the correct game. Each event also excepts some data about what action just occurred. The client events are detailed below:

* 'join': Should be called when the user first connects. Puts the user in the appropriate room for the game.

* 'load_board': This event is called when a user first connects to the page. It is a generic function which simply causes the server to load the current state of the board. Will return a new game if none yet exist.

* 'start_turn': Notifies the server to start the given turn. Requires no data outside of the game name.

* 'new_word': Tells the server to generate a new word. Requires a boolean parameter called ‘correct’ indicating whether the user passed on the word, or guessed correctly. Should not be called if the if the user is at max word capacity for the round, doing so will raise an error.

* 'end_turn': Call when a given turn is over. Is triggered by either the timer running out, the user manually ending the turn, or the user providing feedback on the last word of the turn. Requires a parameter called 'correct' indicating whether they got the current word correct. Should also contain a variable called ‘time_left’ indicating the number of seconds left in the turn.

* 'steal': Called when the other team successfully steals points. Requires a parameter called ‘points’ which is added to the non-active team’s score.

* 'new_game': Starts a new game.

* 'toggle_difficulty': Toggles the difficulty of the game. Does not cause the board to re-render.

## Server events:

The server maintains the complete state of each game. The fields for a given game are listed below:

* id (str): Id of a game.
* win_threshold (int): Minimum score needed to win a game. Defaults 30.
* words_per_turn (int): Number of words per turn. Defaults 3.
* seconds_per_turn (int): Number of seconds in a turn. Defaults 60.
* date_created (datetime): When the game was first created.
* team_1_score (int): Team 1's score.
* team_2_score (int): Team 2's score.
* state (State): The current state of the game. Can be "IDLE", "ACTIVE", "STEALING", "OVER"
* clues (list): All of the clues for a given game.
* team_1_turn (bool): Whether it is team 1's turn.
* winning_team (str): The winning team. Can be None, 'Team 1', or 'Team 2'
* current_phrase (str): The current phrase (plain)
* current_madgab (str): The madgabed version of the current phrase
* current_turn_clues (list of tuples): The clues for the current turn. Each list element is a tuple of length 3 * with the original phrase, the madgabed phrase, and a boolean for whether the team got the phrase correctly.
* current_turn_counter (int): The number of words guessed so far this turn.
* current_turn_correct (int): The number of words guessed correctly so far this turn.

The server only triggers a single event called ‘render_board’ This method is called in response to any action from the client and returns a JSON representation of the current state of the game, which the client needs to render. It also contains a status code and message from the server in case things go wrong. The response object is as follows:

```python
{
    “status_code”: 200,
    "message": "message from server",
    “payload”: {
        "id": self.id,

        # General game configuration
        "win_threshold": self.win_threshold,
        "words_per_turn": self.words_per_turn,
        "seconds_per_turn": self.seconds_per_turn,
        "difficulty": self.difficulty,


        # Game state
        "team_1_score": self.team_1_score,
        "team_2_score": self.team_2_score,
        "state": self.state,
        "winning_team": self.winning_team,

        # Turn state
        "team_1_turn": self.team_1_turn,
        “current_phrase”: self.current_phrase,
        “current_madgab”: self.current_madgab,
        "current_turn_clues": self.current_turn_clues,
        "current_turn_counter": self.current_turn_counter,
        "current_turn_correct": self.current_turn_correct,
    }
}
```
