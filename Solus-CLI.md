# Solus CLI
The Solus CLI is a tool you can use to run, inspect, interact with, debug, and disassemble Solus code. The dbg mode of the CLI is currently only available on unix systems, due to using ncurses and my inability to work on a Windows machine at the moment. This wiki page will cover basic usage of the CLI and how it can help you learn to use Solus.

# Run
To run a code file (`.sol`, usually) with the CLI tool, simply use `solus run <file.sol>` where file.sol is your script file. It should let you know of any compile errors or runtime panics (user errors) with a pretty printed line highlighted.
### Compile Error Example
```
$ ctrc run ctr.tests/fread.ctr
error: ctr.tests/fread.ctr:2:11
2 | println(f)
~~~~~~~~~~~~~~^ Expected ';'
```
### Panic Example
```
$ ctrc run ctr.tests/fread.ctr 
ctr.tests/fread.ctr:1:11: error: Runtime Panic
1 | let f = panic(fread("baller.txt"));
~~~~~~~~~~~~^ Runtime Panic
File 'baller.txt' not found
```
After that, any program output is redirected to your terminal and the return value of the program (nil if none) will be displayed at the end.
```
1 Wowee!
2 Wowee!
3 Wowee!
Returned: (nil) nil
```

# Debug
To begin debugging a file with the Solus debugger, run `solus dbg <file.sol>` where file.sol is your script file. Currently, the debugger is limited to a single file, but it will soon support multiple loaded buffers. There are a few commands and modes to use in the debugger, but it's still easier to use than gdb.

### Basic Commands
- `r` Run/Resume
- `b` Toggle breakpoint
- `rs` Restart program
- `s` Stop program

### Cursor Modes
Typing `cm` will switch between the two available cursor modes, one which displays only the current line disassembled and one which displays from the cursor down.

<img width="1106" height="694" alt="Cursor cap ON" src="https://github.com/user-attachments/assets/f5f0a984-2e19-464f-91d3-5df86a8ec3aa" />
<img width="1106" height="694" alt="Cursor cap OFF" src="https://github.com/user-attachments/assets/2572c600-475d-4837-85d6-9d872eed5baf" />

### Panes
There are three different right panes to display. The `stack` pane can only be displayed while a program is currently running (started and hasn't stopped or returned). You can switch between different panes by typing their names: `asm`, `stack`, `out`. All program output is piped into the debugger's `out` pane while running under the debugger.

<img width="1106" height="694" alt="output" src="https://github.com/user-attachments/assets/646285cb-1317-4f94-bb5c-282fad62f93a" />
<img width="1106" height="694" alt="disassembly" src="https://github.com/user-attachments/assets/be570575-ae07-4939-a758-55d91e60e2f5" />
<img width="1106" height="694" alt="breakpoints" src="https://github.com/user-attachments/assets/dec125d7-7fc0-4a5e-8c12-9679b993de73" />

### CMD Script
You can also run scripts in the cmd line box, by first typing the `$` character. Anything following this character is interpreted as code, and it runs in the same global state as code run under the debugger. Restarting the program does not clear this state, and only quitting and reopening the debugger will clear the global state.
```
> $ io.println("You can write code in the input box just like this!");
```

<img width="1106" height="694" alt="cmdline running" src="https://github.com/user-attachments/assets/e6da8f04-720c-46cb-a675-94f68faf498d" />
<img width="1106" height="694" alt="globals" src="https://github.com/user-attachments/assets/aef26612-ab48-46e2-8fc7-11dc36d72101" />
