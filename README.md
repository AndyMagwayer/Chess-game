
# Chess-game
Here we have project screenshot :

![screenshot](https://github.com/AndyMagwayer/Chess-game/blob/main/4-9-23.png)

### Chess Game (VS Computer)

I am gonna showing to you how to code a chess game with javascript. in this javascript chess game you can play with computer, flip board and set position . in this code you will learn to use chessboardjs and chess.js library❗️

## Deploy:
https://chess-game-magamed.netlify.app/

# FEN Notation

![screenshot](https://github.com/AndyMagwayer/Chess-game/blob/main/Screenshot%202023-09-01%20200909.png)

FEN (Forsyth-Edwards Notation) is a standard notation used to represent a particular chessboard position. It provides a concise and human-readable way to describe the placement of chess pieces on the board, as well as other important information about the position. Here's how FEN notation works such as:

A FEN string consists of six fields separated by spaces:

1. **Piece Placement (8 ranks)**: This field represents the positions of the pieces on the board. Each rank is represented by a series of characters, where:
   - `K` represents a white king.
   - `Q` represents a white queen.
   - `R` represents a white rook.
   - `B` represents a white bishop.
   - `N` represents a white knight.
   - `P` represents a white pawn.
   - `k` represents a black king.
   - `q` represents a black queen.
   - `r` represents a black rook.
   - `b` represents a black bishop.
   - `n` represents a black knight.
   - `p` represents a black pawn.
   - Digits (1-8) represent empty squares, with the number indicating the count of consecutive empty squares.

   For example, `rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR` represents the starting position of a chess game.

2. **Active Color (1 character)**: This field indicates which player's turn it is to move. `w` represents White's turn, and `b` represents Black's turn.

3. **Castling Availability (1-4 characters)**: This field indicates whether castling is still available for each player. The characters used are:
   - `K` for White kingside castling.
   - `Q` for White queenside castling.
   - `k` for Black kingside castling.
   - `q` for Black queenside castling.
   - `-` if no castling is possible.

4. **En Passant Target Square (1-2 characters)**: If a pawn has just moved two squares forward from its starting position, this field represents the square where the opposing pawn can capture en passant. Otherwise, it is represented as `-`.

5. **Halfmove Clock (1-2 characters)**: This field represents the number of half-moves (ply) since the last pawn move or capture. It is used for the fifty-move rule.

6. **Fullmove Number (1-2 characters)**: This field represents the number of full moves (complete turns) in the game. It starts at 1 and is incremented after Black's move.

Here's an example FEN string:
```
rnbqkb1r/ppp1pppp/5n2/3p4/3P4/8/PPP2PPP/RNBQKBNR w KQkq - 0 4
```
This FEN represents a specific board position where it's White's turn to move, both sides have the potential to castle kingside and queenside, there's no en passant target square, the halfmove clock is 0, and the fullmove number is 4.

You can use FEN notation to record and share specific chess positions and use them for various purposes, including setting up custom positions for analysis or practice.

<br>
<br>
## Portfolio: https://portfolio-magamed.netlify.app/

![Image alt](https://github.com/AndyMagwayer/Portfolio-Website/blob/main/Screenshot%202023-09-17%20094045.png)



## Automated Maintenance Log

| Timestamp (UTC) | Workflow outcome | Details |
|---|---|---|
| 2026-10-10 23:52 UTC | success | Required files and JavaScript syntax checked |
| 2026-10-11 14:48 UTC | success | Required files and JavaScript syntax checked |
| 2026-10-12 17:36 UTC | success | Required files and JavaScript syntax checked |
| 2026-10-13 06:08 UTC | success | Required files and JavaScript syntax checked |
| 2026-10-13 15:45 UTC | success | Required files and JavaScript syntax checked |
| 2026-10-14 13:28 UTC | success | Required files and JavaScript syntax checked |
| 2026-10-15 13:12 UTC | success | Required files and JavaScript syntax checked |
| 2026-10-16 13:06 UTC | success | Required files and JavaScript syntax checked |
| 2026-10-17 12:03 UTC | success | Required files and JavaScript syntax checked |
| 2026-10-18 05:46 UTC | success | Required files and JavaScript syntax checked |
| 2026-10-18 12:31 UTC | success | Required files and JavaScript syntax checked |
| 2026-10-19 15:24 UTC | success | Required files and JavaScript syntax checked |
| 2026-10-20 13:26 UTC | success | Required files and JavaScript syntax checked |
| 2026-10-21 13:36 UTC | success | Required files and JavaScript syntax checked |
| 2026-10-22 13:38 UTC | success | Required files and JavaScript syntax checked |
| 2026-10-23 13:14 UTC | success | Required files and JavaScript syntax checked |
| 2026-10-24 12:31 UTC | success | Required files and JavaScript syntax checked |
| 2026-10-25 13:04 UTC | success | Required files and JavaScript syntax checked |
| 2026-10-26 15:00 UTC | success | Required files and JavaScript syntax checked |
| 2026-10-27 14:13 UTC | success | Required files and JavaScript syntax checked |
| 2026-10-28 14:58 UTC | success | Required files and JavaScript syntax checked |
| 2026-10-29 15:04 UTC | success | Required files and JavaScript syntax checked |
| 2026-10-30 14:56 UTC | success | Required files and JavaScript syntax checked |
| 2026-10-31 14:25 UTC | success | Required files and JavaScript syntax checked |
| 2026-11-01 14:52 UTC | success | Required files and JavaScript syntax checked |
| 2026-11-02 18:02 UTC | success | Required files and JavaScript syntax checked |
| 2026-11-03 16:00 UTC | success | Required files and JavaScript syntax checked |
| 2026-11-04 16:04 UTC | success | Required files and JavaScript syntax checked |
| 2026-11-05 16:18 UTC | success | Required files and JavaScript syntax checked |
| 2026-11-06 15:48 UTC | success | Required files and JavaScript syntax checked |
| 2026-11-07 14:47 UTC | success | Required files and JavaScript syntax checked |
| 2026-11-08 14:54 UTC | success | Required files and JavaScript syntax checked |
| 2026-11-09 18:34 UTC | success | Required files and JavaScript syntax checked |
| 2026-11-10 16:17 UTC | success | Required files and JavaScript syntax checked |
| 2026-11-11 15:58 UTC | success | Required files and JavaScript syntax checked |
| 2026-11-12 16:41 UTC | success | Required files and JavaScript syntax checked |
| 2026-11-13 16:00 UTC | success | Required files and JavaScript syntax checked |
| 2026-11-14 14:53 UTC | success | Required files and JavaScript syntax checked |
| 2026-11-15 15:29 UTC | success | Required files and JavaScript syntax checked |
| 2026-11-16 18:10 UTC | success | Required files and JavaScript syntax checked |
| 2026-11-17 17:29 UTC | success | Required files and JavaScript syntax checked |
| 2026-11-18 17:04 UTC | success | Required files and JavaScript syntax checked |
| 2026-11-19 17:12 UTC | success | Required files and JavaScript syntax checked |
| 2026-11-20 16:50 UTC | success | Required files and JavaScript syntax checked |
| 2026-11-21 15:59 UTC | success | Required files and JavaScript syntax checked |
| 2026-11-22 16:05 UTC | success | Required files and JavaScript syntax checked |
| 2026-11-23 19:58 UTC | success | Required files and JavaScript syntax checked |
| 2026-11-24 19:26 UTC | success | Required files and JavaScript syntax checked |
| 2026-11-25 18:32 UTC | success | Required files and JavaScript syntax checked |
| 2026-11-26 18:15 UTC | success | Required files and JavaScript syntax checked |
| 2026-11-27 17:58 UTC | success | Required files and JavaScript syntax checked |
| 2026-11-28 16:43 UTC | success | Required files and JavaScript syntax checked |
| 2026-11-29 16:50 UTC | success | Required files and JavaScript syntax checked |
| 2026-11-30 21:00 UTC | success | Required files and JavaScript syntax checked |
| 2026-12-02 05:34 UTC | success | Required files and JavaScript syntax checked |
| 2026-12-03 10:00 UTC | success | Required files and JavaScript syntax checked |
| 2026-12-04 16:44 UTC | success | Required files and JavaScript syntax checked |
| 2026-12-05 16:55 UTC | success | Required files and JavaScript syntax checked |
| 2026-12-06 16:54 UTC | success | Required files and JavaScript syntax checked |
| 2026-12-07 21:35 UTC | success | Required files and JavaScript syntax checked |
| 2026-12-08 20:08 UTC | success | Required files and JavaScript syntax checked |
| 2026-12-09 23:14 UTC | success | Required files and JavaScript syntax checked |
| 2026-12-11 01:19 UTC | success | Required files and JavaScript syntax checked |
| 2026-12-12 01:19 UTC | success | Required files and JavaScript syntax checked |
| 2026-12-12 23:52 UTC | success | Required files and JavaScript syntax checked |
| 2026-12-13 23:37 UTC | success | Required files and JavaScript syntax checked |
| 2026-12-15 04:45 UTC | success | Required files and JavaScript syntax checked |
| 2026-12-16 03:35 UTC | success | Required files and JavaScript syntax checked |
| 2026-12-16 18:45 UTC | success | Required files and JavaScript syntax checked |
| 2026-12-17 14:57 UTC | success | Required files and JavaScript syntax checked |
| 2026-12-18 14:48 UTC | success | Required files and JavaScript syntax checked |
| 2026-12-19 13:56 UTC | success | Required files and JavaScript syntax checked |
| 2026-12-20 14:11 UTC | success | Required files and JavaScript syntax checked |
| 2026-12-21 17:43 UTC | success | Required files and JavaScript syntax checked |
| 2026-12-22 15:40 UTC | success | Required files and JavaScript syntax checked |
| 2026-12-23 15:38 UTC | success | Required files and JavaScript syntax checked |
| 2026-12-24 15:32 UTC | success | Required files and JavaScript syntax checked |
| 2026-12-25 15:34 UTC | success | Required files and JavaScript syntax checked |
| 2026-12-26 14:47 UTC | success | Required files and JavaScript syntax checked |
| 2026-12-27 15:12 UTC | success | Required files and JavaScript syntax checked |
| 2026-12-28 18:47 UTC | success | Required files and JavaScript syntax checked |
| 2026-12-29 16:19 UTC | success | Required files and JavaScript syntax checked |
| 2026-12-30 15:54 UTC | success | Required files and JavaScript syntax checked |
| 2026-12-31 16:09 UTC | success | Required files and JavaScript syntax checked |
| 2027-01-01 16:29 UTC | success | Required files and JavaScript syntax checked |

## Check completion after the opponent's move

In [script.js](script.js), `makeRandomMove()` checks `game.game_over()` before applying a move, not afterward. If the random opponent makes a terminal move, `onDragStart()` rejects further drags, but the call that ended the game does not announce completion. A future result handler should evaluate the chess state after either side's accepted move and publish the result once. For a regression check, use a deterministic opponent move in a test fixture that ends a game; confirm that the board, move history, and completion message agree immediately afterwards. This is a source-level observation, not a tested playthrough.
