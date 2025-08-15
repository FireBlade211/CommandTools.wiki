# `run` tool
The `run` tool allows you to run applications with many parameters.

### Quick Overview
**Syntax** 
```bat
run <PATH> [<ARGS>] [options]
```
**Parameters** [⬇️](#parameters "Scroll to section")<br>
<br>
\<PATH\><br>
[\<ARGS\>]<br><br>
**Flags** [⬇️](#flags "Scroll to section")<br>
- `-n` (`--noShellExec`)
- `-d` (`--workingDir`)
- `-u` (`--user`)
- `-p` (`--password`)
- `-w` (`--noCreateWindow`)
<br>[...and 8 more](#flags "Scroll to section")

# Parameters
- **\<PATH\>** *The file path to start.*
- **[\<ARGS\>]** *The arguments to start the process with.* (optional)

# Flags
- `-n` (`--noShellExec`)<br>
Do not use the Windows shell to start the process. If enabled, you'll have to pass an actual executable file, as the Windows shell is required for file associations. When disabled, `run` will use the `ShellExecute`/`ShellExecuteEx` function from the Windows API to start the process. Otherwise, the process will be started directly.
- `-d` (`--workingDir`)<br>
The working directory to start the process in. Defaults to the current working directory `run` was started in.
- `-u` (`--user`)<br>
 The user to start the process under. **Warning!** Users like `System` and `TrustedInstaller` won't work, because they require a password. Support for this (`System` and `TrustedInstaller` execution) is planned to be added in the future (though as its own flag).
- `-p` (`--password`)<br>
 The password of the user specified in `--user`.
- `-w` (`--noCreateWindow`)<br>
If this flag is specified, `run` will tell Windows not to create a window for the application.
- `-a` (`--admin`)<br>
Start the process as an administrator. This is done by setting the launch verb to **runas** when calling the Windows API. Support for other verbs may be added in the future (maybe through a --verb flag?)
- `-o`, `-i`, `-e` (`--redirout`, `--redirin`, `--redirerr`)<br>
Redirect the standard output (`stdout`), standard input (`stdin`), or standard error stream of the application to `run`'s standard output, input, or error stream. This means, whatever the application outputs to the console that doesn't belong in the other streams, will get outputted by `run`.
- `-s` (`--windowStyle`)<br>
Specify the initial window style the process should be created with. Available options are:
  - `Hidden`: The hidden window style. Windows displays a hidden window by not drawing it. A hidden window cannot receive input. If used, the `-n` or `--noShellExec` flags cannot be set.
  - `Normal`: The normal, visible window style. Windows displays a window with this style on the screen.
  - `Maximized`: The maximized window style. A window with this style fills the screen, and can't be moved around, so dragging its title bar simply restores it.
  - `Minimized`: The window is minimized. It's not visible, and it only appears in the taskbar. Unlike `Hidden`, a window with this style still appears in the taskbar and can be restored.
- `-env` (`--environment`)<br>
 A JSON string specifying environment variables to start the process with. For longer strings, use a response file (`.rsp`) with `@filename.rsp`. 
 Example:
    ```bat
    run "C:\Program Files\ProcessInfoViewer\ProcessInfoViewer.exe" -env @myresponsefile.rsp
    ```
- `-oev` (`--overenv`)<br>
Override the environment variables for the process instead of appending them to the existing ones when combined with `--environment` (`-env`).
- `-t` (`--title`)<br>
 Override the title of the main window of the application if the application is a GUI app. **Warning!** Sometimes fails with short paths. If it doesn't work, try to expand the path. For example, change `notepad.exe` to `C:\Windows\System32\notepad.exe`.
   <details>
     <summary>
       <b>How it works</b> (technical explanation)
     </summary>
   
     When you run <code>run</code> with the <code>-t</code> flag, <code>run</code> first checks if the executable is a GUI app. The way it does this is 
     by looking at the application's executable file and parsing the PE headers to find the subsystem and checking if it's set to <b>Windows</b>. If it 
     is, <code>run</code> starts the process as usual. However, this time, it starts polling until the process creates a window every 300 ms. Once it 
     finds the window, it immediately calls the Windows API function <code>SetWindowTextW</code> to change the title of the window to the one requested.
   </details>

# Examples
```cmd
run "C:\Windows\System32\notepad.exe" -t "Notepad with Custom Title!!!11!!!"
run "cmd.exe" --workingDir "D:\MyDirectory"
run "cmd.exe" -a
```