### Table of Contents

1. [How can I help?](https://github.com/ST-Apps/PoGo-UWP/wiki/Dev#how-can-i-help)
2. [Where is ApplicationKeys?](https://github.com/ST-Apps/PoGo-UWP/wiki/Dev#where-is-applicationkeys)
3. [PoGo Common Errors](https://github.com/ST-Apps/PoGo-UWP/wiki/Dev#pogo-common-errors)

# How can I help?

First of all, we recommend you join one of our group chats - [Discord](https://discord.gg/4GMbEWH), [Telegram](https://telegram.me/joinchat/B7KoEj6EIKEhFKamP44tHQ) or [Skype](https://join.skype.com/hOeCHq2oEyhA). We also have a [subreddit](https://www.reddit.com/r/PoGoUWP/). This means you can join the discussion, and help us to push new lines of code, improve our UI or translate the app. This application is developed by the community for the community. Any suggestion is welcome, but please remember to always respect the opinions of others. Remember, there is no me, you or other, but only us - we are a team!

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
    }
}
```
**Update**: We are thinking to move to another map service for the next version. So, update your ApplicationKeys.cs 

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
        public static string MapBoxTokens = null;
        public static string MapBoxStylesLight = null;
        public static string MapBoxStylesDark = null;
    }
}
```

# PoGo Common Errors

**I can no longer compile the PokemonGoAPI project**

```C#
The type or namespace 'Cryptography' does not exist in the namespace 'System.Security' (are you missing an assembly reference?) -> PokemonGoAPI -> GoogleLogin.cs
The type or namespace 'Cryptography' does not exist in the namespace 'System.Security' (are you missing an assembly reference?) -> PokemonGoAPI -> GSPOAuthSharp.cs
The type or namespace name 'RSAParameters' could not be found (are you missing a using directive or an assembly reference?)
```

If you right-click on PokemonGoAPI in the Solution Explorer (not PokemonGo-UWP), go to Add -> Reference, and click Browse, you can navigate to the DLL. The DLL can be found in "C:\Program Files (x86)\Reference Assemblies\Microsoft\Framework.NETFramework\{version}\System.Security.dll", replacing {version} with the latest version of the .NET Framework you have in that folder. Click 'Add', make sure the DLL is ticked, and click OK. You may have to rebuild the project.

If you are having other issues relating to types, namespaces or other things not existing, we recommend cleaning and building the project, which will help load in the references for the project to work.

**I can no longer compile the PokemonGoAPI project**

Select a random file in the API project (doesn't matter what).Then go to Project > Properties > Build > Safe Code and check Allow unsafe code.
