**Use this sheet to view results of a simulation**

After defining the intervals and sessions, run a simulation using the custom menu "Simulator > Run new simulation". This will overwrite any previous simulation results in the results sheet.

**Column Explanations**
* A - the time in hours since the simulation began
* B - a json string describing the new variable values for any card that was changed during this session (useful for debugging). If the string is too long to be stored in a cell, it is gzip compressed. You can unzip it [here](https://www.multiutil.com/gzip-to-text-decompress/).

* C - lists ids of cards that were added during session
* D - lists ids of cards that were due during session
* E - lists ids of cards that were correctly reviewed during session
* F - lists ids of cards that were incorrectly reviewed during session

* G - lists how many cards were added at beginning of session
* H - lists how many cards were due during session
* I - lists how many cards were correctly reviewed during session
* J - lists how many cards were incorrectly reviewed during session
* K - lists how many total cards in deck at end of session
* L - lists how many cards were reviewed during session

* M - lists how many cards had streak level 0 at end of session
* N - lists how many cards had streak level 1 at end of session
* and so on
