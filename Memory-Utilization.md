# Overview
In our analysis of win rates, some simulations did not complete due to high
memory utilization and had to be rerun when disabling the losing-states set
for empty stock. We present a discussion of how the memory utilization of
the program can be reduced and the estimated effects on run-time. We found
that storing a fixed-length structure of 48 bytes instead of a string in the set
that tracks losing states would reduce the memory used with a small estimated
increase in run-time.

# Background
In our analysis of win rates, the simulations that did not complete all had a
relatively small stack for the depth-first search of moves, and therefore the
memory use was dominated by the size of the losing-states set. The simulation
results were most recently generated using version 1.3.0 of this program.
Under this version, a state is stored as a `std::string` (string) object in a
`std::set`.
Here we also consider use of the `std::unordered_set` objects as well as
replacing string with a `std::vector<char>` or one of two fixed-size objects:
a `std::bitset` (storing 48\*8 bits) and a custom bitset class of the same
size that we named `ArraySix`. We also discuss the overhead associated with
use of such structures on a 64-bit system using the `gcc` compiler version
12.2.0 on Debian GNU/Linux 12.

# Data Structures
## Current Structures Used
String objects are 32 bytes and store the data on the heap when the length of
the data stored is longer than 15 bytes. Storing data on the heap requires
a header with overhead of 16 bytes. Each string object stored generates a
tree node of size 40 bytes (not including heap overhead). Each card in the
tableau is stored as a byte in the string, along with markers indicating
empty exposed or face-down piles for each tableau column. These empty-pile
markers are only written when the empty exposed pile could be followed by
non-empty exposed piles. When a pile is not-empty, the start of a new pile
is indicated by setting one of the two highest bits in the byte for the
first card in the pile (since only the lower six bits are needed to store
the rank and suit of the card).

## Alternative Structures
If string is replaced with `std::vector<char>`, the object size is reduced
from 32 to 24 bytes, but all data is stored on the heap.

We also considered two fixed-size data structures of size 48 bytes. To see
that 48 bytes is sufficient, we observe that we want to store the number of
cards left in the stock, 51 card values (one is already in the foundation),
and 14 markers indicating the end of the exposed and face-down piles. These can
all be stored using six bits each. (For the end-of-pile markers we use one six-bit
symbol for the end of the exposed piles and a different six-bit symbol for
the end of the face-down piles.) So far, we have described writing 66 items of
6 bits each. This can be reduced to 64\*6 bits = 48 bytes by never writing an
end-of-pile marker for the face-down pile in the first tableau column (as it
is always empty) and never writing the last end-of-pile marker once we have
written 64 bytes (since we know in such a case the only valid symbol that
could be written is the last end-of-pile marker). While it may be possible to
argue that a smaller size would be sufficient in some cases (e.g., omitting
pile-markers for face-down piles if all cards are dealt face-up in the
tableau), any size over 40 bytes would be memory-aligned to still use 48 bytes.

The fixed-size structures we used were a `std::bitset<48*8>` (bitset),
where one bit at a time is set using the normal indexing interface to this
class and a custom class that we call `ArraySix` that is the same size as
the bitset (i.e., bits stored in a `std::array<uint64_t, 6>`), but where
bit values are set using shifting and masking to set multiple bits at a time.

