# Day 4

Each line of the puzzle is a barcode made of colours: `r` `o` `y` `g` `b`
`v`. Some colours got smudged, and those are a `?`. A `?` can be any colour
we like.

To reprint a barcode, we give a printer a short pattern. It repeats the
pattern over and over until the barcode is long enough. Every letter in the
pattern costs money, so we want the shortest pattern we can find.

- Part 1: find the shortest pattern for every barcode and add up the
  lengths.
- Part 2: oops, all the lines were really one giant barcode. Glue them
  together and find the shortest pattern for that.

## How it works

We call the letters of the pattern A, B, C, and so on. With a pattern 3
long, the printer goes:

```
spot:     0 1 2 3 4 5 6 7
pattern:  A B C A B C A B
```

So A lands on spots 0, 3 and 6. B lands on 1, 4 and 7. C lands on 2 and 5.
Each letter starts at its own spot and then jumps ahead 3 at a time.

To check if a length works, look at each pattern letter on its own. Look at
the barcode in all the spots it lands on, and ignore the `?`s.

- If you only see one colour, that's the colour the letter has to be.
- If you only see `?`s, any colour is fine.
- If you see two different colours, the letter can't be both, so this
  length won't work.

Now try length 1, then 2, then 3, and stop at the first one that works. A
pattern as long as the whole barcode always works, so we always find one.

## Debug mode

```
tagma run --feature debug
```

This shows every length being tried, and every pattern letter being
checked. Here is the barcode `?rv`:

```
barcode ?rv
  trying length 1:
      A: spots 0 1 2  sees ? r v  -> two different colours, length 1 won't work
  trying length 2:
      A: spots 0 2  sees ? v  -> v
      B: spots 1  sees r  -> r
  answer: vr (length 2)  total 5
```

Part 2's barcode is really long, so each line only shows the first 10 spots,
and the patterns get so long that after Z the letters turn into numbers
(`#27`, `#28`, ...). There's a lot of output, so `| less` helps.

## Tests

`tagma test` tries the examples from the puzzle, where we already know the
answers.
