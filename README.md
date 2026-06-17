# Simple Python Shell

This project builds a tiny command shell from scratch in Python. It is designed
for students who have reached the iteration chapter in *Python for Everybody*.

The shell practices:

- reading user input with `input`
- repeating work with `while True`
- stopping loops with `break`
- skipping work with `continue`
- choosing behavior with `if`, `elif`, and `else`
- counting and accumulating values inside loops
- looping through a list with `for`

The program also uses a few small string helpers such as `strip`, `lower`, and
`split` because command text needs to be cleaned before it can be understood.

## Run The Shell

```bash
python3 simple_shell.py
```

Then try:

```text
pyshell> help
pyshell> echo hello class
pyshell> count 5
pyshell> repeat 3 Python is fun
pyshell> total
pyshell> history
pyshell> exit
```

## Commands

| Command | What it does |
| --- | --- |
| `help` | Shows the command list |
| `about` | Explains the project |
| `echo MESSAGE` | Prints a message |
| `count NUMBER` | Counts from 1 to the number |
| `repeat N MESSAGE` | Prints a message several times |
| `total` | Adds numbers until the user types `done` |
| `history` | Shows commands entered in the current session |
| `clear` | Prints blank lines |
| `exit` or `quit` | Stops the shell |

## Why This Is A Shell

A shell is a program that waits for a command, decides what the command means,
runs the command, and then waits again.

In this project, that idea lives in `run_shell`:

```python
while True:
    line = input(PROMPT)
    command, argument = parse_line(line)
    keep_running = handle_command(command, argument, history)
```

That loop is the heart of the project.

## Suggested Student Exercises

1. Add a `greet NAME` command.
2. Add a `square NUMBER` command.
3. Change `history` so it does not save the `history` command itself.
4. Add a `largest` command that asks for numbers and prints the largest one.
5. Add comments explaining where the project uses `break` and `continue`.

## Run Tests

```bash
python3 -m unittest
```
