### Table of contents

1. [How i can help?](https://github.com/ST-Apps/PoGo-UWP/wiki/Dev#how-i-can-help?)
2. [Where is ApplicationKeys.cs?](https://github.com/ST-Apps/PoGo-UWP/wiki/Dev#where-is-applicationKeys.cs?)

# How i can help?

First of all you have to join the [Skype Chat](https://join.skype.com/hOeCHq2oEyhA). You can help us with push new lines of code, improve our UI or help with translations. This application is developed by the community for the community. Any suggestion is welcome, but always respecting the opinions of others. Remeber: there is no me, you or other, but only us.

# Where is ApplicationKeys.cs?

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
