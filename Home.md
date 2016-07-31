### Table of contents

1. [What is PoGo-UWP?](https://github.com/ST-Apps/PoGo-UWP/wiki#what-is-pogo-uwp)
1. [Why PoGo-UWP?](https://github.com/ST-Apps/PoGo-UWP/wiki#why-pogo-uwp)
1. [Current features](https://github.com/ST-Apps/PoGo-UWP/wiki#current-features)
1. [Todo](https://github.com/ST-Apps/PoGo-UWP/wiki#todo)
1. [Known issues](https://github.com/ST-Apps/PoGo-UWP/wiki#known-issues)
1. [What do I need](https://github.com/ST-Apps/PoGo-UWP/wiki#what-do-i-need)
1. [How to help](https://github.com/ST-Apps/PoGo-UWP/wiki#how-to-help)
1. [Support my work](https://github.com/ST-Apps/PoGo-UWP/wiki#support-my-work)
1. [Instructions (beginner)](https://github.com/ST-Apps/PoGo-UWP/wiki#instructions-beginner)
1. [Instructions (expert)](https://github.com/ST-Apps/PoGo-UWP/wiki#instructions-expert)
1. [FAQ](https://github.com/ST-Apps/PoGo-UWP/wiki#faq)
1. [Legal](https://github.com/ST-Apps/PoGo-UWP/wiki#legal)
1. [Credits](https://github.com/ST-Apps/PoGo-UWP/wiki#credits)

# What is PoGo-UWP?

PoGo-UWP is an UWP (_Universal Windows Platform_) client for [Niantic's Pokemon™ Go](http://pokemongo.nianticlabs.com/) Android/iOS game. Being a client, this means that it gives you the ability to play in the same game-world as your friends that are playing with an Android or iOS device.

# Why PoGo-UWP?

* Because learning new things is always cool
* Because it could be done
* Because Microsoft rejected my job application saying that I wasn't showing enough "passion", and this proves them wrong :)

# Current features

* Login with [Pokemon™ Trainer Club](https://www.pokemon.com/us/pokemon-trainer-club/) accounts
* Similar UI as the Android/iOS version but 2D only
* Use the map to see both Pokemons and PokeStops near your location
* **Catch Pokemons**
* **Visit PokeStops and get new items**

# Todo

* Move to [POGOLib](https://github.com/AeonLucid/POGOLib) OR to the previous [Rocket-API](https://github.com/FeroxRev/Pokemon-Go-Rocket-API) based on which repo gets updated the most
* Improve layout/UI/animations
* Fix crashes
* Add Google Login support
* Make better code
* Add eggs support
* Add Pokedex and inventory management
* Add gyms support

# Known issues

* Random crashes when tapping/panning map after catching a Pokemon™ or after visiting a PokeStop
* Map elements are shown on wrong position if you zoom out too much
* Menus and text don't scale with screen size
* Suspension is a mess for some reasons
* ***Error: NUTC3054:The generic parameters are too complex. This may be an indication of infinite generic expansion which is not currently supported while loading type 'C5.KeyValuePair`2<C5.KeyValuePair`2<C5.KeyValuePair`2<C5.KeyValuePair`2<C5.KeyValuePair`2<C5.KeyValuePair`2<C5.KeyValuePair`2<C5.KeyValuePair`2<C5.KeyValuePair`2<C5.KeyValuePair`2<C5.KeyValuePair`2<C5.KeyValuePair`2<C5.KeyValuePair`2<System.__Canon, System.__Canon>, System.Int32>, System.Int32>, System.Int32>, System.Int32>, System.Int32>, System.Int32>, System.Int32>, System.Int32>, System.Int32>, System.Int32>, System.Int32>, System.Int32>'. while computing compilation roots.* when buidling with Release configuration**
* Typos, errors and other things because I'm not a native English speaker
* ~~**App may become unstable after some unexpected responses from server as they changed something recently ([source](https://www.reddit.com/r/pokemongodev/comments/4v4akf/did_niantic_do_something_to_their_public_apis/))**~~

# What do I need

* Images for missing buttons (inventory, Pokedex™ and other things)
* Strings (item names, descriptions)
* Park/Desert backgrounds

# How to help

If you want to provide feedback and/or report a bug, please use [Github Issues](https://github.com/ST-Apps/PoGo-UWP/issues) (you'll need a free GitHub account). To make things easier, please search for opened issues before starting a new one so that we avoid useless duplicates.

**Every kind of help is appreciated, feel free to submit a pull request if you feel that you can improve my code or add new features!**

# Instructions (beginner)

* Create a [Pokemon™ Trainer Club](https://www.pokemon.com/us/pokemon-trainer-club/) account
* **Login on the Android/iOS app to choose your starter** (you can use [Bluestacks](http://www.bluestacks.com))
* Logout from the official app
* Download the following files and place them in the same folder: [1](https://github.com/ST-Apps/PoGo-UWP/blob/master/PokemonGo-UWP/AppPackages/PokemonGo-UWP_1.0.3.0_ARM_Debug_Test/PokemonGo-UWP_1.0.3.0_ARM_Debug.appx?raw=true) - [2](https://github.com/ST-Apps/PoGo-UWP/blob/master/PokemonGo-UWP/AppPackages/PokemonGo-UWP_1.0.3.0_ARM_Debug_Test/Dependencies/ARM/Microsoft.NET.CoreRuntime.1.0.appx?raw=true) - [3](https://github.com/ST-Apps/PoGo-UWP/blob/master/PokemonGo-UWP/AppPackages/PokemonGo-UWP_1.0.3.0_ARM_Debug_Test/Dependencies/ARM/Microsoft.VCLibs.ARM.Debug.14.00.appx?raw=true)
* Enable [Device Portal](https://msdn.microsoft.com/en-us/windows/uwp/debug-test-perf/device-portal-mobile)
* Navigate to APPS page on Device Portal
* Choose file #1 under "Install App"
* Click on "Add Dependency" twice and add both file #2 and #3
* Click on "Go" under "Deploy" and wait until "Done!" is shown
* Launch the app on your device
* Login
* Have fun

# Support my work

The goal of this project is to learn and experiment, but if you want to support my work please do one of the following:

* Download my free beta app [One Auth](https://www.microsoft.com/en-us/store/apps/one-auth/9nblggh4nhtl)
* Donate using PayPal: [![Donate](https://www.paypalobjects.com/en_US/i/btn/btn_donate_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=CZB2MWEN2JZAN)
* Donate using BitCoin: [14RPn1KcK1fvCvhDcuyUmUoeLymHiBAY21](bitcoin:14RPn1KcK1fvCvhDcuyUmUoeLymHiBAY21)

![14RPn1KcK1fvCvhDcuyUmUoeLymHiBAY21](http://i.imgur.com/VYCOjU4.png)

# Instructions (expert)

* Create a [Pokemon™ Trainer Club](https://www.pokemon.com/us/pokemon-trainer-club/) account
* **Login on the Android/iOS app to choose your starter** (you can use [Bluestacks](http://www.bluestacks.com))
* Logout from the official app
* Enable Developer mode on your device ([instructions here](https://msdn.microsoft.com/en-us/windows/uwp/get-started/enable-your-device-for-development))
* Clone this repo OR download it as a zip file
* Open the solution using *Visual Studio 2015*
* Create *PokemonGo_UWP.Utils.ApplicationKeys* class and add your *MapServiceToken* and, optionally, *HockeyAppToken* strings (you can leave this one empty if you don't need it)
* Build and deploy
* Login
* Have fun

# FAQ

> Will this work on Windows Phone 8.1?

No. But everyone's free to port my code to WP8.1 if he wishes.

> Does the game support AR & 3D?

No, for both of them. I'm just a single dev, I'm not Niantic.

> Can I play with the same account that I'm using on my Android/iOS device?

Yes.

> Will it run on low-end devices?

It should, but I couldn't test it. It works with the 512MB-ram emulator, so I'm quite confident that it should be ok on real devices too.

# Legal

This code is in no way affiliated with, authorized, maintained, sponsored or endorsed by Niantic, The Pokémon Company, Nintendo or any of its affiliates or subsidiaries. This is an independent and unofficial API for educational use ONLY. Use at your own risk.

# Credits

This client is based on [Pokemon-Go-Rocket-API](https://github.com/DetectiveSquirrel/Pokemon-Go-Rocket-API), using assets from [Pokemon-GO-App-Assets-and-Images](https://github.com/Superviral/Pokemon-GO-App-Assets-and-Images).

