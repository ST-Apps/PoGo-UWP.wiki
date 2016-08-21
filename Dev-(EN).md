# Menu

1. [How can I help?](https://github.com/ST-Apps/PoGo-UWP/wiki/Dev#how-can-i-help)
2. [Where is ApplicationKeys?](https://github.com/ST-Apps/PoGo-UWP/wiki/Dev#where-is-applicationkeys)
3. [PoGo Common Errors](https://github.com/ST-Apps/PoGo-UWP/wiki/Dev#pogo-common-errors)

# How can I help?

First of all, we recommend you join one of our group chats - [Discord](https://discordapp.com/invite/4GMbEWH), [Telegram](https://telegram.me/joinchat/B7KoEj6EIKEhFKamP44tHQ) or [Skype](https://join.skype.com/hOeCHq2oEyhA). We also have a [SubReddit](https://www.reddit.com/r/PoGoUWP/). This means you can join the discussion, and help us to push new lines of code, improve our UI or translate the app. This application is developed by the community for the community. Any suggestion is welcome, but please remember to always respect the opinions of others. Remember, there is no me, you or other, but only us - we are a team!

# Where is ApplicationKeys?

There is no ApplicationKeys.cs inside the project - you must create it. If you require a Bing Maps API key, register for one at https://www.bingmapsportal.com. After you have obtained the key, copy this class into the project and insert your API key in the place of {Bing Map API key}. You do not require a HockeyApp token.

```C#
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace PokemonGo_UWP.Utils
{
    public static class ApplicationKeys
    {
        public static string MapServiceToken = "{Bing Map API key}";
        public static string HockeyAppToken = null;
        public static string[] MapBoxTokens = {};
        public static string[] MapBoxStylesLight = {};
        public static string[] MapBoxStylesDark = {};
    }
}
```

#PoGo Common Errors

**I have some problems with safe code**

Select a random file in the API project (doesn't matter what).Then go to Project > Properties > Build > Safe Code and check Allow unsafe code.

#Other informations

If you think there are common mistakes that need to be added, write in this issue.