# tapis

**Board games where your phone is your hand and a tablet is the table.** One computer in the room runs the game, and everybody joins from the browser on their phone, on the same network. No accounts. The tablet or TV is optional.

A *tapis vert* is the green cloth of a card table.

## The games

### [Lamplight](https://github.com/tapisvert/lamplight)

A card game for one to five people who win or lose together against what walks out of the woods.

<a href="https://github.com/tapisvert/lamplight"><img src="https://raw.githubusercontent.com/tapisvert/lamplight/main/docs/screenshot.png" alt="Lamplight: the lane on a tablet, between two phones with their hands"></a>

### [Texas hold'em](https://github.com/tapisvert/holdem)

Two to eight players, each with a private hand on their own phone.

<a href="https://github.com/tapisvert/holdem"><img src="https://raw.githubusercontent.com/tapisvert/holdem/main/docs/screenshot.png" alt="Texas hold'em: the board on a tablet, between two phones with their hands"></a>

### [Dots and boxes](https://github.com/tapisvert/dots-and-boxes)

Two to four players. Close a box and you draw again.

<a href="https://github.com/tapisvert/dots-and-boxes"><img src="https://raw.githubusercontent.com/tapisvert/dots-and-boxes/main/docs/screenshot.png" alt="Dots and boxes: two phones and a tablet in the middle of a game"></a>

### [Connect 4](https://github.com/tapisvert/connect4)

Two players.

<a href="https://github.com/tapisvert/connect4"><img src="https://raw.githubusercontent.com/tapisvert/connect4/main/docs/screenshot.png" alt="Connect 4: two phones and a tablet in the middle of a game"></a>

## Start one

The computer needs [Node.js](https://nodejs.org) 22.18 or later and [git](https://git-scm.com). For Connect 4:

```
git clone https://github.com/tapisvert/connect4.git
cd connect4
npm install
npm start
```

It prints a QR code and an address. Each player scans the code with a phone, or types the address into its browser. The other games start the same way; change the name in the first two lines.

## Writing a game

[tapis](https://github.com/tapisvert/tapis) is the engine under all of them. The computer running it keeps the whole game, and a game is a handful of functions: the engine brings joining, seats, reconnecting, hidden cards, turn deadlines, saving and resuming. Pages talk to it over a websocket; apps and scripts can use gRPC. [Connect 4](https://github.com/tapisvert/connect4) is a small complete example to read.

Everything here is MIT licensed.
