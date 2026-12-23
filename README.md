Music visualizer that runs in your browser. Use audio from a shared application, audio file, or microphone and the visualizer reacts to a detected tempo/beat.


## Running it

Download an open the HTML file in a browser with WebGL. You will need an internet connection, because Vue, D3, and Three.js load from a CDN.

To serve the folder locally:

```sh
python3 -m http.server 8000
```

Then go to `http://localhost:8000` and open the file.

## Choosing a sound source

| Source | How it works |
| --- | --- |
| **Tab audio**  | Share an application tab and tick "Share tab audio". |
| **Audio file** | Pick a file, or drop one on the page. The whole file is analyzed to find the tempo. |
| **Microphone** | Listens to the room. The tempo appears after about 8 seconds. |


## Controls

- **Select**: choose a visualizer
- **Edit**: change palettes and sliders, or turn on "Reduce flashing"
- **Shuffle**: open the shuffle panel. Shuffle runs only while this panel is open
- **Fullscreen**: enter or leave full screen
- **½ and 2×**: correct the tempo if it was detected at double or half speed


### Shuffle modes

- **Timed** changes the visual every set number of seconds (20 by default).
- **BPM Change** changes it when a new song seems to have started: the tempo has moved by at least 15 BPM and held for about 5 seconds. It waits at least 20 seconds between changes. This mode is for microphone and tab audio, and doesn't switch during an analyzed audio file.

### Saved settings

Your last visual, Edit settings, palettes, and shuffle options are saved in the browser's `localStorage`. Clearing the site's data resets them.

## Adding a visual

Add an entry to the end of the `VISUALS` list:

```js
{
    name: "My Visual",
    code: `
        float d = length(uv);                       // distance from the center
        float rings = sin(d * 30. - time * 2.);     // rings that move outward
        vec3 c = palette(d + time * .02) * ramp(0., 1., rings);
        c *= .4 + band(1.);                         // brighter when the bass hits
        return c;`
}
```

Reload, and it appears in the Select menu with every Edit setting already working. To include it in Shuffle, add its name to `SHUFFLE_LIST`.

The code is GLSL. It runs once per pixel and returns that pixel's color. Write decimals with a dot (`2.`, not `2`). If it doesn't compile, the app names the visual and the browser console shows the line number.

The most useful values and helpers:

| Name | Meaning |
| --- | --- |
| `uv` | Pixel position. (0,0) is the center, and y runs from -0.5 to 0.5 |
| `time` | Moves forward with the music, faster at higher tempos |
| `beatTime` | Moves forward mainly on beats |
| `beat` | Pulse from 0 to 1, where 1 is on the beat |
| `band(0.)` to `band(7.)` | Loudness of 8 frequency ranges, bass to treble |
| `volume`, `energy` | Loudness now, and averaged over a few seconds |
| `flashing` | 1, or 0 when "Reduce flashing" is on. Multiply sudden changes by it |
| `palette(x)` | Color from the chosen palette |

The comment at the top of the script lists the rest and helpers.

## Adding a palette or slider

**Palette:** add a line to `PALETTES` with 2 to 8 colors:

```js
{ name: "My Palette", colors: ["#ff0000", "#0000ff"] }
```

**Slider:** add a line to `CONTROLS`, then read it as `set.<id>` in the app. To use it in shaders too, add it to the uniforms in `SHADER_START`, to `U`, and to the list of ids near the end of `loop()`.

## How it works

On each frame, `loop()`:

1. Measures the loudness of each frequency range and the position in the beat.
2. Passes those numbers and the Edit settings to the shaders.
3. Draws the current visual, or a blend of two during a crossfade.

Tempo detection looks for sudden rises in loudness and finds the spacing at which they repeat, between 70 and 190 BPM. If drawing is too slow, the app lowers the resolution automatically.

## Built with

- [Vue 3](https://vuejs.org/) for the interface
- [D3](https://d3js.org/) for the round spectrum meter
- [Three.js](https://threejs.org/) for running the shaders
- Web Audio API for sound analysis