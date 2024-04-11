# Summary
This package solves Agnes (Agnes Sorel) solitaire card games. It can
be used to solve games having the rules implemented in the GNOME AisleRiot
package and the rules attributed to Dalton in 1909 (with a minor variant
in the table layout) and Parlett in 1979 among others [1–3] and to
calculate win rates.

# Background
Agnes is a difficult solitaire card game under some rule variants. This
package solves the game automatically.

Users can simulate random games and calculate win rates under various
permutations of rules, including moving sequences (runs) by same-suit or
same-color, allowing or not allowing same-suit runs to be split in the middle of the
run for a move, dealing all tableau cards face-up at the start or
dealing only the final tableau card face-up, and whether and how empty
columns can be filled in between deals (never, a single card of any rank, a
single card of the highest rank, a run starting with a single card of any
rank, or a run starting with a card of the highest rank). The package
provides additional options for debugging and tuning of the search algorithm
to be more memory-efficient at the expense of speed.

In 1979 Parlett named the two main variants of Agnes as Agnes Sorel (the
variant / set of variants described here) and Agnes Bernauer (a variant/set
of variants that uses a reserve) [3]. This package only considers Agnes
Sorel.

Some analyses of win rates for Agnes Sorel has previously been conducted.
Wolter published an experimental analysis of the win rates of this and
other solitaires, reporting 45 winnable games in a million deals under
presumably the *Up-Suit-None* rules (defined below) [4]. Masten modified
Wolter's solver and reported 900/100,000 (0.9%) games were winnable when
empty columns could not be filled by any card, although it is unclear
whether same-suit runs could be split during a move [5]. In this
analysis, we conduct our own simulations to estimate win rates, assess
agreement with Wolter and Masten and add win rates for other
rule variants. As in the prior analyses, the win rates calculated here are
under perfect play (i.e., the solver is allowed to undo losing moves).

