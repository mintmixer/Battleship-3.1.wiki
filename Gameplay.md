# Abstract
Battleship is an software implantation of a traditional strategy board game which involves two players. The game is played on grids: 2 ocean grids, where the players deploy their ship, and 2 targeting grids, where the players place their attacks. With each player's ships being deployed, the player can "call out", so to speak, a position on the targeting grid on alternate turns. The Object of this game is to have the player to be the first to sink all their opponents' ship.
# Layouts and Components
This Game requires two boards (or, interfaces in terms of it being played electronically), one for each player; four 10 * 10 grids to each board, and five battleships of different sizes to each player (10 in total).
Each board has two grids: an ocean grid and a targeting grid. The rows of each grid are identified with numbers and the columns of each grid are identified by letters, so that each individual square can be identified by matching a row and column (e.g. 5D). Neither player can see/access other player's ocean grid. In addition, the game has 5 classes of battleships that can occupy different numbers of grids

1. Carrier ( size 5)
2. Battleship (size 4)
3. Cruiser (size 3)
4. Submarine (size 3)
5. Destroyer (size 2)

# Game rules
## Ship deployment
The game starts by having each of the player deploys their ships by placing their ships anywhere on their ocean grids. The ships can only be placed horizontally or vertically, and strictly within the confinement of the grid; they are neither allowed to be placed diagonally nor are they allowed to have any parts them overlap with letters, numbers, or another ship(s). After the deployment of ships on the ocean grids, the ocean grids are then fixed, and the targeting grids exists as a reference to the opponent's ocean grid, ships cannot be moved after the deployment is settled.
## Initiating attack
Two players will decide which one of them will initiate their shots and alternate turns one of the time. Each player attacks by clicking any one of the squares on the targeting grid. After the attack, there can be either one of the two results:
1. The attacker's shot is on an empty square of the defender's corresponding ocean grid, it is then a miss; the square on the defender's ocean grid will turn blue, indicating it's a miss, and the square on the attacker's targeting grid will also turn blue, indicating that the attacker has attacked on that square and it's a miss;
2. The attacker's shot is on the square where it has a part of a ship, the defender will reply with a hit, and the attacker will be notified of which ship has he attacked; the square which has a ship part on the defender's ocean grid will turn red, and the square on the attacker's targeting grid will also turn red, indicating that the attacker has attacked on that square that has a ship.
Once all the squares occupied by a ship are filled, it has been sank.
## Winning a game
Once all the opponent's ships have been sunk, then the player win the game.

# References
Battleship Rules. (1990). https://www.hasbro.com/common/instruct/battleship.pdf