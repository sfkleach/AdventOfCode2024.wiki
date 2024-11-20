This section describes some common ways in which you break out of the simple structure.

## Unit Tests

One of the ways you are quite likely to want to expand the complexity of a very basic script is by adding unit tests.The `pytest` package is installed globally, so you do not need to create a poetry package to install it as a dev dependency. The `pytest` tool will look for any files that have a name matching `*_test.py` or `test_*.py`. Keep it simple and lightweight because AoC is all about speed.

## Add Extra Command-Line Options

Another common feature to add is extra command line options. For example you are likely to want it to take the `test.txt` file as an input when you are testing but then switch to the `input.txt` file. A good way of doing this is by adding a command-line option `--input`.

This particular option is so common that the initial `part1.py` and `part2.py` already include this and use the built in `argparse` package to do so.

## Add PyPI Packages