# Rules
There is considerable heterogeneity in the rules that have been proposed
for Agnes (see Wikipedia [1] and Keller [6] for some discussion of the
history). We describe first the rules according to Dalton [1-2] and
variations that change only the handling of play on empty piles. The other
main set of variants allow moving of same-color runs instead of
same-suit runs. The parameter settings used for the different rule variants
can be found in [Program Input and Output](Program-Input-and-Output#input-parameters).

Because our interest in the problem arose from playing the game in the GNOME
AisleRiot package, the default parameters correspond to this variant.

## Dalton (1909)
The first description is of the game is attributed to Dalton in 1909 [1-2].
We implement his rules, except most software we have seen have the tableau
piles ascending in length from left to right, so we follow that convention,
rather than the right to left described by Dalton. (It should be noted that
symmetry cannot be used to claim the win rates are identical under this
variation because only the first two piles are dealt to in the final deal.)
The rules are the following:

Deal seven piles as columns face-up in the tableau such that the first pile
has one card and the last column has seven. Then, deal a single card and
place it above the tableau in the foundation (base card). Foundations are
built up by suit and the tableau is built down by color. Wrap from king to
ace when necessary. Piles of cards in sequence in the same suit can be
moved in the tableau. The top card in each tableau pile is exposed and can
be moved to a different pile (if it has the appropriate color and rank) or
to the foundation. If a movable run occurs by chance at the start of
the game or after a deal, the run can also be moved. When a card or
pile is moved, the card in the column above it becomes exposed and
available for play. Empty tableau piles can be filled by any card or
movable run, or they can be left empty. Dealing from the stock adds one
card to the bottom of each tableau pile before play resumes, so a game will
have three more deals of seven cards and a final deal of two cards. Cards
cannot be played back from the foundation to the tableau.

Note that while Dalton used the singular when saying 'Any exposed card may
be moved into a vacant space [pile]', in the example game he plays, he moves
a group of cards into an empty pile. We follow the latter interpretation.

Dalton states that at the start the bottom card of each pile is exposed and
doesn't explicitly state what is permitted if a movable run occurs by
chance. However, in the sample game he plays, he does not distinguish
between cards that appeared at the bottom of the column at the start versus
those that did not, so we adopt the interpretation that runs may be
moved even if they first occurred by chance. This is consistent with the
software implementations we have seen.

We denote the rules above as *Up-Suit-AnyRun*. The third part of each name
is because many variants have evolved that alter what can be done with empty
piles. We refer to these as:

- *Up-Suit-None*: Empty piles can only be filled when dealing from stock.
- *Up-Suit-Any1*: Empty piles can be filled by any single card, but not by
  a movable run.
- *Up-Suit-HighRun*: Empty piles can be filled a single highest rank card,
  or a run starting with the highest rank card (i.e., if the base card was
  a seven, an empty pile can be filled only with a six or run starting with
  a six).
- *Up-Suit-High1*: Empty piles can be filled by a single highest rank card.

## *Down-Color* and *Up-Color* variants
Among this group, the primary variant of interest is *Down-Color-None*,
which corresponds to the game as played on AisleRiot, which is where we
became interested in the game. We verified the rules on 
AisleRiot version 3.22.23.

The first variation from the Dalton rules is that cards are dealt face-down
in the tableau except for the final card dealt in each pile. We start these
variant names with *Down-* instead of *Up-*. The second variation is that
runs may be moved if they are the same color instead of requiring they be
the same suit. We use *-Color-* as the second part of the variant name to
indicate this. The third part of the variant name is as described for the
Dalton variants.

Other variants of interest in this class are *Up-Color-AnyRun*. This and
*Up-Color-None* match the rules described on the website politaire.com,
which offers solitaire play [7]. This site is of interest to us as it hosts
an article by Wolter [4] that analyzes the winnability of the game as
played on the site.

## Parlett (1979) and *NoSplit* variants
Parlett gives rules like *Up-Suit-None* but adds the restriction that
movable runs must be moved in their entirety [3]. We denote this as
*Up-Suit-None-NoSplit*. We also allow other rule variants to have this
option and denote these by adding *-NoSplit* to the end of of the rule name.

# Methodology
## Optimizations
The following optimizations were used to improve
(or attempt to improve) the run-time over a naive depth-first search
of all possible moves:

1. When moving to an empty pile is not allowed, if the highest rank card
(e.g., a king if the base card is an ace) is placed in a tableau pile below
a lower card
of the same suit, the lower card can never be moved from the pile. This is
detected as soon as the king is placed. Therefore, some games can be
determined to be not winnable by examining only the starting layout. Note
while this optimization improves run time, it is not possible to determine
the maximum possible score if a branch is terminated for this reason. This
concept can be extended by noting that if the king of clubs blocks the
queen of hearts and the king of hearts blocks the queen of clubs, the game
is also unwinnable. In general, we define after each deal a four vertex
graph (one vertex for each suit), where an edge denotes which suits are
blocked by the suit corresponding to the vertex. The state is not winnable
if a cycle exists in the graph. This only needs to be checked after a deal.
Users can disable this optimization with an input parameter.

2. A card is immediately placed on a foundation if its rank is no more than
the rank of the top foundation card of the same color suit plus two. For
example, if the base card is an ace, and we have already played up to the
six of spades in the foundation, we immediately play the ace of clubs up
to the eight of clubs (if possible) to the foundation. We would not
immediately play the nine of clubs to the foundation as it might be
needed in the tableau to move the eight of spades.

3. We track states that we have already determined to be not winnable in
a set (which was call the 'losing states set'). For example, suppose the
initial state has two possible moves: M1) move a card from pile 1 to 2;
M2) move a card from pile 4 to 5. Once we determine the sequence M1 → M2
is not winnable, there is no need to check the sequence M2 → M1, as they
both result in the same state. The user can specify when to disable
the losing states set based on the number of cards left in the stock.
Use of this parameter might be necessary as the size of this set can
exhaust the memory for rules that allow many move possibilities. The
state stored is the number of cards left in the stock and the
arrangements of cards in the tableau. No information is stored about how
the state was reached.

