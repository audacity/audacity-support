# Analysis plugins

## Plugin Suites

### Vamp Plugin Pack

A plugin collection for various Vamp Analyzers. The plugins included are all open source software developed and published by various different authors and institutions:

* BBC
* Carl Bussey
* Chris Cannam
* Jamie Bullock
* Marsyas Plugins
* Matthias Mauch
* Paul Brossier
* Queen Mary, University of London
* Simon Dixon and Chris Cannam
* University of Alicante

Download page:

{% embed url="https://www.vamp-plugins.org/pack.html" %}

## Individual Analyzers

### ACX Check

This analyzer was developed as an aid for audiobook producers. It displays a number of useful statistics about the selected audio, and compares them to the specifications published by [ACX](https://www.acx.com/help/acx-audio-submission-requirements/201456300) (an Amazon.com subsidiary).

{% file src="../.gitbook/assets/ACX-Check.ny" %}
Download
{% endfile %}

<details>

<summary>Details</summary>

Author: Steve Daulton

Based on a plugin by Will McCown.

**Displayed Results**

* **Peak leve**l\
  Maximum peak level in the selection
* **RMS level**\
  The RMS level of the selected audio.
* **Noise floo**r\
  The RMS level of the quietest 500 milliseconds in the selection
* **Warnings**: _(These are only displayed when applicable.)_
  * Warning: ACX require 44100 Hz sample rate.
  * Warning: ACX require running time no longer than 120 minutes
  * Noise floor: -inf dB Warning (too low - Dead silence sounds unnatural.)\
    ACX require constant, low level "room tone" rather than an unnaturally silent background noise level.

**Limitations**

* This tool is intended only as an aid in achieving ACX acceptance. Even straight passes from this tool is NO guarantee of ACX acceptance.
* The Noise Floor measurement is taken from the quietest half second of audio found in the selection. If one part of the selection is quieter than the rest, you will get a false value.
* Minimum selection length is 1/2 second.
* Maximum selection length is about 2.14 billion samples (13.5 hours at a sample rate of 44100 Hz)

Also beware that some noise sources are worse than others, and noise such as the 1000 Hz whine that often happens in USB audio interfaces may result in an ACX rejection even though it is below the -60 dBFS noise floor requirement.

</details>

### MAAT GON

A Goniometer, also known as XY-Oscilloscope or Phase Scope.

**Note:** Requires registration. This Analyzer can be found in the Effects category.

{% embed url="https://www.maat.digital/gon/" %}
Download
{% endembed %}

<details>

<summary>Details</summary>

©2020 MAAT Incorporated, All rights reserved.

Information from the vendor:

_This “phase scope” plug–in quickly conveys global trends and troubles, with a visual out–of–phase warning built in. Plus, an optional autogain feature insures that you’ll see an understandable display with a very wide range of input amplitudes._

_Usable metering is essential for any engineer, and GŌN’s options are equally practical, with a notable absence of controls. Unlike an oscilloscope which takes up room on your producer’s desk or meter bridge, GŌN’s lack of any knobs or switches means its straightforward user interface contains only a single button, the preference’s gear icon at upper right. Control over gain, focus, “phosphor” color, drawing style and persistence are all there in the preferences, and everything can be saved as a personal preset._

_All of GŌN’s functionality is wrapped in an information-rich yet visually unobtrusive user interface that occupies only a small slice of screen real estate. Likewise, the plugin is very "light weight" demanding an absolute minimum of CPU resources so it won´t slow down your host. As a bonus to everyone in the audio community, we’re giving you this free and rather useful plug-in. Thanks for visiting, and we hope to see more of you in the future!_

\\

</details>

### OpenGonio

A free, open-source goniometer (Lissajous / vectorscope / stereo field meter) with a phase-correlation bar, L/R peak meters, stereo width and balance readouts, and a MONO OK / CAUTION / PHASE ISSUE light. No account, no bundle, no telemetry.

**Note:** This Analyzer is a realtime effect and can be found in the Effects category (VST3 and, on macOS, AudioUnit).

{% embed url="https://github.com/brady1408/opengonio/releases/latest" %}
Download (macOS, Windows, Linux)
{% endembed %}

<details>

<summary>Details</summary>

©2026 Brady Cole. Licensed under the AGPL-3.0; source code at [github.com/brady1408/opengonio](https://github.com/brady1408/opengonio).

**How to use:** install, then Effect → Plugin manager → Rescan plugins. Select a track, open its Effects panel, Add effect → VST3 → Brady Cole → OpenGonio, and press play. A mono signal draws a vertical line, a wide mix a round cloud, an inverted channel a horizontal line. The light turns red when the correlation stays below −0.2 for half a second; L ONLY / R ONLY flag a dead channel. The window is resizable and remembers its size.

macOS builds are signed and notarized. Windows builds are unsigned (SmartScreen → More info → Run anyway). Linux builds are produced by CI but untested by the author.

![OpenGonio running in Audacity 4](https://raw.githubusercontent.com/brady1408/opengonio/main/docs/screenshots/editor.jpg)

</details>

### Peak Finder rft

Either places a single label at the first instance of a peak volume, or multiple labels at all the instances of that peak.

{% file src="../.gitbook/assets/Peakfinder-rft.ny" %}
Download
{% endfile %}

<details>

<summary>Details</summary>

Author: Edgar-rft.

**Parameters**

1. **Place labels at:** \[Choice: first peak only, all equally loud peaks (default)] The default setting will create labels for all peaks at the maximum absolute amplitude. "Absolute" amplitude disregards whether the value is positive or negative, so peaks may be up or down.
2. **Minimum Distance: \[samples]:** \[1 to 1000, (default 100)] The minimum distance between labels (in samples). If audio is clipped there may be many samples in succession at the maximum amplitude. This setting avoids labeling every successive sample by setting a minimum distance between labels.

**Limitations**

* This effect can be very slow on long selections.
* If the audio is clipped and "Place labels at: all equally loud peaks" is selected, there may be an extremely large number of labels created. The "Minimum Distance" setting is useful to reduce the number of labels.
* Peaks that appear to be at the maximum amplitude will not be labeled unless they are **exactly** at the maximum amplitude.

</details>

### Pitch Detect

This plugin attempts to detect and display the musical pitch and frequency of the selected note. In most cases the default settings will work best. The other options are provided to handle special cases such as analyzing synthetic signals that are outside of the usual musical range.

{% file src="../.gitbook/assets/Pitch-detect.ny" %}
Download
{% endfile %}

<details>

<summary>Details</summary>

Author: Steve Daulton

By default, the plugin detects the pitch by analyzing the first 0.2 seconds of the selection. In most cases this should work well. If required the analyzed section can be set to the first part of the selection ranging from the first 10th of a second (0.1 seconds) up to one second.

**Parameters**

1. **Frequency range:** \[Choice: 20-1000 Hz, 100-2000 Hz, 1 kHz-10 kHz. Default 100-2000 Hz] In most cases the default should be used as most musical pitches are in the range 100 to 2000 Hz.
2. **Analyse first (seconds):** \[0.1 to 1. Default 0.2] At the default setting the first 0.2 seconds of the selection will be analyzed.

**Limitations**

This plugin is intended to detect single notes - you may get strange results if you try to analyze chords.

Extremely high frequencies may not be detected very accurately, especially if the sample rate is not very high. The plugin will often detect very high frequencies better if the sample rate is 96000 Hz rather than 44100 Hz.

The plugin should usually be able to detect pitches of single notes to within a few percent of the actual frequency. Don't expect the frequency in Hz to be exact..

**Advanced usage tips**

* For detecting very low frequencies (less than a few hundred Hz) the plugin should be set to the low frequency range (20 to 1000 Hz).
* For detecting very high frequencies (several kHz) the plugin should be set to the high frequency range (1 kHz to 10 kHz).
* For measuring synthesized tones and other electronic signals, the most accurate measure of frequency in Audacity is to use "Plot Spectrum" and set the "Size" setting to a high value.

</details>

## Other sources

Additional Vamp Plugins can be found on [https://www.vamp-plugins.org/download.html](https://www.vamp-plugins.org/download.html)

<table data-card-size="large" data-view="cards"><thead><tr><th></th><th data-hidden data-card-cover data-type="image">Cover image</th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><a href="https://www.musehub.com/category/plugin?utm_source=AU&#x26;utm_medium=referral&#x26;utm_campaign=MH_WW_REF_AU_WEB_ALL_231126_crosslink&#x26;utm_content=plugins-analysis" class="button primary">Browse plugins on MuseHub</a></td><td><a href="../.gitbook/assets/musehub-card-16x9.png">musehub-card-16x9.png</a></td><td><a href="https://www.musehub.com/category/plugin?utm_source=AU&#x26;utm_medium=referral&#x26;utm_campaign=MH_WW_REF_AU_WEB_ALL_231126_crosslink&#x26;utm_content=plugins-analysis">https://www.musehub.com/category/plugin?utm_source=AU&#x26;utm_medium=referral&#x26;utm_campaign=MH_WW_REF_AU_WEB_ALL_231126_crosslink&#x26;utm_content=plugins-analysis</a></td></tr></tbody></table>
