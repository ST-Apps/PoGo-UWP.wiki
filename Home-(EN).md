### Table of contents

1. [What is PoGo-UWP?](https://github.com/ST-Apps/PoGo-UWP/wiki/Home-(EN)#what-is-pogo-uwp)
1. [Why PoGo-UWP?](https://github.com/ST-Apps/PoGo-UWP/wiki/Home-(EN)#why-pogo-uwp)
1. [Todo](https://github.com/ST-Apps/PoGo-UWP/wiki/Home-(EN)#todo)
1. [Known issues](https://github.com/ST-Apps/PoGo-UWP/wiki/Home-(EN)#known-issues)
1. [How to help](https://github.com/ST-Apps/PoGo-UWP/wiki/Home-(EN)#how-to-help)
1. [Instructions (beginner)](https://github.com/ST-Apps/PoGo-UWP/wiki/Home-(EN)#instructions-beginner)
1. [Support my work](https://github.com/ST-Apps/PoGo-UWP/wiki/Home-(EN)#support-my-work)
1. [Instructions (expert)](https://github.com/ST-Apps/PoGo-UWP/wiki/Home-(EN)#instructions-expert)
1. [FAQ](https://github.com/ST-Apps/PoGo-UWP/wiki/Home-(EN)#faq)
1. [Legal](https://github.com/ST-Apps/PoGo-UWP/wiki/Home-(EN)#legal)
1. [Credits](https://github.com/ST-Apps/PoGo-UWP/wiki/Home-(EN)#credits)

# What is PoGo-UWP?

PoGo-UWP is an UWP (_Universal Windows Platform_) client for [Niantic's Pokemon™ Go](http://pokemongo.nianticlabs.com/) Android/iOS game. Being a client, this means that it gives you the ability to play in the same game-world as your friends that are playing with an Android or iOS device.

# Why PoGo-UWP?

* Because learning new things is always cool
* Because it could be done
* Because Microsoft rejected my job application saying that I wasn't showing enough "passion", and this proves them wrong :)

# Todo

Check [milestones](https://github.com/ST-Apps/PoGo-UWP/milestones) to see what are we working on!

# Known issues

Check [issues](https://github.com/ST-Apps/PoGo-UWP/issues) to see what are the known issues!

# How to help

If you want to provide feedback and/or report a bug, please use [Github Issues](https://github.com/ST-Apps/PoGo-UWP/issues) (you'll need a free GitHub account). To make things easier, please search for opened issues before starting a new one so that we avoid useless duplicates.

**Every kind of help is appreciated, feel free to submit a pull request if you feel that you can improve my code or add new features!**

# Instructions (beginner)

**[Video Instructions](https://www.youtube.com/watch?v=9SjUPlOYd_0&feature=youtu.be)** (thanks to [tofylion](https://github.com/tofylion))

* Create a [Pokemon™ Trainer Club](https://www.pokemon.com/us/pokemon-trainer-club/) account
* **Login on the Android/iOS app to choose your starter** (you can use [Bluestacks](http://www.bluestacks.com))
* Logout from the official app
* Change your storage settings from SD card to phone storage (**thanks to [nr23730](https://github.com/nr23730)**)
* Enable [Device Portal](https://msdn.microsoft.com/en-us/windows/uwp/debug-test-perf/device-portal-mobile)
* Navigate to APPS page on Device Portal
* Choose *PokemonGo-UWP_version.appx* under "Install App"
* Click on "Add Dependency" twice and add the files that are inside Dependencies folder
* Click on "Go" under "Deploy" and wait until "Done!" is shown
* Launch the app on your device
* Login
* Have fun

# Support my work

The goal of this project is to learn and experiment, but if you want to support my work please do one of the following:

* Download my free beta app [One Auth](https://www.microsoft.com/en-us/store/apps/one-auth/9nblggh4nhtl)
* Donate using PayPal: [![Donate](https://www.paypalobjects.com/en_US/i/btn/btn_donate_LG.gif)](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=CZB2MWEN2JZAN)

# Instructions (expert)

Check [Dev Wiki](https://github.com/ST-Apps/PoGo-UWP/wiki/Dev)

# FAQ

> Will this work on Windows Phone 8.1?

No. But everyone's free to port my code to WP8.1 if he wishes.

> Does the game support AR & 3D?

No, for both of them. I'm just a single dev, I'm not Niantic.

> Can I play with the same account that I'm using on my Android/iOS device?

Yes.

> Will it run on low-end devices?

It should, but I couldn't test it. It works with the 512MB-ram emulator, so I'm quite confident that it should be ok on real devices too.

> Device portal returns error 0x80073cf6

Change storage settings from SD card to phone storage. More infos [here](https://github.com/ST-Apps/PoGo-UWP/issues/11)

If you already had the app installed, probably a reboot is required (reported by [f1516904](https://github.com/f1516904))

# Legal

This code is in no way affiliated with, authorized, maintained, sponsored or endorsed by Niantic, The Pokémon Company, Nintendo or any of its affiliates or subsidiaries. This is an independent and unofficial API for educational use ONLY. Use at your own risk.

# Credits

This client is based on [Pokemon-Go-Rocket-API](https://github.com/DetectiveSquirrel/Pokemon-Go-Rocket-API), using assets from [Pokemon-GO-App-Assets-and-Images](https://github.com/Superviral/Pokemon-GO-App-Assets-and-Images).

