A color in Tvision2 is represented using the `TvColor` type from namespace `Tvision2.Core.Colors`. A TvColor is basically an integer (`Int32`), and is an immutable type.

## Color modes

Tvision2 can run in **four different color modes**. At the application startup the color mode for the application is chooseb based on your configuration code, the OS capabilities and the hardware. Once selected, the color mode can't be changed. Available color modes are:

* NoColors: No color support detected. This can only happen in Linux.
* Basic: Only the standard ANSI 8 colors are available. This is the only available mode in Windows 8.1 and previous, and the default mode in Windows 10. In Linux this mode do not exist.
* Palettized: Only a palette of N colors is available. The value of N depends on the terminal capabilities. This is the default mode in Linux. Note that you can end up with a palette with only the 8 ANSI colors and in this case is equivalent that using the Basic mode.
* Direct: Full color is available. This mode is available in some Linux terminals and in Windows 10.

## Palettes

Regardless the color mode used by your application you will have always a palette object available. A Palette is, basically, a translator between "palettized colors" and RGB colors.

A palette can be "freezed" (property `IsFreezed` equals `true`) which means you can't change any palette colors. A palette can also "be full" (property `IsFull` equals `true`) meaning that you can't add any new value to it (property `MaxColors` gives you the max colors the palette can have).

To use a palette color, you must know the color index, and then create a `TvColor` using the `FromPaletteIndex` static method. I. e. if you want to create the color that has the index 100 of the palette you can use:

```
var myColor = TvColor.FromPaletteIndex(100);
```

Which color is it (a red, a blue a gray,...) depends on the palette.

The first seven colors (indexes 0..6) are considered the "ANSI Standards" and you can refer to them using the static values of `TvColor` like `TvColor.Black` or `TvColor.Red`. But, don't assume that `TvColor.Red` is really a red. It should be in most terminals but is not mandatory.

### Keeping palettes syncrhonized with real terminal colors

A Palette is just a set of data that Tvision2 mantains. Now, note a very important thing: In Linux **is impossible to know the REAL colors of the REAL palette that your terminal uses**. This is because, the terminal emulator that you are using defines the real colors of the terminal palette. So, for one terminal emulator the color "100" can be a gray, and for another terminal emulator the color "100" can be a green.
You can ask Tvision2 which RGB components have the color "100", but this will return the palette data that Tvision2 owns, not the real terminal color because this can't be known. Note that, usually, if you work ONLY in palettized mode, you should not care about the RGB components of any color, but as Tvision2 allows you to mix palettized and RGB code styles, maybe you want to know it.
Tvision2 allows you to init the palette data with a contents of a file. You can provide your own file, or relate on the (very small) set of files provided by Tvision2. Currently only two files are provided by Tvision2 (one for the xterm256-colors terminal and other for ansi terminal). You can find those files in `src/Tvision2.ConsoleDriver/ColorDefinitions` path.
Some terminals allow redefine the real palette colors. If this is possible, you can "synchronize" the data that Tvision2 has, by changing the real terminal palette in a way that matches the palette used by Tvision2. This syncrhonization is possible only if property `IsFreezed` of the palette equals to `false`.

## RGB mode

Working in palettized mode is the safest way to do cross-platform and performant code. But, Tvision2 also offers support for true color. To create a TvColor for use in true color scenarios, you have to use the `TvColor.FromRGB` method:

```
var someRed=TvColor.FromRGB(200,40,40);
```

You can use RGB colors regardless the ColorMode of your application... but this opens a question. If you are not in Direct color mode (i. e. you are in Basic or Palettized) that means that you only can use the colors of your Palette. So, every RGB color used must be translated to one of the colors of the existing palette. This is done by a `IRgbColortranslator` object. Tvision2 provides some of these translators and you can create your owns. Note that using a translator allows you use RGB colors in non direct mode scenario but this comes with a performance penalty hit.

If you are in Direct mode you can ALSO use palettized colors. This can sound strange, as in Direct mode there is no real palette. But Tvision2 creates a palette for you, that translates every palettized color to their RGB values. Of course, you must initialize this palette with the values you want.

## Where are the "color pairs"?

If you are asking this is because you have a Linux background. In ncurses (the de-facto standard for programming the terminal in Linux) you never set the foreground or background color of every character separately: ncurses works in color pairs, which are indexed entries of (foreground, background) pairs. This model is a reminiscence of the ancient times when some terminals were "HP-like" and worked that way. Current terminals do not use this concept, but ncurses API is built around it.
In Tvision2 you set individually the foreground and background color of every character. When under Linux, if using ncurses (which, by the way, is the default Tvision2 uses in Linux), Tvision2 translates every pair (foreground, background) to their equivalent color pair in ncurses.

The reason for not using the "color pair" model was the direct color support. The "color pair" model works well in palettized modes (when you know you have a maximum of N*N color pairs (being N the maximum colors of the palette)) but do not scale for direct RGB color mode. 