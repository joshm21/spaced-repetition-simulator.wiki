**Use this sheet to define the intervals between card reviews.**

Read about the different interval types and see instructions below.

# Supported Interval Types
* exponential intervals
* supermemo intervals
* leitner intervals
* intervals defined by custom formulas

**Exponential Intervals**  
One can model intervals that grow exponentially using functions. Perhaps the most common example is intervals which double in length after each successful review. To model this, one can use the function f(x) = 24 * 2 ^ x, where x represents the number of consecutive correct reviews, and f(x) represents the interval length. Here 24 (the coefficient) sets the initial value when x = 0, and 2 (the base) sets how quickly the interval grows.

**Supermemo Intervals**  
The [SuperMemo algorithms](https://en.wikipedia.org/wiki/SuperMemo) are similar to exponential ones, except the "ease factor" or base can be increased or decreased. Additionally, reviewed cards are not only marked correct or incorrect, but also allow a user to define how easy or hard the card was; for the sake of this simulator, this feature is not considered.

**Leitner Intervals**  
The [Leitner system](https://en.wikipedia.org/wiki/Leitner_system) depends not on a mathematical formula to calculate intervals, but user definitions;the number of boxes and interval for each box is specified by the user.

**Custom Intervals**  
Use any combination of the above systems or create your own.

# How to Use the Intervals Sheet
1. Load an example using the Simulator custom menu
2. Adjust the example to your liking

**How Intervals Are Calculated (see code in Card.gs)**  
If correct: set the card's new streak using the value in column C. Then change the values of the coefficient and base by the values in columns D and G, but make sure they coefficient and base remain within the min and max values in columns E, F, H, and I. Calculate the new interval as current coefficient value * current base value ^ (current streak value - 1). Finally, make sure the calculated interval falls within the min and max in columns J and K.

If incorrect: set the card's new streak using the value in column L. Then change the values of the coefficient and base by the values in columns M and P, but make sure they coefficient and base remain within the min and max values in columns N, O, Q, and R. Calculate the new interval as current coefficient value * current base value ^ (current streak value - 1). Finally, make sure the calculated interval falls within the min and max in columns S and T.

**Columns Explanations**
* A - Streak: how many times in a row a card is marked correct
* B - Accuracy: how often the card is marked correct
* C, L - New Streak: the new streak for the card after reviewing
* D-F, M-O - Coefficient: increment/decrement coefficient by change, but ensure still within min and max
* G-I, P-R - Base: increment/decrement base by change, but ensure still within min and max
* J, S - Min: the minimum interval
* K, T - Max: the maximum interval



