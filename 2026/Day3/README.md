# Day 3

The puzzle gives us a map of a forest. A `#` is a tree and a `.` is empty
ground. We have to find squares where all four corners are trees.

- Part 1: count the squares that sit flat, like a box on a table.
- Part 2: count tilted squares too, like a box standing on its corner.

Here are two tiny forests, with spaces added to make them easier to read.
The first has a flat square and the second has a tilted one:

```
# . #        . # .
. . .        # . #
# . #        . # .
```

When we talk about a spot on the map we say (row, column). Rows go down,
columns go across, and we start counting at 0. So (0,2) is the top row,
third from the left.

## How it works

**Part 1.** Pick two trees in the same row. They could be the top corners of
a square. If they are 4 apart, the bottom corners must be 4 rows lower,
right underneath them. If both of those spots have trees, we found a square.
Do that for every pair of trees in every row.

**Part 2.** Pick any two trees, A and B, and pretend they are one side of a
square. Look at how you walk from A to B, like "1 down and 2 right". Turn
that walk a quarter turn and you get "2 down and 1 left". Walk that way from
A and from B, and you land on the other two corners. If both are trees, it's
a square. The square could be on either side of A and B, so we turn both
ways and check both.

There's one catch. A square has 4 sides, so we bump into the same square 4
times. To count it only once, each square gets one special side. Read the
map like a book (top row first, left to right) and look at the square's
corners. The first two you come to are the ends of the special side. We only
count a square when A and B are those two.

## Debug mode

```
tagma run --feature debug
```

This prints every square as it is found. When we bump into a square we
already counted, it prints a `skipped` line saying which square it was:

```
square    3: (0,24) (10,1) (33,11) (23,34)  step +10,-23  tilted  total 3
  skipped  : (0,24) (23,34) (33,11) (10,1)  side (0,24)-(23,34)  already found as square 3
```

## Tests

`tagma test` tries the code on some tiny forests where we already know the
answer, like the two above.