4. When use of the losing state set is disabled, we employ other
optimizations to reduce the search space. We track for each pile the last
move depth (ie, the number of plays since the start of the game the pile
was last involved in a move between tableau piles), the number of cards
moved, whether the pile was moved from or to, and whether the bottom card
in the moved pile could be played to the foundation at the time of the move.
(This last attribute is set for the target pile only). The depth is set to
0 when a card is played to the foundation or a pile dealt to. The disallowed
moves are: (a) reversal of a previous tableau move without an intervening
move to foundation or deal; (b) making the last deal after a tableau move
where neither pile is dealt to and neither file had a card played to
foundation; (c) playing the bottom card of the moved pile to the foundation
after the tableau move if it could have been played at the time of the move
(and there has been no subsequent move to the pile or deal onto the pile).
These optimizations are only employed when the losing states set is
disabled, as they use information not stored in the losing states set to
determine whether a move can be played.

5. To prevent infinite loops, we use a set that stores the game state
(number of cards in the stock and arrangement of cards in the tableau)
for the current path through the game (ie, removing states from the set
when moves are undone). This is disabled if runs cannot be split and
moves to empty tableau piles are not allowed, as loops cannot occur under
this combination of parameter settings.

6. The simulation is implemented using three equal-length stacks where the
nth item describes an aspect of the state of the game at the nth move.
These three stacks store: (1) the moves performed, (2) the valid moves not
yet attempted, and (3) the information about last tableau moves described
in Optimization (4). A single state object in the `Agnes` class initially
stores information about the starting state, such as the cards in the
foundation, the arrangement of cards in the tableau, and the number of cards
left in the stock. When a move is performed or undone, the state object is
updated in place based on the move information. Initial testing found this
implementation to be about 5–7 times faster than using a stack of state objects,
although this hasn't been retested after the addition of other optimizations.

7. If there are multiple empty columns in the tableau that cannot be
covered by a future deal, then it doesn't matter which column is played
in, so the first is always chosen. Similarly, we do not consider a move
that moves the entirety of one column to a different empty column when
both columns cannot be covered by a future deal.

8. When moves to empty piles allow zero or multiple cards, we reduce the
space of moves to consider when the stock is empty or near empty (without
changing the win possibility or maximum score that can be attained). In
these rules, we use the term 'top card' to describe the highest-rank card
in the pile being moved and 'same-color top card' to be the card with equal
rank in the same-color suit. The rules are: (a) when moving runs by suit,
we never split a run between same-suit cards when the stock is empty;
(b) we never split a run between same-suit cards when neither pile can be
covered by a future deal and the same-color top card is in the foundation;
(c) when the stock is empty, we force a move onto a card of the same suit
where possible when we know the target pile cannot be needed to move the
same-color top card (ie, the same-color top card is already in the
foundation or in same-suit sequence or the card one rank higher than the
same-color top card is already exposed at the bottom of a pile); (d) when
the stock is empty, we force a move to the foundation if the card being
moved cannot be needed as a target to be moved onto (ie, if the card in the
same-color suit that is one rank lower is already in the foundation or in
same-suit sequence).

Lastly, note that if win rate is the only output statistic of interest
and results are being calculated for multiple rule sets, users can exploit
the fact that all wins under some rule set is sometimes a subset of wins
under another rule set. For example, any game winnable when splitting
movable runs is not allowed is also winnable when splitting movable runs is
allowed, when other parameter values are fixed.

## Statistical Analysis
Ten thousand decks were simulated using this program version 1.0.0. We
calculated the win rates and the 95% confidence intervals (95% CI)
using the score (Wilson) method for the following rules:
*Down-Color-None*, and the twelve rule variants for *Up-Color* and
*Up-Suit* that use an empty pile rule of *None*, *HighRun*, and *AnyRun*
with and without the *NoSplit* option. If a set of simulations consumed
too much memory, the simulation was re-run setting a maximum number of
states, and win rates were calculated assuming all incomplete
simulations were losses and then again assuming all were wins.

For each set of rules, the mean (standard deviation) and maximum number
of states examined were also reported. This statistic counts repeated
states each time they are created.

Lastly, we calculated separate p-values testing the equality of our
estimate with those published by Masten [5] and Wolter \[4\] (the latter
only when the rule for empty piles was *None*). A Chi-square test or Fisher
exact test was used, as appropriate.

