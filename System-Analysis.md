
![](https://github.com/Git-an-A/team-project/blob/main/docs/wiki-images/Git%20An%20A%20-%20Use%20Case%20Diagram.png)

| Use Cases: Banker |
|-------------------|
| * Start Game      |
| * Load Game       |
| * Exit Game       |


| Use Cases: Player                |
|----------------------------------|
| * Play tile to found corporation |
| * Merge Corporations             |
| * Draw tile                      |
| * Play unaccompanied tile        |
| * View non-purchased stocks      |
| * Buy Stocks                     |
| * Selling stocks                 |
| * Holding Stocks                 |
| * Trading Stocks                 |
| * Ending Game                    |


### Rules:
<ol>
<li>Player closest to 1A goes first</li>
<li>Tiles placed adjacent are merged</li>
<li>Starting money is $6000</li>
<li>Tiles must be played on their marked location</li>
<li>Players start with 6 tiles</li>
<li>Stocks can only be bought from active corporations</li>
<li>Founders bonus is given on corporation creation</li>
<li>Only 7 corporations can exist</li>
<li>During merge, merging tile does not add to the size of either corporation</li>
<li>If the corporations are the same size the merge maker decides the surviving corporation</li>
<li>In multiple merges the largest corporation survives and are dealt with from largest to smallest</li>
<li>A corporation that contains 11 or more tiles is considered safe</li>
<li>A tile that would merge two safe corporations can be discarded and replaced on that players turn</li>
<li>Majority stockholder has most stock of defunct company</li>
<li>Minority stockholder has most stock of defunct company</li>
<li>If only one player owns stock they get both bonuses</li>
<li>If there is a tie in stock, the pay is split evenly</li>
<li>To determine bonus amount find the name on information card and find the appropriate amount based on the number of tiles</li>
<li>Bonus money comes from the bank</li>
<li>Players can only buy up to three stocks per turn</li>
<li>Price per share is determined by the number of tiles</li>
<li>Bonuses are paid out at the end of the game</li>
<li>Player with most money wins</li>
</ol>


| Use Case 1:                                                    | Starting The Game                                                                                                           |
|----------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| Actions Performed by the banker                                | Response From the system                                                                                                    |
| 1. Banker clicks start game                                    |                                                                                                                             |
|                                                                | 2. System instantiates new game and all saved games are erased                                                              |
| 3. Banker enters whether players decided to keep assets hidden |                                                                                                                             |
|                                                                | 4. System Creates a GUI that reflects choice on how much money is shown. System gives money to players according to rule 3. |


| Use Case 2:                     | Loading a game                                                                                 |
|---------------------------------|------------------------------------------------------------------------------------------------|
| Actions Performed by the banker | Response From the system                                                                       |
| 1. Banker Clicks Load game      |                                                                                                |
|                                 | 2. System attempts to load the game. A failure to load displays warning, then original options |


| Use Case 3:                            | Exiting a Game                                                        |
|----------------------------------------|-----------------------------------------------------------------------|
| Actions Performed by the banker        | Response From the system                                              |
| 1. Banker clicks exit game             |                                                                       |
|                                        | 2. System prompts banker with a new window                            |
| 3. Banker chooses whether to save game |                                                                       |
|                                        | 4. Game save is handled based on choice. GUI and program safely close |


| Use Case 4:                                                                      | Playing tile to found a corporation                                                                                                                                                                                                                     |
|----------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Actions Performed by the banker                                                  | Response From the system                                                                                                                                                                                                                                |
| 1. Player places a tile next to an unincorporated tile already on a corporation  |                                                                                                                                                                                                                                                         |
|                                                                                  | 2. System generates a corporation on the board. System also saves the corporation to the player                                                                                                                                                         |
| 3. Player selects an available corporation building marker from the market tray. |                                                                                                                                                                                                                                                         |
| 4. Player places it on any one of that corporation's tiles.                      |                                                                                                                                                                                                                                                         |
|                                                                                  | 5. System notices change in the market tray and adjusts accordingly. It makes note of the played tile and labels the placement as occupied (with color). System then gives the player the free founder's bonus stock of that corporation from the tray. |


| Use Case 5:                                                                            | Player merges corporations                                                                                                                                                                                                                                                                                                                                                                                                                            |
|----------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Actions Performed by the player                                                        | Response From the system                                                                                                                                                                                                                                                                                                                                                                                                                              |
| 1. Player places a tile so that it connects two or more corporations                   |                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|                                                                                        | 2. System reads the tile placements and calculates how many corporations are nearby. Makes the larger corporation survive and the smaller one becomes defunct. If the corporations size are the same, system goes to step 3. If more than 2 corporations are merged by 1 tile then the system goes to step 5. Else, corporation building marker of the defunct company is removed from the gameboard and returned to the tray. System goes to step 7. |
| 3. Player decides which corporation survives.                                          |                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|                                                                                        | 4. System reads the input and makes the surviving corporation absorb the defunct one. Corporation building marker of the defunct company is removed from the gameboard and returned to the tray. System goes to step 7.                                                                                                                                                                                                                               |
| 5. Player breaks any ties to the amount of corporations the decided on.                |                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|                                                                                        | 6. System has the largest corporation survive, and the smaller ones become defunct. System deals with the smaller corporation one at a time from largest to smallest. Corporation building marker of the defunct company is removed from the gameboard and returned to the tray. System goes to step 7.                                                                                                                                               |
| 7. All players reveal the exact number of stocks in the defunct company that they own. |                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|                                                                                        | 8. System compares the differences between the players and determines bonus amount and which player will get it.                                                                                                                                                                                                                                                                                                                                      |


| Use Case 6:                                    | Player draws a tile                                                                                                                          |
|------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| Actions Performed by the player                | Response From the system                                                                                                                     |
| 1. Player draws a tile to declare end of turn. |                                                                                                                                              |
|                                                | 2. System adds a random tile to the players collection. System removes this tile from available tiles. System moves the turn to next player. |


| Use Case 7:                                        | Player plays an unaccompanied tile                                   |
|----------------------------------------------------|----------------------------------------------------------------------|
| Actions Performed by the player                    | Response From the system                                             |
| 1. Player places a tile not next to any other tile |                                                                      |
|                                                    | 2. System add a tile to board and removes it from player's inventory |


| Use Case 8:                                | Player views non-purchased stocks                                                                                                            |
|--------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| Actions Performed by the player            | Response From the system                                                                                                                     |
| 1. Player clicks view non purchased stocks |                                                                                                                                              |
|                                            | 2. System displays a new window with the number of remaining stocks in each corporation. System waits until the window is closed to continue |


| Use Case 9:                                               | Player buys stocks                                                                  |
|-----------------------------------------------------------|-------------------------------------------------------------------------------------|
| Actions Performed by the player                           | Response From the system                                                            |
| 1. Player buys up to 3 stocks from any active corporation |                                                                                     |
|                                                           | 2. System reads the purchase and charges the player.                                |
| 3. Player pays                                            |                                                                                     |
|                                                           | 4. System withdraws the player's money and returns that money to stock market tray. |


| Use Case 10:                                        | Player sells socks                                                                                                             |
|-----------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| Actions Performed by the player                     | Response From the system                                                                                                       |
| 1. Players decides to sell stock on defunct company |                                                                                                                                |
|                                                     | 2. System gives money to player according to the stock price which is determined by the number of tiles in the defunct company |


| Use Case 11:                    | Player holds stocks                     |
|---------------------------------|-----------------------------------------|
| Actions Performed by the player | Response From the system                |
| 1. Player decides to hold stock |                                         |
|                                 | 2. System does nothing and saves action |


| Use Case 12:                      | Player trades stocks                                                                                                                                             |
|-----------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Actions Performed by the player   | Response From the system                                                                                                                                         |
| 1. player decides to trade stocks |                                                                                                                                                                  |
|                                   | 2. System reads in how many even numbered stocks are being traded. For every two defunct stock cards, player is returned one stock in the surviving corporation. |


| Use Case 13:                                          | Player ends game                                                                                                                           |
|-------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|
| Actions Performed by the player                       | Response From the system                                                                                                                   |
| 1. Player decided to end game and finishes their turn |                                                                                                                                            |
|                                                       | 2. System pays out majority and minority shareholder bonuses. System tallies the final balance of each player. System displays the winner. |
| 3. Player clicks "ok"                                 |                                                                                                                                            |
|                                                       | 4. System safely closes the game and erases any save files.                                                                                |
