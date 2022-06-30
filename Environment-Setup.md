## Node.JS and TypeScript

1. Install [Node.JS](nodejs)
2. Open up Command Prompt
3. Type `npm install -g typescript` and `Enter`

## PHP and Streaming Widget

1. Install [XAMPP](xampp)
2. Run `XAMPP Control Panel` as administrator and register Apache to run as a service by checking the checkbox on the left side, meaning it will be running at all times. If you don't do this you will have to launch it manually when you want to use the widget.
3. Locate the `/xampp/htdocs/` as that is where we will put the widget files. e.g. `C:\xampp\htdocs\streaming_widget\[All of files in repository]` 
4. Install [PowerShell](powershell)
5. Open PowerShell (6 or higher) - It's not the PowerShell that comes with Windows 10. There should be numbers like this: `PowerShell 7 (x64)`
6. Use `cd` to locate the PowerShell directory where Streaming Widget you put. e.g. `cd C:\xampp\htdocs\streaming_widget`
7. Execute `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` to temporarily allow execution of downloaded scripts, it will only work in the shell you run it in and reset when closed.
8. Run `_first_run.ps1`. e.g. `C:\xampp\htdocs\streaming_widget\_first_run.ps1`


If you did all of this correctly, you can check it by openning [this page](http://localhost/streaming_widget/) with web browser and press F12. There should be something happens in the console.


## Visual Studio Code

1. Install [Visual Studio Code](vsc)
2. Launch Code and run `File > Open Folder...` and locate the root of the streaming widget folder, something you set up in the previous section.
3. Ctrl+SHIFT+P and run `Tasks: Manage Automatic Tasks in Folder` and choose `Allow Automatic Tasks in folder` and restart VS Code.
4. Launch `Windows PowerShell` as administrator and execute `Set-ExecutionPolicy RemoteSigned` to allow Visual Studio Code to execute the TypeScript Compiler on launch.

Now any time you launch `Code` in this folder it should automatically run the `TypeScript Compiler` in watch mode, meaning it will build your files every time a change is applied, including editing the config.


Fill in values in the files listed below, some are API keys and IDs you will need to acquire, see details about that in the next sections.

  1. `_configs/config.php`
  2. `src/_configs/config.ts`
  3. `src/_data/!keys.ts`


[Tools]:prerequisites#tools
[nodejs]: https://nodejs.org/
[vsc]: https://code.visualstudio.com/
[xampp]: https://www.apachefriends.org/index.html
[powershell]: https://github.com/PowerShell/PowerShell