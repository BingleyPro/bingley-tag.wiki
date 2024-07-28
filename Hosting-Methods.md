
There are multiple ways to handle join types in the game. This section describes the default join type and its settings.
>**Please note all these types may not be currently available, and are a work-in-progress.**

## Queue
This join type is the one selected by default. For a game for start, a certain number of players need to be in the queue. To **join the queue**, players need to drop the item in the middle of their hotbar.

### Settings
* **Mode**: Defines the mode used for queuing. The modes available are listed below:

| Mode Type                       | Definition                                                                                                                   |
|---------------------------------|------------------------------------------------------------------------------------------------------------------------------|
| Certain Percentage of Total     | The game will only start when a certain percentage of players have joined the queue. The following calculation is evaluated: $\frac{\text{Number of players queued}}{\text{Total number of players in the world}} \times 100$. If the result is equal to or greater than the percentage selected in **Percentage neeeded to start game**, then the game is cleared to start.             |                              |
| Certain Percentage of Non-spectators |    The game will only start when a certain percentage of players have joined the queue **(excluding spectators)**. The following calculation is evaluated: $\frac{\text{Number of players queued}}{\text{Total number of non-spectators in the world}} \times 100$. If the result is equal to or greater than the percentage selected in **Percentage neeeded to start game**, then the game is cleared to start.                                                                                                                       |
| Certain Number                  |    The game is will only start when a certain number of players are in the queue. The game is cleared to start when the number of players queued is equal to greater to the number selected in      **Players Needed to Start Game**.                                                                                                                     |
-   **Percentage Needed to Start Game**: The required percentage of queued players for the game to start. This field is used when the **Mode** is set to **Certain Percentage of Total** or **Certain Percentage of Non-spectators**. Can be set to any percentage between 1 - 100%
-   **Players Needed to Start Game**: The number of players required in the queue for the game to start. This field is used when the **Mode** is set to **Certain Number**. Can be set to any number that is 2 or greater.
> Note that a game will never start if there is only one non-spectator in the world, no matter what the settings are set to.

## Host's Choice
This join type allows the host to pick each game. For a game for start, the host or game host must drop the item in the middle of their hotbar. The game will then be cleared to start, and can only be cancelled if enough people leave or become spectators and the number of non-spectators becomes either 0 or 1, or if the host or game cancels the game.

### Settings
* **Game Host**: Defines who the game host actually is. Is set by default to the first player to join the world. Can always be changed by anyone with operator permissions. The game host is different to the actual host, as they cannot change any settings, only pick which game to play.

## Automatic
This join type automatically clears the game to start when there are enough players. It can be paused by the host.
