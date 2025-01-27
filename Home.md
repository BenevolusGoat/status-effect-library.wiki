Welcome to the StatusEffectLibrary wiki!
***
## Setting up

Setting up the library is simple. If you look at the main code of this repository, you'll see a main.lua that should work as intended. Just to put it within steps though:
1. First, [download the latest release, found here.](https://github.com/BenevolusGoat/status-effect-library/releases/) (Doesn't exist yet!)
2. Place the file anywhere in your mod. I recommend putting it in a neatly organized place, such as in a folder named "utility" that's within a greater "scripts" folder.
3. In your `main.lua` file, `include` the file. StatusEffectLibrary is a global, so you can access it at any time with "StatusEffectLibrary".
4. Within the status_effect_library.lua file, change out the "SELExample" variable with a global for your mod. If you don't have a global, it's merely used as a name identifier, and you can go to line 43 to change the string to "YourModNameHere's Status Effect Library".

***
## Tutorials

* [Home](https://github.com/BenevolusGoat/status-effect-library/wiki)
* [Classes & Enums](https://github.com/BenevolusGoat/status-effect-library/wiki/Classes-Enum-reference)
* [Registering & Adding Statuses](https://github.com/BenevolusGoat/status-effect-library/wiki/Registering-&-Adding-Status-Effects)
* [Functions](https://github.com/BenevolusGoat/status-effect-library/wiki/Functions)
* [Callbacks](https://github.com/BenevolusGoat/status-effect-library/wiki/Callbacks)