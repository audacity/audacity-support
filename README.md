---
description: >-
  This site features download links to various plugins for Audacity, which can
  be used to extend Audacity's functionality to better match your workflow.
---

# Audacity Plugins

<table data-view="cards"><thead><tr><th></th><th></th><th></th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td></td><td>Pitch and Tempo plugins</td><td></td><td><a href="realtime-effects/pitch-and-tempo.md">pitch-and-tempo.md</a></td></tr><tr><td></td><td>Delay and Reverb plugins</td><td></td><td><a href="realtime-effects/delay-and-reverb.md">delay-and-reverb.md</a></td></tr><tr><td></td><td>Distortion plugins</td><td></td><td><a href="realtime-effects/distortion.md">distortion.md</a></td></tr><tr><td></td><td>Dynamics Processing plugins</td><td></td><td><a href="realtime-effects/dynamics-processing.md">dynamics-processing.md</a></td></tr><tr><td></td><td>Filter plugins</td><td></td><td><a href="realtime-effects/filters.md">filters.md</a></td></tr><tr><td></td><td>Equalizer plugins</td><td></td><td><a href="realtime-effects/equalizers.md">equalizers.md</a></td></tr><tr><td></td><td>Modulation plugins</td><td></td><td><a href="realtime-effects/modulation.md">modulation.md</a></td></tr><tr><td></td><td>Noise Removal and Repair plugins</td><td></td><td><a href="realtime-effects/noise-removal-and-repair.md">noise-removal-and-repair.md</a></td></tr><tr><td></td><td><strong>Plugin Suites</strong></td><td>Recommended: <a href="realtime-effects/plugin-suites.md#muse-fx">MuseFX</a></td><td><a href="realtime-effects/plugin-suites.md">plugin-suites.md</a></td></tr><tr><td></td><td>AI plugins</td><td></td><td><a href="ai-plugins/ai-plugins.md">ai-plugins.md</a></td></tr></tbody></table>

<table data-card-size="large" data-view="cards"><thead><tr><th></th><th data-hidden data-card-cover data-type="image">Cover image</th><th data-hidden data-card-target data-type="content-ref"></th></tr></thead><tbody><tr><td><a href="https://www.musehub.com/category/plugin/trending-plugins?utm_source=AU&#x26;utm_medium=referral&#x26;utm_campaign=MH_WW_REF_AU_WEB_ALL_231126_crosslink&#x26;utm_content=plugins-home" class="button primary">Browse trending plugins</a></td><td><a href=".gitbook/assets/musehub-card-16x9.png">musehub-card-16x9.png</a></td><td><a href="https://www.musehub.com/category/plugin/trending-plugins?utm_source=AU&#x26;utm_medium=referral&#x26;utm_campaign=MH_WW_REF_AU_WEB_ALL_231126_crosslink&#x26;utm_content=plugins-home">https://www.musehub.com/category/plugin/trending-plugins?utm_source=AU&#x26;utm_medium=referral&#x26;utm_campaign=MH_WW_REF_AU_WEB_ALL_231126_crosslink&#x26;utm_content=plugins-home</a></td></tr></tbody></table>

On this site you can find download links for [equalizer plugins](realtime-effects/equalizers.md), [filter plugins](realtime-effects/filters.md), [delay and reverb plugins](realtime-effects/delay-and-reverb.md), and more. If you'd like to download many plugins at once, you also can try entire [plugin suites](realtime-effects/plugin-suites.md).

{% hint style="success" %}
All plugins in the **realtime effects** section can be used instantly and non-destructively from the effects panel in Audacity.

This means that you can change the effect settings while playing, and come back to your settings after doing many other things - without the need to undo anything, or to wait for the effect to be applied to the track.
{% endhint %}

Further information about using realtime effects can be found here:

{% embed url="https://support.audacityteam.org/audio-editing/using-realtime-effects" %}

## Installing plugins

When you install plugins, they're automatically enabled the next time you restart Audacity. Alternatively, you can also locate and enable them via **Effect -> Plugin Manager -> Rescan Plugins**. Further instructions can be found here:

{% embed url="https://support.audacityteam.org/basics/installing-plugins" %}

## Popular plugins

* [#acx-check](analyzers/analysis-plugins.md#acx-check "mention"), a plugin to check if an audio book complies with the ACX guidelines
* [**MuseFX**](realtime-effects/plugin-suites.md#muse-fx), an effects library from Audacity's sister project.
* [**FFmpeg**](https://support.audacityteam.org/basics/installing-ffmpeg), a library to import and export various media formats such as M4A, WMA and MP4.

## Contributing to this site

{% hint style="success" %}
If you want to add your own plugin, or one that you found on the web, read the [contributing instructions](contributing/adding-plugins-to-this-site.md).
{% endhint %}

## Plugin formats supported by Audacity

### Nyquist plugins

Audacity has built-in support for Nyquist effects on all operating systems. You can download additional Nyquist plugins, or create your own using the [Nyquist programming language](http://wiki.audacityteam.org/wiki/Nyquist_Plug-ins_Reference). Nyquist code can be conveniently tested using "[Nyquist Prompt](http://manual.audacityteam.org/man/nyquist_prompt.html)" under the Effect menu.

### **LV2 plugins**

Audacity has built-in support for [LV2](http://lv2plug.in/) plugins, which are an extensible successor of LADSPA effects. LV2 plugins are mostly built for Linux, but Audacity supports LV2 on all operating systems. To install LV2 plugins, place them in the [system LV2 location](http://manual.audacityteam.org/man/effect_menu.html#LV2_effects) then use the Plugin Manager to enable the new plugins as in the plugin installation instructions.

### **VST plugins**

Audacity can load VST effects (but not VST instruments) on all operating systems.

### VST3 plugins

Starting with Audacity 3.2, VST3 effects are also supported on all operating systems.

### Audio Unit plugins

On Mac OS X only, you can add [Audio Unit](http://wiki.audacityteam.org/wiki/Audio_Units) plugins to the [system plugin directories](http://manual.audacityteam.org/man/effect_menu.html#add_audio_unit).

### LADSPA plugins

LADSPA is superseded by LV2. These plugins are mostly built for Linux.

## Other sources

This site is only meant as a starting point for effects. There are many more plugins, particularly VST3 ones, available on various vendor sites, directories and online stores. Some of them are listed below:

* [Hitsquad](http://www.hitsquad.com/): [Windows](http://www.hitsquad.com/smm/win95/PLUGINS_VST/), [Mac](http://www.hitsquad.com/smm/mac/PLUGINS_VST/)
* [KVR Audio](http://www.kvraudio.com/): [Windows](http://www.kvraudio.com/q.php?search=1\&os\[]=win32\&ty\[]=e\&f1\[]=vst\&pr\[]=f\&sh\[]=s), [Mac](http://www.kvraudio.com/q.php?search=1\&os\[]=mac32\&ty\[]=e\&f1\[]=vst\&pr\[]=f\&sh\[]=s)
* [plugins4free](https://plugins4free.com/)
