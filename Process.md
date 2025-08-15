# `process` tool
The `process` tool allows you to manage processes on Windows.

### Quick Overview
**Syntax** 
```bat
process [command] [options]
```
**Flags** [⬇️](#flags "Scroll to section")<br>
- `-m` (`--machine`)

**Commands** [⬇️](#commands "Scroll to section")<br>
- `list`
- `kill`

# Flags
- `-m` (`--machine`)<br>
Specify the computer name to manage processes on. Specifying `.` is the same as specifying your computer name. Defaults to `.`.

# Commands
 - `list`<br>
    List the processes on the system.
    ### Quick Overview
    **Syntax**<br>
    ```bat
    process list [options]
    ```
    **Flags and Options**<br>
    - `SELECT` (`SEL`)
    - `-w` (`--windowed`)
    ## Flags and Options
    - `SELECT` (`SEL`)<br>
    Allows you to specify the columns to show in the process table. Follows the `SELECT` part of WMI query syntax. For examples, go to the [Examples](#examples) section. You can use the `*` wildcard to show all columns.
    - `-w` (`--windowed`)<br>
    If specified, the tool only lists processes that have windows.
- `kill`<br>
    Kills a process by name or PID.
    ### Quick Overview
    **Syntax**<br>
    ```bat
    process kill [command] [options]
    ```
   **Flags**<br>
   - `-f` (`--force`)
   - `-t` (`--tree`)
   
   **Commands**<br>
   - `name <NAME>`
   - `pid <PID>`
   
   ## Flags
   - `-f` (`--force`)<br>
   Forcefully terminate the process. When you forcefully kill a process, it doesn't trigger the process's main window's on-close handler. Instead, it 
   terminates immediately.
   - `-t` (`--tree`)<br>
   Terminate the entire process tree.

   ## Commands
   - `pid <PID>`<br>
   Kill a process by PID by specifying the PID in the <PID> parameter.
   - `name <NAME>`<br>
   Kill a process by name by specifying the name in the <NAME> parameter. The name can be either:
   <br>a) the process name,
   <br>b) the file name,
   <br>c) the file name (without an extension),
   <br>d) the entire file path.

# Examples
```cmd
process kill name notepad
process list SELECT Name,PID
process list SELECT *
process list -w SELECT Name,PID,Title,Handle,StartTime,Responding,CommandLine
process kill pid 45678
process list
process list -w
```