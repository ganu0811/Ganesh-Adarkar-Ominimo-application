# Pricing enforcement

`pricing_enforcement(input_dict)` takes the motor insurance price dictionary, finds the prices that break the ordering rules, fixes them and explains every change. The input dictionary is not modified.

## Rules checked

Compared within the same slot (same product, variant and deductible):

- MTPL < Limited Casco < Casco
- Compact, Basic < Comfort < Premium (Compact and Basic are not compared with each other)
- Deductible 100 > 200 > 500 in price

Equal prices count as a violation.

## Output

A dictionary with three parts:

- `corrected_prices`: the fixed price dictionary
- `issues`: one line per changed price, saying what changed, from what to what, and which rule was broken
- `warnings`: things I flag but do not change (odd deductible steps, or prices that could not be fixed)

## Approach

1. Every rule is written as a (cheaper, dearer) pair of keys.
2. The function finds the broken pairs. The price that sits in the most broken pairs is the likely culprit, because one wrong price usually breaks several rules. Ties go to the price furthest from what its own deductible ladder suggests (the median of the three prices scaled back to deductible 100 with 0%, -10%, -20%).
3. That price is moved to a value strictly between its neighbours. I use the ladder value if it fits, otherwise the middle of the allowed range (or +7% if nothing sits above it).
4. This repeats until no rule is broken. Each fix settles all broken rules of that price and creates no new ones, so the loop ends.
5. Deductible steps far from about 10% (outside roughly 5% to 20%) are flagged but never changed.

## Assumptions

- The 10% and 7% references only guide the new value. I do not force prices to follow them.
- Limited Casco is compared with Casco only in the same variant and deductible slot.
- MTPL is changed only when it is clearly the outlier (for example above every Limited Casco price). Its new value, half of the cheapest Limited Casco price, is a placeholder.
- The input has all the keys, and prices are whole numbers.

## Example

In the notebook example, 11 rules were broken. The function lowered 9 Limited Casco prices and raised 2 Casco Compact prices, and no rule is broken afterwards. Two warnings remain for the Compact variant, whose deductible steps look uneven. The root cause is that Casco Compact is priced low, which I flag for review instead of guessing.

## Limitations

- It works best when only a few prices are wrong. When many are wrong at once, some cannot be fixed automatically and are reported in `warnings` instead of being guessed.
- Fixes are local to the broken rules. Prices that obey every rule but look odd are only flagged for deductible steps.
- I tested it outside the notebook on about 30 edge cases (ties, typos, reversed ladders, zero and negative prices).

## Questions:


1. Should Limited and Casco be compared only in the same variant and deductible slot, or across slots (Limited Premium 100 against Casco Compact 500)?
2. Can MTPL ever be corrected? If so, how should its new value be set?
3. Is a tie between two prices a violation? I assumed yes.
4. How closely should prices follow the 10% and 7% guides? The brief gives no reference for the gap between Limited Casco and Casco.
5. Is it better to change as few prices as possible, or is it fine to adjust a whole group when many are wrong?
6. Should prices be rounded to whole numbers only, or follow a business rounding rule?