# Day 2

A robot drives round a circle track painted in six colours: red, orange,
yellow, green, blue, violet (`roygbv`), and then back to red. Each letter in
the puzzle input tells the robot which colour to drive to next. It starts
on red and always drives forwards. If it's asked for the colour it's already on, it has to go
all the way round, which is 6 steps.

- Part 1: follow the letters in order. How far does the robot drive?
- Part 2: we're allowed to shuffle the letters first. What's the furthest
  the robot can drive?

## How it works

**Part 1.** Go through the letters one at a time and count the steps. From
yellow to blue is 2 steps. From blue to orange is 3, because the robot goes
past violet and round to red first. Add up all the steps.

**Part 2.** The longest move is asking for the colour you're already on: a
whole lap, 6 steps. The next longest is the colour just behind you, which is
5 steps. So the best plan is:

1. Use up all the reds first. The robot starts on red, so every red is a
   whole lap.
2. Then step back to violet (5 steps) and use up all the violets.
3. Then blue, then green, then yellow, then orange.

If one colour is missing, you skip it and go to the next one back. Once the
letters are in that order, drive them just like Part 1.

## Debug mode

```
tagma run --feature debug
```

This prints every move, like `move    3: r -> b  +4  total 16`. That means
move number 3 went from red to blue, which was 4 steps, and the robot has
driven 16 steps so far. For Part 2 it also shows how many of each colour
there are.

## Tests

`tagma test` tries the examples from the puzzle, where we already know the
answers.
