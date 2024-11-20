The Advent of Code consists of a series of puzzles in a very similar format, two puzzles per day for 25 days. The puzzles on the same day are linked and often it is appropriate for their solutions to share code - but not always. Each day folder needs the following for their puzzle needs:

**Program**
- A program `part1.py` that implements the first part of the puzzle.
- A program `part2.py` that implements the second part of the puzzle.
- A file for shared code that is imported by both parts. It can be empty for simple puzzles.

**Data**
- A test input and the expected result. 
  - These go into `test.txt` and `test.out`.
  - Or into `test1.txt`, `test2.txt`, `test1.out` and `test2.out` if the parts have separate test inputs.
- The challenge input, which goes into `input.txt` and is shared by both parts of the puzzle.

## Example

In AoC 2022, the puzzle for day 1 was:

```
--- Day 1: Calorie Counting --- 

One important consideration is food - in particular, the number of Calories 
each Elf is carrying (your puzzle input).

The Elves take turns writing down the number of Calories contained by the
various meals, snacks, rations, etc. that they've brought with them, one item
per line. Each Elf separates their own inventory from the previous Elf's
inventory (if any) by a blank line.

For example, suppose the Elves finish writing their items' Calories and end up
with the following list:

1000 2000 3000

4000

5000 6000

7000 8000 9000

10000 

This list represents the Calories of the food carried by five Elves:

The first Elf is carrying food with 1000, 2000, and 3000 Calories, a total of
6000 Calories. The second Elf is carrying one food item with 4000 Calories. The
third Elf is carrying food with 5000 and 6000 Calories, a total of 11000
Calories. The fourth Elf is carrying food with 7000, 8000, and 9000 Calories, a
total of 24000 Calories. The fifth Elf is carrying one food item with 10000
Calories. In case the Elves get hungry and need extra snacks, they need to know
which Elf to ask: they'd like to know how many Calories are being carried by the
Elf carrying the most Calories. In the example above, this is 24000 (carried by
the fourth Elf).

Find the Elf carrying the most Calories. How many total Calories is that Elf
carrying?
```

The file `test.txt` consists of:
```
1000 2000 3000

4000

5000 6000

7000 8000 9000

10000 
```

And the file `test.out` contains the string `24000`.

The `input.txt` file is actually quite long, so not displayed here.

The shared code `day01.py` contained a utility class:
```py
class DataBuilder:

    def __init__( self ):
        self._current = []
        self._data = []

    def add( self, number ):
        self._current.append( number )

    def end( self ):
        if self._current:
            self._data.append( self._current )
            self._current = []

    def result( self ):
        self.end()
        d = self._data
        self._data = []
        return d

def parseCaloriesFile( fname ):
    g = DataBuilder()
    with open( fname, 'r' ) as file:
        for line in map( lambda L: L.strip(), file ):
            if line:
                g.add( int( line ) )
            else:
                g.end()
    return g.result()
```

And `part1.py` looked like this:

```py
from calories import parseCaloriesFile

def findMax( data ):
    return max( map( sum, data ) )

def part1( *, srcfile ):
    data = parseCaloriesFile( srcfile )
    mx = findMax( data )
    print( mx )

if __name__ == "__main__":
    part1( srcfile='input.txt' )
```

The puzzle then continues with part 2:
```
By the time you calculate the answer to the Elves' question, they've already
realized that the Elf carrying the most Calories of food might eventually run
out of snacks.

To avoid this unacceptable situation, the Elves would instead like to know the
total Calories carried by the top three Elves carrying the most Calories. That
way, even if one of those Elves runs out of snacks, they still have two backups.

In the example above, the top three Elves are the fourth Elf (with 24000
Calories), then the third Elf (with 11000 Calories), then the fifth Elf (with
10000 Calories). The sum of the Calories carried by these three elves is 45000.

Find the top three Elves carrying the most Calories. How many Calories are those
Elves carrying in total?
```

And `part2.py` looks like this:

```py
from calories import parseCaloriesFile

def sumTop3( data ):
    sums = sorted( map( sum, data ), reverse=True )
    return sum( sums[0:3] )

def part2( *, srcfile ):
    data = parseCaloriesFile( srcfile )
    subtotal = sumTop3( data )
    print( subtotal )

if __name__ == "__main__":
    part2( srcfile='input.txt' )
```

## Unit Tests

One of the ways you are quite likely to want to expand the complexity of a very basic script is by adding unit tests.The `pytest` package is installed globally, so you do not need to create a poetry package to install it as a dev dependency. The `pytest` tool will look for any files that have a name matching `*_test.py` or `test_*.py`. Keep it simple and lightweight because AoC is all about speed.

## Add Extra Command-Line Options

## Add PyPI Packages