All simulations were run using this C++ implementation of this program.
The
first thousand simulations for each rule variant were also run using 
a Python implementation (`quagnes` package) on Python version 3.11.2,
and the simulation
result (win, loss, exceeded maximum states) and number of states examined
were confirmed to match the C++ version. A laptop running 32-bit
Debian GNU/Linux 12 with 8 gigabytes of RAM was used for the simulations.
Statistical analyses were conducted in R version 4.2.2.

# Results
High memory usage required the use of a maximum states threshold
of 60 million states for *Up-Color-HighRun* and 5 million states for
*Up-Color-AnyRun*. A lower threshold was used for the latter because
memory usage was primarily due to the depth of the search tree rather
than the size of the losing states set. The program could likely have
been run with a higher threshold than 5 million, but the first 245
games tested with a threshold of 40 million states found that the
maximum states examined for completed games was 2.1 million.

The results of the simulations are shown in the table below.

| Rule Variant               | Completed Simulations, (n) | Wins, n (% [95% CI]) [a] | P-value [b] | Mean (SD) States Examined (10^3) | Maximum States Examined (10^6) |
| :------------------------- | :---------: | :-------------------------: | :-----: | :---------------: | :-----: |
| *Down-Color-None*          |  10,000     | 99 (1.0% [0.8%, 1.2%])       | 0.40   | 45.8 (797.2)      | 42.2    |
| *Up-Color-None*            |  10,000     | 113 (1.1% [0.9%, 1.4%])      | 0.03   | 49.0 (829.8)      | 42.1    |
| *Up-Color-None-NoSplit*    |  10,000     | 45 (0.4% [0.3%, 0.6%])       | <.0001 | 12.8 (206.1)      | 9.8     |
| *Up-Color-HighRun* [c]     |   9,956     | 4025 (40.4% [39.5%, 41.4%], 40.9% [39.9%, 41.8%]) | <.0001, <.0001 | 796.3 (5088.7)    | 60.0    |
| *Up-Color-HighRun-NoSplit* |  10,000     | 3361 (33.6% [32.7%, 34.5%])  | <.0001 | 164.0 (1709.4)    | 125.4   |
| *Up-Color-AnyRun* [d]      |   9,792     | 7698 (78.6% [77.8%, 79.4%], 80.7% [79.9%, 81.5%]) | <.0001, <.0001 | 186.3 (779.9)     | 5.0     |
| *Up-Color-AnyRun-NoSplit*  |  10,000     | 7723 (77.2% [76.4%, 78.0%])  | <.0001 | 21.6 (254.8)      | 16.7    |
| *Up-Suit-None*             |  10,000     | 42 (0.4% [0.3%, 0.6%])       | <.0001 | 8.8 (124.1)       | 4.8     |
| *Up-Suit-None-NoSplit*     |  10,000     | 40 (0.4% [0.3%, 0.5%])       | <.0001 | 5.1 (68.8)        | 3.2     |
| *Up-Suit-HighRun*          |  10,000     | 1454 (14.5% [13.9%, 15.2%])  | 0.92   | 183.0 (858.1)     | 29.1    |
| *Up-Suit-HighRun-NoSplit*  |  10,000     | 1411 (14.1% [13.4%, 14.8%])  | 0.30   | 101.8 (434.1)     | 16.9    |
| *Up-Suit-AnyRun*           |  10,000     | 6455 (64.5% [63.6%, 65.5%])  | 0.07   | 220.7 (2833.8)    | 188.7   |
| *Up-Suit-AnyRun-NoSplit*   |  10,000     | 6384 (63.8% [62.9%, 64.8%])  | 0.69   | 54.2 (318.4)      | 15.5    |

[a] If not all simulations were completed, win rates and P-values are reported twice assuming first all incomplete simulations are losses and then assuming all incomplete simulations are wins.

[b] P-value for comparison vs Masten results.

[c] Simulations stopped after 60,000,000 states examined.

[d] Simulations stopped after 5,000,000 states examined.

# Discussion
We found 1.1% of games were winnable under the *Up-Color-None* rules and
1.0% of games were winnable under the *Down-Color-None* rules. For the
former, the comparison to Masten's results gave a statistically significant
difference at the 95% confidence level while the latter did not.  Our
simulations for *Up-Suit-HighRun*, *Up-Suit-HighRun-NoSplit*, and
*Up-Suit-AnyRun-NoSplit* were not statistically significantly different from
those of Masten, although *Up-Suit-None* and *Up-Suit-None-NoSplit* were.

