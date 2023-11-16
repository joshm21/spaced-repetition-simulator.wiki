**Use this sheet to define when new cards are added and how cards are reviwed.**

See instructions below and read about the different review strategies.

# How to Use the Sessions Sheet
1. Load an example using the Simulator custom menu
2. Adjust the example to your liking

Each line in the sessions sheet represents one session where cards are reviewed. Column A defines the time (in hours) since the start of the simulation. New cards can be added to the review deck during any session using column B. Column C defines the maximum number of cards to review. Column D defines the strategy for which cards to review first.

# Review Strategies
If the number of cards due for review is greater than the maximum number of cards to review (column C), then it can be helpful to prioritize the order of these cards. To allow flexibility, the simulator allows cards due for review to be sorted by the following fields:
* id
* dueAt
* streak
* coefficient
* base
* lifetimeReviews
* createdAt

The due cards can be sorted on any of these fields, ascending or descending. To define the sort order, enter a comma separated list in column D. If a + symbol is added after the field name, the sort order is ascending, otherwise the sort order is descending.

**Example review strategies**  
* to prioritize reviewing most mature cards first, enter "streak" in column D
* to prioritize reviewing oldest cards first, enter "createdAt+" in column D
* to prioritize most recently due cards, enter "dueAt" in column D
* to prioritize recently failed cards, enter "lifetimeReviews, streak+" in column D

Other review strategies are possible by created comma separated lists of the above fields, with or without the + symbol.