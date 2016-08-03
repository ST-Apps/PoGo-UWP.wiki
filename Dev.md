### Table of contents

1. [How i can help?](https://github.com/ST-Apps/PoGo-UWP/wiki#how-i-can-help?)
2. [Where is ApplicationKeys.cs](https://github.com/ST-Apps/PoGo-UWP/wiki#how-i-can-help?)

# How i can help?

First of all you have to join the [Skype Chat](https://join.skype.com/hOeCHq2oEyhA). You can help us with push new lines of code, improve our UI or help with translations. This application is developed by the community for the community. Any suggestion is welcome, but always respecting the opinions of others. Remeber: there is no me, you or other, but only us.

# Where is ApplicationKeys.cs?

There is no ApplicationKeys.cs inside the project. You have to create it. First of all you hgave to get your Bing Mapp Key from here: https://www.bingmapsportal.com . After copy this line of code and insert your API key.

`using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

> using System;
> using System.Collections.Generic;
> using System.Linq;
> using System.Text;
> using System.Threading.Tasks;
> 
> namespace PokemonGo_UWP.Utils
> {
>     public static class ApplicationKeys
>     {
>         public static string MapServiceToken = "{BING_MAP_API_KEY}";
>         public static string HockeyAppToken = null;
>     }
> }
