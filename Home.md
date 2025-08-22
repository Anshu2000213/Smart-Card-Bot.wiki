# Diamond Card Game Wiki

## Game Overview
Diamond Card Game is a strategic card game played between human players and bots. The objective is to win diamond cards by playing higher-value cards from your hand. Points are awarded based on the value of the diamond card each round.

## Rules
1. *Decks and Suits*:
   - Each player (human or bot) is assigned a suit: Hearts (♥), Spades (♠), Clubs (♣), or Diamonds (♦).
   - Each suit contains cards numbered 1 to 13.
   - The diamond deck (♦1..♦13) is shuffled and used as the prize for each round.

2. *Gameplay*:
   - At the start, each player receives all 13 cards of their assigned suit.
   - Each round, a diamond card is drawn as the prize.
   - Players select a card from their hand to play for the round.
   - The player(s) with the highest card win the diamond card's points.
   - If there is a tie, points are split evenly (e.g., 13 points split between two winners gives 6.5 points each).

3. *Bots*:
   - Bots can play at different difficulty levels: easy, medium, expert.
   - Bot strategies are implemented in strategies.py.

4. *Scoring*:
   - Points are accumulated based on diamond card values won.
   - Tied winners receive fractional points if necessary.
   - Final scores determine the overall winner(s).



- *Tie Handling*:
  - When multiple players tie for a diamond card, the points are split using floating-point division, ensuring fair distribution (e.g., 13 points split between 2 winners = 6.5 points each).

## Customization
- You can adjust bot difficulty, number of players, and number of games in the CLI or Streamlit app.
- Modify strategies in strategies.py to create new bot behaviors.

## License
This project is open source and available for modification and distribution.