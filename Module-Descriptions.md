This page is intended to describe modules found in Content-Side of Space Station 14

* ### Content.Shared
    * All code that is available both on server and client.
    * Mostly middle-management code. Managers, factories, events, and shared classes.

* ### Content.Client
    * Client-specific code such as rendering, UI, input (Content.Client/Input/ has actions for client, for example), rendering Chat messages on client, etc.

* ### Content.Server
    * Server-specific code like admin handling, player and NPC management (Content.Server/Mobs; AI for NPCS are described in Content.Server/AI/), maps and map entities found on specific server (check Content.Server/GameObjects/Components/), etc.

For example, Construction is present in all these three modules.

* ### Content.Benchmark
    * Used to show how robust the server and client are. The challenges include: spawning a lot of items and testing of color interpolation

* ### Content.UnitTesting
    * Automated unit tests that verify whether certain sections of the code are working as intended. These are ran automatically on both Travis and AppVeyor, and if any fail your PR will light up red. Only highly pedantic people and perfectionists use these.
    * To run the unit tests, there's either a button somewhere in Visual Studio, or you can run `$ tools/NUnit.ConsoleRunner.3.8.0/tools/nunit3-console.exe bin/UnitTesting/UnitTesting.dll`.