A limitation of using Masten's results is he states win rates but isn't
explicit about which rules are used, with the exception of how empty
piles are filled. He refers readers to Keller's discussion [6] for more
information, and this discussion suggests that Agnes rules follow
Whitehead rules (another solitaire) and require movable runs to be
the same suit. That is, Keller indicates the rules are *Up-Suit-None*
in our terminology [5,6]. However, Keller then goes on to note that all
computer implementations he had seen allow moves by colored runs and not
by same-suit runs, which would corresponds to the *Up-Color-None* rules in
our terminology.

It was unexpected to find that when the rule for empty piles is *None*, our
results for dealing face-down and moving by color matched Masten, while
when the rule for empty piles is *HighRun* or *AnyRun*, our results for
dealing face-up and moving by suit matched. It is unclear if Masten
reported results for different move rules or if the statistically
significant differences we found were due to chance.

Despite these uncertainties about Masten's estimates, we add 95% CIs to
his reported win rates and include them here. He reports the previously
mentioned win rate (95% CI) of 0.9% (0.8%, 1.0%) when empty columns cannot
be filled with moves from the tableau, 63.6% (63.3%, 63.9%) when the empty
column can be filled by any movable run or single card (or perhaps
disallowing runs — Masten is not explicit, but our results match filling
with a run or single card), and 14.5% (14.3%, 14.7%) when empty columns can
be filled only by a run starting with the highest rank card or single
highest-rank card (or again, perhaps disallowing runs).

All of our results were larger than the 45/1,000,000 reported by Wolter
at significance level P<.0001. Given the large difference between our
results and Wolter's results, we believe Wolter's results are incorrect
and should not be cited.

We have estimated win rates that to our knowledge have not been previously
reported for *Down-Color-None*, giving a win rate that is about 10%
smaller than *Up-Color-None* (1.0% vs 1.1%, respectively).
Similarly, we believe the analysis of win rates with and without the
restriction on splitting movable runs has not previously been reported.
This restriction has minimal impact when runs are moved by suit but
a substantial impact in some variants when runs are moved by color, giving
a 60% reduction in the win rate (0.4% vs 1.1%) for Parlett's variant where
empty tableau piles cannot be filled by tableau moves and an at
least 17% reduction in the win rate (33.6% vs at least 40.4%) when
empty tableau piles can be filed by a highest-rank card or run starting
with such a card.

A limitation of our analysis is that high memory consumption resulted in
about 0.5% and 2.0% of games not being completed for the
*Up-Color-HighRun* and *Up-Color-AnyRun* variants, respectively. It may
be possible with the software we wrote to analyze all *Up-Color-HighRun*
games in a reasonable time, although this is probably not the case for
*Up-Color-AnyRun* where the memory exhaustion is due to the large depth
of the search tree. In the latter case a better approach is likely to more
carefully analyze whether additional optimizations similar to Optimizations
(8a)-(8d) are possible to reduce the search space at the end of the game.
It might also be useful to sort the piles before saving the state in the
losing states set (under the restriction that we only sort piles that
cannot be covered by future deals).

# References
[1] Agnes (card game). Wikipedia.
    https://en.wikipedia.org/wiki/Agnes_(card_game). Retrieved
    March 15, 2024.

[2] Dalton W (1909). "My favourite Patiences" in The Strand Magazine,
    Vol 38.

[3] Parlett D (1979). The Penguin Book of Patience. London: Penguin.

[4] Wolter J (2013). Experimental analysis of Agnes Sorel solitaire.
    https://politaire.com/article/agnessorel.html. Retrieved
    March 15, 2024.

[5] Masten M (2021). Agnes Sorel.
    https://solitairewinrates.com/AgnesSorel.html. Retrieved
    March 17, 2024.

[6] Keller M (2021). Whitehead and Agnes -- packing in color.
    https://www.solitairelaboratory.com/whitehead.html. Retrieved
    March 17, 2024.

[7] Wolter J (2014). Rules for Agnes Sorel solitaire.
    https://politaire.com/help/agnessorel. Retrieved March 17, 2024.
