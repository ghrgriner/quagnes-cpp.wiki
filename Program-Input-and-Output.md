# Program Input
## Decks
Decks must be created before running the program and be stored in files in a
directory structure named `decks/oM/deckN.txt`, etc..., where N is a number
starting at 1 and `M = floor(N/1000)`. The deck file should contain 52 lines,
where each line is a string `(rank, suit)` representing a card, where rank is
in {0, 1, ..., 12}, suit is in {0, 1, 2, 3}, and two suits are considered to be
the same color if the numbers are equal modulus 2. Decks can be created using
the `export_deck` function of the `Agnes` object in the
[quagnes](https://pypi.org/project/quagnes/) Python package written by the
author of this repository. The first card in the deck is used as the base card.

## Input Parameters
The project files should be compiled to make the `quagnes` executable. This
executable takes the parameters listed in the table below, with `-n reps`
as the only required parameter.

|Parameter | Description |
|:-------- | :---------  |
|`-n reps` | Execute the first `reps` simulations (but exclude the first `n_to_skip` specified by the `-k` parameter). |
|`-k n_to_skip` | Skip the first `n_to_skip` simulations. For example, if `-n 5 -k 3` is specified, simulations are done for decks 4 and 5 only.|
|`-e empty`| Rule for what can be moved to empty tableau piles. See following table for valid values.|
|`-u` | Runs are moved by suit (default is by color). |
|`-s` | Movable runs must be moved in their entirety (default is a movable run can be split for a move).|
|`-t threshold` | Use the set to track losing states until the number of cards left in the stock is less than `threshold` (default is 0). |
| `-p` | Print detailed information about each state as moves are performed and undone. |
| `-f` | Deal all cards face-up in the tableau instead of only the last card in each column. |
| `-z` | Maximize score. Disable optimization that inspects the layout of highest-ranked cards in the tableau to determine if game is unwinnable. |
| `-y` | Print counts useful for memory benchmarking and Huffman compression. See [Summary Output](#summary-output) below. |
| `-m n_states` | Stop processing game after `n_states` states, where 0 (default) indicates do not stop until the game is solved. |

### Rule for Moving to Empty Piles
|Parameter | Description |
|:-------- | :---------  |
|`-e none` | Empty piles can only be filled when dealing from stock (default). |
|`-e "any run"` | Empty piles can be filled by any movable card or movable run. |
|`-e "high run"` | Empty piles can be filled by any movable highest-rank card or movable run starting with a highest-rank card. |
|`-e "any 1"` | Empty piles can be filled by any movable single card, but not by a movable run of more than one card. |
|`-e "high 1"` | Empty piles can be filled by a single movable highest-rank card, but not by a movable run of more than one card. |

# Program Output
## Summary Output
If the `-p` argument is not specified, results are printed to standard output,
one line per simulation. The table below gives the output variables and
descriptions.

| Output Variable | Description |
| :------------   | :---------  |
| `rep_id`        | `N` from the input deck filename `deckN.txt`. |
| `rc`        | Return code from `Agnes.play()` which indicates whether a game is winnable (`rc=1`), not winnable (`rc=2`), or terminated without a result after exceeding the number of game states specified by the `-m` parameter (`rc=3`). |
| `n_states_checked` | Count number of states checked (including repeats). |
| `n_deal` | Count number of deals performed (including those undone). |
| `n_foundation` | Count number of moves to foundation performed (including those undone). |
| `n_move_card_in_tableau` | Count number of moves in tableau performed (including those undone). |
| `max_score` | Maximum score found during play. (If moving to empty piles is not allowed, this will not be the true maximum, unless `-z` was specified to disable the optimization that tries to detect unwinnable games from the location of the highest-rank cards in the tableau.) |
| `max_depth` | Maximum depth of the search tree of moves. |
| `current_depth` | Depth of the search tree when the game was terminated. This value is always 0 for losing games. |

If the `-y` argument is specified, the following additional variables are printed.

| Output Variable | Description |
| :------------   | :---------  |
| `cum_length`    | Cumulative sum of all strings stored in the losing-states set. |
| `csc0_0` - `csc0_63` | Present counts for the number of time a card or end-of-pile marker would be needed in the string for the losing-states set if Huffman compression were used [a]. Suffixes 0-12, 16-28, 32-44, and 48-60 represent cards ranked 0-12 in suits 0-3, respectively. Suffixes 13 and 14 represent end-of-pile markers for exposed and face-down piles in each tableau column. Other variables are currently 0 and reserved for future use. These counts are generated for benchmarking and testing but are expected to lead to less compression than the counts in the `csc1_` variables. |
| `csc1_0` - `csc1_63` | Like `csc0_n` variables, except if a card is in-sequence under the same suit, `csc_29` is incremented, instead of the counter for the card's value, and if a card is in-sequence under the same color (but not suit), `csc_30` is incremented instead of the counter for the card's value. This is the primary compression scheme of interest. |

[a] Cards are each stored as one byte in the losing-states set and will generate one symbol for the Huffman coding. However, pile markers need to be handled differently in the current implementation of the losing-states set and Huffman coding. Currently, in the losing-states set we have two unused bits after storing the card value, so these are used to mark the first card in a pile. It is only when a pile is empty and could be followed by other non-empty piles that an additional symbol is written. For Huffman coding, we have no unused bits and so always write an end-of-pile marker unless the pile is empty and cannot be followed by other non-empty piles. Note that although we argue [elsewhere](Memory-Utilization#discussion) that we need not write the end-of-pile marker for the face-down cards in the first tableau column (since they never exist) nor the last end-of-pile marker when all cards and other pile markers are in the tableau, we do count these pile markers in `csc_14` here. Likewise, we note [elsewhere](Memory-Utilization#discussion) that depending on the data structure used, it may be necessary to write a final end-of-tableau marker in some circumstances, but we do not count such markers here.

## Detailed Output
If the `-p` argument is specified, each state is printed as moves are performed
or undone before the line with summary output is printed.

### Example Detailed Output
```
Move: Move 2 card(s) from pile 1 to pile 3

piles:16#9-8-7##49-19-44##28-51-15-31##3-33-14-5-30-29##45-23-35##43-34-42-0-13-48-47-50##20-21-41-2-37#
depth:11, n_stock_left:16, valid_moves:[DealMove(), TablMove(from_=3, n_cards=2, to_=2, expose=False, tabltype=2)]
Foundations:[-1, -1, 1, 1]
T0:[] | [(9, 0), (8, 0), (7, 0)]
T1:[] | [(10, 3), (6, 1), (5, 3)]
T2:[] | [(2, 2), (12, 3), (2, 1), (5, 2)]
T3:[] | [(3, 0), (7, 2), (1, 1), (5, 0), (4, 2), (3, 2)]
T4:[] | [(6, 3), (10, 1), (9, 2)]
T5:[] | [(4, 3), (8, 2), (3, 3), (0, 0), (0, 1), (9, 3), (8, 3), (11, 3)]
T6:[] | [(7, 1), (8, 1), (2, 3), (2, 0), (11, 2)]
in_suit_seq:0011 0011 0000 0010 0010 0000 0000 1000 1001 0000 0000 0000 0000
last_in_pile:0011 0011 0000 0010 0000 0011 0000 1000 0000 0010 0000 0011 0000

Last move info:[10-2-T-T, 11-2-F-T, 0-0-F-T, 11-2-T-T, 10-2-F-T, 0-0-F-T, 9-1-F-T]
```
### Explanation of Detailed Output
Below is the example detailed output, followed by explanatory comments for
each line.

`Move: Move 2 card(s) from pile 1 to pile 3`

A description of the move. If this state is reached by undoing a move, this is
the move that was originally performed to reach the state (and a line stating
`Undo move` will precede it in the output).

`piles:16#9-8-7##49-19-44##28-51-15-31##3-33-14-5-30-29##45-23-35##43-34-42-0-13-48-47-50##20-21-41-2-37#`

A regex-friendly string representation of the current state with the
information saved in the set that tracks losing states (so that if a user wants
to find when the state was previously reached in the game history, they can
search for the string). The first number is the number of stock remaining, and
then the cards in the tableau for each pair of exposed and hidden piles of
cards, where `#` separates piles, `-` separates cards, and the number is the
card value calculated as `rank + suit*13`.

`depth:11, n_stock_left:16, valid_moves:[DealMove(), TablMove(from_=3, n_cards=2, to_=2, expose=False, tabltype=2)]`

The depth in the search tree, number of cards left in the stock, and a list of the valid moves that have not
yet been played at the state. The `tabltype` parameter to `TablMove` indicates whether the tableau move
placed a card in sequence under a card of the same suit (`tabltype=2`), moved a card from in sequence under
a card of the same suit (`tabltype=1`), or neither (`tabltype=0`). The parameter is also used for moves
to foundation (which are printed as `MoveToFound(from_=, suit=, expose=, tabltype=)`, although `tabltype=2` is
not applicable for foundation moves.

`Foundations:[-1, -1, 1, 1]`

The highest-rank cards in each foundation, indexed by suit. The lowest-rank card has rank=0,
so -1 indicates the foundation is empty for a suit.

```
T0:[] | [(9, 0), (8, 0), (7, 0)]
T1:[] | [(10, 3), (6, 1), (5, 3)]
T2:[] | [(2, 2), (12, 3), (2, 1), (5, 2)]
T3:[] | [(3, 0), (7, 2), (1, 1), (5, 0), (4, 2), (3, 2)]
T4:[] | [(6, 3), (10, 1), (9, 2)]
T5:[] | [(4, 3), (8, 2), (3, 3), (0, 0), (0, 1), (9, 3), (8, 3), (11, 3)]
T6:[] | [(7, 1), (8, 1), (2, 3), (2, 0), (11, 2)]
```

A list of hidden (face-down) and exposed (face-up) cards in each tableau pile.
Cards are represented as `(rank, suit)` and `|` separates the hidden and then
exposed piles. In this example, all cards were dealt face-up and the hidden
piles are empty.

`in_suit_seq:0011 0011 0000 0010 0010 0000 0000 1000 1001 0000 0000 0000 0000`

Indicates whether a given card is in the foundation or in sequence in an
exposed pile under a card of the same suit (value = 1) or not (value = 0).
Position in the list is indexed using the card value of `rank + suit*13`.

`last_in_pile:0011 0011 0000 0010 0000 0011 0000 1000 0000 0010 0000 0011 0000`

Indicates whether a given card is in the foundation or is the last in an
exposed pile (value = 1) or not (value = 0).

`Last move info:[10-2-T-T, 11-2-F-T, 0-0-F-T, 11-2-T-T, 10-2-F-T, 0-0-F-T, 9-1-F-T]`

For each of the seven tableau piles, gives:

1. the depth of the search when the last tableau move was performed (set to 0
if the pile was dealt to or had a card moved to the foundation after the
tableau move)

2. the number of cards moved in the last tableau move (set to 0 if depth=0)

3. an indicator whether the pile was the pile moved to in the last tableau move
('F' if depth=0)

4. 'F' if depth is not 0 and the bottom card in the card or run being moved could have
been put into the foundation before the move. This is set on the pile that was
moved to. Otherwise, 'T'.

Lastly, the following messages are printed to the output as appropriate before
each state. (Here a 'block' means that inspection of the highest-rank card(s)
in the tableau indicate the game is unwinnable.)
- `New state is a block, so setting valid_moves to empty`
- `New state is a loop, so setting valid_moves to empty`
- `Already checked the new state, so setting valid_moves to empty`

## Standard Error
Every 5 million states, a line is printed to standard error with the number
of states examined, the depth of the search tree, and the number of moves
remaining after each of the first 100 moves of the game. If the `-z` parameter
was specified to maximize the score, the calculated maximum possible score
(i.e., the theoretical maximum possible score described for
[Optimization (1b)](Rules,-Methodology,-and-Analysis-of-Win-Rates#methodology))
is also printed after the number of states examined.

