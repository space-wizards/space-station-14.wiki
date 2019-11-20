# Getting set up

First you're gonna need some software:

* [Git](https://git-scm.com/) or one of the [many](https://www.sourcetreeapp.com/) [third-party](http://www.syntevo.com/smartgit/) [UIs](https://desktop.github.com/) that make it easier to use.
* [Python 3.5 or higher](https://www.python.org/). Make sure to install it into your PATH on Windows.
* If you are on Linux or macOS, [Mono](http://www.mono-project.com/) **x64**.
* A way to compile the code, your options are (all free):
  * [Visual Studio 2019 **Community**](https://www.visualstudio.com/) on Windows. For a minimal install (Jesus it's large) you're gonna want the C# compiler, C# support, NuGet package manager, MSBuild and uuuh .NET 4.7.2 targeting components.
  * [Visual Studio for Mac](https://docs.microsoft.com/en-us/visualstudio/mac/) on macOS.
  * [MonoDevelop](http://www.monodevelop.com/) on Linux
  * Or if your hard drive is full or whatever, you can probably use Mono's command line compiler directly, but you'll have to be a bit tech savvy.

The only (sane) way to download the repo is through Git. **Even if you already know Git, read the section about submodule setup. Seriously.**

If you want to contribute to this project then you need your workspace to begin with. Fork this project by hitting "Fork" button in a upper right corner. After that webpage will transfer you to page of your fork. If you chose to install a UI instead for Git directly you're on your own mostly, but search for some way to download or clone repos that takes in a URL. The URL can be shown by clicking "Clone or Download" button on your fork page. URL looks like this: `https://github.com/<your username>/space-station-14-content.git`

If you're using git without GUI, you're gonna use the terminal. It's damn easy. If you're on Windows it probably installed a program "Git Bash". If you're on a Mac just use the built in "Terminal" app and if you're on Linux... lad. Go into a nice directory to contain the project (like `~/Documents/Projects`) and run:

```
git clone https://github.com/<your username>/space-station-14-content.git
```

**Not done yet though!**

### Submodule setup

We have an automatic submodule updater so you don't have to worry about running `git submodule update --init --recursive` all the damn time. If you *do* want to modify the engine directly however, or you want to update the submodule manually (the auto updating can be a pain), make a file called `DISABLE_SUBMODULE_AUTOUPDATE` inside the `BuildChecker/` directory.

Run `RUN_THIS.py` inside the repo with Python. Preferably from a terminal too. This should take a few seconds so if it instantly stops you probably aren't using Python 3.5+ or something.

And with that you're done on getting the code!

# Building & Running

Now you can get on to compiling the client and server! Use your flavor of IDE to open the solution file `SpaceStation14.sln` and hit build somewhere. **Make sure you are compiling for x64, or the game won't run. I'm not kidding when I say that there's no way to override the default.**

The client and server are independent projects, but both should be able to be ran directly with a big button somewhere in your IDE. In Visual Studio 2019, you can run both the server and client by right clicking the solution, then selecting `Set StartUp Projects...`. Once the menu pops up, then select `Multiple startup projects:` and set the action for `Robust.Client` and `Robust.Server` to `Start`. Once you apply the changes, just hit the big `Start` button with a green arrow next to it.

On Mac or Linux run `RobustToolbox/bin/Client` and `RobustToolbox/bin/Server` with `mono` from a terminal.

# .NET Core 3

This is for building and running with .NET Core 3 instead of Mono.

1. Make sure to install the .NET Core 3 SDK
2. Make a file called RobustToolbox/MSBuild/Robust.Custom.targets and put the following in it:

```
<Project xmlns="http://schemas.microsoft.com/developer/msbuild/2003" ToolsVersion="12.0">
  <PropertyGroup>
    <UseNetCore>true</UseNetCore>
  </PropertyGroup>
</Project>
```

# Contributing to Development

* [Join us on Discord](https://discord.gg/t2jac3p) or join `irc.rizon.net#spacebus`. 
* Talk to current developers in Discord/IRC.
* Check out the [Project Board](https://github.com/space-wizards/space-station-14/projects) for current work and issues.
* Check [Module Descriptions](https://github.com/space-wizards/space-station-14/wiki/Module-Descriptions) to get an idea of what each module does.
* Reading through [Terms and Acronyms](https://github.com/space-wizards/space-station-14/wiki/Terms-and-Acronyms) will likely help you understand what is happening.