# Two-Deck Hearts
 
My friends and I play Hearts, but recently we started playing a version with two decks where we deal 51 cards. This is a Monte Carlo analysis of the total point values in the dealt cards, and how often each total comes up.
 
The simulation is in `Hearts_Two_Deck_Test.ipynb`. This file explains the results saved in that notebook, from 100,000 simulated deals per case.
 
## How the simulation works
 
- **The pool.** Two decks make 104 cards. Each deck has 13 hearts (1 point each), 1 queen of spades (13 points) and 38 cards worth 0 points. The whole pool holds 52 points.
- **One trial.** Deal 51 (or 52) cards from the 104 without replacement, add up their points, and record the total.
- **Repeat.** Run many trials, then convert the counts into the percentage of deals that produce each total from 0 to 52.
 
The results come from two runs:
 
| Run | Cards dealt | Players | Cards per player |
|---|---|---|---|
| 52 cards, 4 hands | 52 | 4 | 13 |
| 51 cards, 3 hands | 51 | 3 | 17 |
 
Each result list in the notebook has 53 numbers. Position *n* is the percent of deals whose cards total exactly *n* points.
 
## Results
 
| | 52 cards (4 hands) | 51 cards (3 hands) |
|---|---|---|
| Average total | 26.0 | 25.5 |
| Most common total | 26 (9.00%) | 26 (9.04%), with 25 close behind (8.62%) |
| Left hump peaks at | 13 (4.49%) | 13 (4.59%) |
| Right hump peaks at | 39 (4.43%) | 38 (4.18%) |
| Dips between humps | about 0.19% at 19 and 33 | about 0.18% at 19 and 0.19% at 33 |
| Chance of under 10 points | about 1.1% | about 1.4% |

The totals form **three humps**, not a single bell curve.
 
## Why there are three humps
 
Almost all of the variation comes from the two 13-point queens of spades:
 
- **No queen dealt** (about 25%): the total is just the number of hearts dealt. Across 52 cards that averages 13 and usually lands within a few points of it. This is the left hump.
- **One queen dealt** (about 50%): the total is the hearts plus 13, so it centers around 26. This is the tallest hump.
- **Both queens dealt** (about 25%): the total is the hearts plus 26, so it centers around 39. This is the right hump.
 
These shares match the math. For 52 cards the chance of drawing neither queen is (52/104) × (51/103) ≈ 24.8%. Adding up the left hump (totals 0 to 19) in the results gives 24.7%, which is within sampling noise.
 
The dips near 19-20 and 32-33 happen because it's rare to have an unusually high heart count with no queens, or an unusually low one with two queens. Those are the only deals that land between the humps.
 
## 52 cards vs. 51 cards
 
- **52 cards is symmetric.** In theory the curve mirrors around 26, so a total of 13 is as likely as 39. The simulated values differ slightly because of sampling noise.
- **51 cards is slightly skewed.** Dealing one fewer card lowers the average to 25.5 and makes the lower hump a bit more likely (about 25.7% chance of no queen versus 23.8% for both queens). That's why 25 and 26 are nearly tied, and why the right hump peaks a point earlier, at 38.
- **Practical takeaway.** In both games, a deal with about 26 points total is the most likely single outcome, and extreme deals (under 10 points or over 42) are rare, about 1.5% of deals or less on each side.
 
## Notes

- Values are percentages and each list sums to 100.
- Results change slightly from run to run.
