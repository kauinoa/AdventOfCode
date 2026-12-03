# Day 1

The puzzle input is a long list of numbers, one on each line. Some numbers
show up lots of times. We have to count how many times each one shows up.

- Part 1: find the three numbers that show up the most, and multiply them.
- Part 2: find the three numbers that show up the least, and multiply them.

## How it works

First we go down the list and keep a tally for each number, like making
tally marks on paper. The first time we see 646 its count is 1. The next
time it goes up to 2, and so on.

Then we put the numbers in order by their counts. It works like sorting a
hand of cards: pick up the next card and slide it along until it's in the
right place. If two numbers have the same count, the one we saw first stays
in front.

Last, we take the first three numbers and multiply them together.

- `src/counter.sten` does the counting
- `src/ranking.sten` does the sorting and the multiplying