# Methodology
We executed 100 simulations under the *Up-Color-HighRun* and *Up-Color-AnyRun*
rule variants (the two rule variants with the longest run-time) and present
the total run-time for each rule variant when losing-state information is
stored in a string, bitset, `vector<char>`, or `ArraySix` object. We also
calculated the memory used when executing the first 25 million states of a
single starting deck (deck #639) that requires high memory utilization under
rule variant *Up-Color-HighRun*.  This memory use was obtained using the
`valgrind` tool with the `pages-as-heap=yes` option. Analyses were conducted
using both `std::set` and `std::unordered_set` where possible. The code
used for testing was committed to the `develop` branch of this repository
but is not in the `main` branch.

# Results
The simulation results are shown in the table below.

| Data structure | UCHR Deck #639, first 25 million states, memory use (M) | First 100 UCHR, run-time (s) | First 100 UCAR, run-time (s) |
| :----- | :-----: | :------: | :-----: |
| string in set | 441 | 42 | 65 |
| string in unordered set | 439 | 41 | 62 |
| bitset in unordered set | 267 [a] | 54 | 79 |
| ArraySix in unordered set | 319 [a] | 41 | 70 |
| ArraySix in set | 334 | 43 | 68 |
| vector<char> in set | 383 | 49 | 77 |

Abbreviations: M, megabytes; max, maximum s, seconds; UCAR, *Up-Color-AnyRun* rule variant;
UCHR, *Up-Color-HighRun* rule variant

[a] Storing bitset and `ArraySix` in an unordered set give different
memory estimates because the hash values differ due to a different
bit layouts in the structures.

# Discussion
We found that while strings are faster than other variable-length alternatives
tests, using a fixed-size structure can reduce the memory required by 25% with
almost the same run-time obtained for the *Up-Color-HighRun* rule variant
and a small increase for the *Up-Color-AnyRun* rule variant.

For variable-length structures, compression of the string stored might be
beneficial. A Huffman coding scheme could be implemented to store the cards
and pile markers using a symbol for each card value, two symbols to mark the
end of the exposed and face-down piles, and two symbols that replace the
card symbol if the card is in-suit sequence (in-sequence under a card of
the same suit) or in-color sequence (in-sequence under a card of the same
color). Under such a scheme, we would expect pile markers and the symbols
representing sequences to have length of less than six bits and card symbols
with bit-lengths that decrease from aces to kings, since lower-ranked cards
will be put into the foundation faster than higher-ranked cards.

We only used end-of-pile markers when we could not be sure the given pile
was the last empty pile (i.e., empty piles are stored after non-empty piles
for those piles that cannot be covered by future deals). However, we did
not use any marker to indicate the end of the tableau. Such a marker would not
be needed if our storage structure stores the length of bits in our data,
but if we were to use a string that stores the capacity in bytes, we would
not be able to distinguish between a card followed by empty pile(s) and
the same card followed by a card whose code-string is one or more zeros
followed by empty pile(s). We proceed with our discussion based on the
algorithm we used, but keep this in mind if we decide to actually store
compressed data.

To investigate the expected impact of Huffman compression on memory
utilization, we generated Huffman codes based on the frequency of
symbols, averaged across decks from (1) the first 1000 *Up-Color-HighRun* decks,
(2) deck #639 alone, (3) the top 1% of decks in terms of the number of
states examined. In all three cases, a maximum of 120 million states were used
per deck. We additionally required for simplicity and smoothing that the
frequency input into the Huffman coding procedure was the same (i.e., the
mean) for all cards of the same rank.

Preliminary results suggest that the length of string (excluding the bits
used to store the number of cards left in the stock) stored for the first
120 million states of deck #639 under *Up-Color-HighRun* require 39 bytes
uncompressed and could be reduced by 52% to an average
of 19 bytes using Huffman coding with a symbol table constructed using
the frequencies from the same deck. The reduction would be 43% if each symbol
frequency was set to the mean frequency from all first 1000 simulations and
50% when each symbol frequency was set to the mean from the top 1% of simulations
in terms of states examined.

A `std::vector<char>` will therefore even with compression use on average 59
bytes (19 bytes of data + 24 bytes for the object + 16 bytes for the heap
header) and will therefore exceed the fixed-length structures of 48 bytes.

For strings using the short-string optimization (SSO) threshold of 15 bytes,
we can bound the minimum bytes stored for deck #639 using Huffman coding on
frequencies from deck #639 very near the fixed-width size of 48 bytes.
We want to minimize the expression of total memory use: `M = 32 + 16p + A - (1-p)15`,
where `p` is the proportion of times the heap is required, and `A` is the
average length of a string in bytes. The term `32` is the size of the string
object, `16p` is the expected bytes used by the heap header,
and `(A - (1-p)15)` is the smallest possible average number of bytes across
all strings written to the heap. We have previously noted that `A = 19`. The
theoretical maximum number of bytes was calculated to be 56 (ie, by summing the
Huffman bits assigned to all 52 cards minus one ace plus the 7 end-of-pile
markers). Therefore, `p  ≥ A/56`, and `M` is minimized at `p = 0.34`, giving
a minimum average length of 46.5 bytes. We then add 3 bits as our above `A` does
not include the representation of the number of cards left in the stock (5
possibilities). So the theoretical savings using this compression scheme are
at most 1.1 bytes, but this is before noting we also expect to lose a byte per
string on average due to memory-alignment on the heap (0.34 times an expected loss
of 4 bytes per heap use).

Nevertheless, it may be possible to create an implementation using compressed
strings that requires less average memory than 48 bytes per string. It has been
shown that a string of size 24 can store 23 bytes locally, and it would
similarly be possible to create a similar custom class of 32 or 40 bytes that
can use all but one byte as local storage (or that can use all but 8 bytes if
that is needed for reasonable performance). Other practical decisions would
have to be made to implement the coding. For example, we would need to
determine whether it’s more beneficial to define the frequencies and codes at
run-time or compile-time, using for the latter, for example, the frequency
distribution of symbols from other high-memory utilization decks. Testing would
be required to determine if such schemes could yield memory savings with
acceptable performance.

It should also be observed that even if we
could reduce the average storage size required (e.g., from 48 bytes to 44 bytes),
any reduction would be mitigated by the memory required for the tree node
(40 bytes + 16 byte heap header) and heap header of the string itself
(16 bytes). So our theoretical reduction from 48 to 44 bytes would yield
a 4/120 = 3.3% reduction rather than a 4/48 = 8.3% reduction in overall memory
utilization.

Lastly, we note that one of the reasons we are concerned with memory
utilization is that memory was exhausted under the default settings for a small
number of simulations when estimating win rates. This required rerunning the
problematic simulations with the losing-states set disabled when the stock was
empty (which increases substantially the number of states examined). However,
the computer used for the simulations had only 8 gigabytes of RAM, a relatively
low amount. If the only goal were to get the simulations to complete, a
practical first-step would be to try a computer with 16 gigabytes of RAM.
Furthermore, we have not assessed whether any proposed changes to data
structures considered here would free up enough memory for all simulations to
complete.

In summary, the memory utilization by the program could be reduced by storing
the losing-state information in a fixed-size structure instead of a string. The
run-time increase appears to be small when using a custom class that sets
multiple bits at once compared with a larger run-time increase if `std::bitset`
were used. Because only a single high-memory use starting deck was considered
in our analysis, it may be beneficial to profile additional high-memory
use starting decks to improve the estimated average reduction in memory
utilization from this change.

