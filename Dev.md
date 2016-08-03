### Table of contents

1. [How i can help?](https://github.com/ST-Apps/PoGo-UWP/wiki/Dev#how-i-can-help)
2. [Where is ApplicationKeys?](https://github.com/ST-Apps/PoGo-UWP/wiki/Dev#where-is-applicationkeys)
3. [PokemonGoAPI common errors](https://github.com/ST-Apps/PoGo-UWP/wiki/Dev#pokemongoapi-common-errors)

# How i can help?

First of all you have to join the [Discord](https://discord.gg/4GMbEWH). You can help us with push new lines of code, improve our UI or help with translations. This application is developed by the community for the community. Any suggestion is welcome, but always respecting the opinions of others. Remeber: there is no me, you or other, but only us.

# Where is ApplicationKeys?

There is no ApplicationKeys.cs inside the project. You have to create it. First of all you have to get your Bing Map Key from here: https://www.bingmapsportal.com . After copy this line of code and insert your API key.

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

# PokemonGoAPI common errors

**I can no longer compile the PokemonGoAPI project**

```C#
The type or namespace 'Cryptography' does not exist in the namespace 'System.Security' (are you missing an assembly reference?) -> PokemonGoAPI -> GoogleLogin.cs
The type or namespace 'Cryptography' does not exist in the namespace 'System.Security' (are you missing an assembly reference?) -> PokemonGoAPI -> GSPOAuthSharp.cs
The type or namespace name 'RSAParameters' could not be found (are you missing a using directive or an assembly reference?)
```

If you right-click on PokemonGoAPI in the Solution Explorer (not PokemonGo-UWP), go to Add -> Reference, and click Browse, you can navigate to the DLL. I found the one I used in "C:\Program Files (x86)\Reference Assemblies\Microsoft\Framework.NETFramework\v4.6.1\System.Security.dll", although you might not have the "v4.6.1" version, so just choose the latest one you have. Click add, make sure the DLL is ticked, and click OK. You might have to rebuild the project.