### Table of contents

1. [What is PoGo-UWP?](https://github.com/ST-Apps/PoGo-UWP/wiki#what-is-pogo-uwp)
1. [Why PoGo-UWP?](https://github.com/ST-Apps/PoGo-UWP/wiki#why-pogo-uwp)
1. [Current features](https://github.com/ST-Apps/PoGo-UWP/wiki#current-features)
1. [Todo](https://github.com/ST-Apps/PoGo-UWP/wiki#todo)
1. [Known issues](https://github.com/ST-Apps/PoGo-UWP/wiki#known-issues)
1. [What do I need](https://github.com/ST-Apps/PoGo-UWP/wiki#what-do-i-need)
1. [Instructions (beginner)](https://github.com/ST-Apps/PoGo-UWP/wiki#instructions-beginner)
1. [Instructions (expert)](https://github.com/ST-Apps/PoGo-UWP/wiki#instructions-expert)
1. [FAQ](https://github.com/ST-Apps/PoGo-UWP/wiki#faq)
1. [Credits](https://github.com/ST-Apps/PoGo-UWP/wiki#credits)

# What is PoGo-UWP?

PoGo-UWP is an UWP (_Universal Windows Platform_) client for [Niantic's Pokemon™ Go](http://pokemongo.nianticlabs.com/it/) Android/iOS game. Being a client, this means that it gives you the ability to play in the same game-world as your friends that are playing with an Android or iOS device.

# Why PoGo-UWP?

* Because learning new things is always cool
* Because it could be done
* Because Windows Mobile users should have the same chances to play as users of the other platforms
* Because Microsoft rejected my job application saying that I wasn't showing enough "passion", and this proves them wrong

# Current features

* Login with [Pokemon™ Trainer Club](https://www.pokemon.com/us/pokemon-trainer-club/) accounts
* Similar UI as the Android/iOS version but 2D only
* Use the map to see both Pokemons and PokeStops near your location
* **Catch Pokemons**
* **Visit PokeStops and get new items**

# Todo

* Move to [POGOLib](https://github.com/AeonLucid/POGOLib)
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

# What do I need

* Images for missing buttons (inventory, Pokedex™ and other things)
* Strings (item names, descriptions)
* Park/Desert backgrounds

# Instructions (beginner)

* Create a [Pokemon™ Trainer Club](https://www.pokemon.com/us/pokemon-trainer-club/) account
* **Login on the Android/iOS app to choose your starter** (you can use [Bluestacks](http://www.bluestacks.com))
* Logout from the official app
* Enable Sideloading on your device ([instructions here](https://msdn.microsoft.com/en-us/windows/uwp/get-started/enable-your-device-for-development))
* Download this appx file (**coming soon**)
* Copy it on your phone and launch it using a file manager
* Launch the app on your device
* Login
* Have fun

# Instructions (expert)

* Create a [Pokemon™ Trainer Club](https://www.pokemon.com/us/pokemon-trainer-club/) account
* **Login on the Android/iOS app to choose your starter** (you can use [Bluestacks](http://www.bluestacks.com))
* Logout from the official app
* Enable Developer mode on your device ([instructions here](https://msdn.microsoft.com/en-us/windows/uwp/get-started/enable-your-device-for-development))
* Clone this repo OR download it as a zip file
* Open the solution using *Visual Studio 2015*
* Create *PokemonGo_UWP.Utils.ApplicationKeys* class and add your *MapServiceToken* and, optionally, *HockeyAppToken* strings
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

# Credits

This client is based on [Pokemon-Go-Rocket-API](https://github.com/Maufeat/Pokemon-Go-Rocket-API), using assets from [Pokemon-GO-App-Assets-and-Images](https://github.com/Superviral/Pokemon-GO-App-Assets-and-Images)

