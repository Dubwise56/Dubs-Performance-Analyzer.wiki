### Welcome to the Dubs-Performance-Analyzer wiki!


To open the analyzer click the spyglass icon on the main tabs, or set a keybind in the games keybind settings

![](https://i.imgur.com/8nzh2zA.png)


Patches that fix and optimize are performed when the game loads, patches that log stats are made when each profiling mode is first clicked on.

### Analyzing

Don't rely entirely on the analyzer to show you exactly whats happening, there may be bugs in the logging, some things might be missed, and a lot of it won't make sense unless you really start digging into the code. But in general it can be used to help track down problems, or smooth out your game by giving you hints at what uses the most cpu like certain jobs or ticked things, so that you can then start to filter those things out of your game.

The analyzing is broken up into 3 main sections, Tick, Update and GUI.

Tick is anything in the game that updates on a game tick, which is affected by the game speed setting.

Update is anything that updates once per frame and is not affected by game speed, basically 1 frame

GUI is windows buttons text and so on which can run more than once per frame, but get logged once per frame.

### Optimizations & fixes

Under the tools tab there are several optimizations and fixes for issues in the game, these may help reduce memory and cpu usage and improve frame rates.

### Alerts

To disable specific alerts that are not needed and or consume too much cpu time, open the Alerts tab under Update and control (ctrl) click to toggle alerts on and off, black highlight means its off.

![](https://i.imgur.com/AKXhlX6.png)

### Graph

Select an item in the list to show the graph, the yellow line is the full history of saved times for that profile, spikes = bad. The grey line is the total amount of memory usage over time which can help track garbage production.

![](https://i.imgur.com/FfXousH.png)

### GC

While the analyzer is open this message may appear every few minutes or seconds along with a stutter in the game, this is when the game runs its garbage collection to clean up unused objects in memory, the analyzer simply shows when it happens and how much memory was in use when it did, many things in the game produce garbage from GUI to objects ticking, its up to the developer or modder to reduce the amount of garbage their code produces to help reduce the frequency of garbage collection.

![](https://i.imgur.com/GinXBaW.png)


If you have enjoyed the content i have added to the game over the years please consider showing support

[![Foo](https://i.imgur.com/v2Jk4qf.png)](paypal.me/dubwise56)

[![Foo](https://i.imgur.com/h2zFmKV.png)](https://ko-fi.com/T6T6MYO0)

[![Foo](https://i.imgur.com/5Szqiqo.png)](https://www.patreon.com/dubwise56)