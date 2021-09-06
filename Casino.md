The current games on offer are 1v1 dice roll, blackjack, roulette, and a coin toss. With the help of SQLite, the bot is able to keep a database containing the current balance of each player and the win/lost record. Each match of every type is also recorded and stored in the casino database. This storage allows for the leaderboard command to display everyone in the server along with their balance and win/lost record.

### Blackjack Commands:
*   blackjack      Start a game of blackjack
*   doubleDown     Double wager and only get one hit. Can only be used once
*   hit            Draw another card
*   stand          Stay with current cards

### CoinFlip Commands:
*   heads          Coin flip choosing heads
*   tails          Coin flip choosing tails

### DiceRoll Commands:
*   acceptRoll     Accept roll 1v1 challenge. @host
*   declineRoll    Decline roll 1v1 challenge. @host
*   roll           Challenge another member to dice 1v1

### Roulette Commands:
*   rouletteBet    Place a bet on one color (green/red/black) per command. Can ...
*   rouletteOpen   Starts a roulette game
*   rouletteSpin   Triggers the roulette game to begin

### General Commands:
*   allowance      Gives daily allowance
*   balance        Gets current casino money balance
*   leaderboard    Brings up the casino leaderboard, sorted by money

