<div align="center">
	<h1>
	<img src="https://raw.githubusercontent.com/LMMS/artwork/master/Icon%20%26%20Mimetypes/lmms-64x64.svg" alt="PMMS Logo"><br>PMMS
	</h1>
	<p>Pinkish-Purple Music Production Studio — a fork of LMMS with FL Studio-style Piano Roll &amp; Pattern Editor workflows</p>
	<p>
		<a href="https://github.com/PoppyCat1665/myownworkinglmmsforkingfork/releases">Releases</a>
		⦁︎
		<a href="https://github.com/PoppyCat1665/myownworkinglmmsforkingfork/actions">Builds</a>
		⦁︎
		<a href="https://lmms.io/documentation">User manual (LMMS)</a>
		⦁︎
		<a href="https://github.com/LMMS/lmms/wiki/Compiling">Build Guide</a>
	</p>
	<p>
		<a href="https://github.com/PoppyCat1665/myownworkinglmmsforkingfork/actions/workflows/build.yml"><img src="https://github.com/PoppyCat1665/myownworkinglmmsforkingfork/actions/workflows/build.yml/badge.svg" alt="Build status"></a>
		<a href="https://github.com/PoppyCat1665/myownworkinglmmsforkingfork/releases"><img src="https://img.shields.io/github/v/release/PoppyCat1665/myownworkinglmmsforkingfork?include_prereleases&color=e056c4" alt="Latest release"></a>
	</p>
</div>

What is PMMS?
--------------

PMMS (Pinkish-Purple Music Production Studio) is a fork of LMMS designed around fast, intuitive FL Studio-inspired composition and a cohesive pinkish-purple dark theme.

What's New in PMMS
-------------------

* **FL Studio-style Piano Roll (`fl-workflow`):**
  * **Left-click empty grid:** Immediately places a grid-snapped note and lets you drag horizontally to adjust its length before releasing.
  * **Left-click note body / right edge:** Move notes across pitch/time or resize note length smoothly.
  * **Right-click / right-drag:** Immediately deletes notes under the cursor without switching to the Erase tool.
  * **Smooth navigation:** Middle-click + drag pans both horizontally and vertically; `Ctrl + Wheel` zooms horizontally at the cursor; `Alt + Wheel` zooms vertically at the cursor.
  * **Automatic ghost notes:** Displays notes from other instrument tracks in the same pattern (or overlapping song clips) with muted opacity.
* **FL Studio-style Pattern / Step Sequencer:**
  * **Left-click / drag** activates steps to paint rhythms; **right-click / drag** clears steps immediately.
  * **Crisp 4-step beat pads:** Vector-rendered rounded pads with clear 4-step beat grouping, velocity-scaled brightness, and playhead highlight.
* **Pinkish-Purple Rebrand & Fork Update Checker:**
  * Pinkish-purple dark theme (`#E056C4` / `#B83CA5` / `#8B5CF6`) across the UI, Piano Roll, and Step Sequencer.
  * **Help -> Check for Updates...** checks GitHub Releases on `PoppyCat1665/myownworkinglmmsforkingfork`.

Features
---------

* Song-Editor for arranging melodies, samples, patterns, and automation
* Pattern-Editor for creating beats and patterns
* An easy-to-use Piano-Roll for editing patterns and melodies
* A Mixer with unlimited mixer channels and arbitrary number of effects
* Many powerful instrument and effect-plugins out of the box
* Full user-defined track-based automation and computer-controlled automation sources
* Compatible with many standards such as SoundFont2, VST2 (instruments and effects), LADSPA, LV2, GUS Patches, and full MIDI support
* MIDI file importing and exporting

Building
---------

See [Compiling LMMS](https://github.com/LMMS/lmms/wiki/Compiling)

Join LMMS-development
----------------------

If you are interested in LMMS, its programming, artwork, testing, writing demo songs, (and improving this README...) or something like that, you're welcome to participate in the development of LMMS!

Information about what you can do and how can be found in the [wiki](https://github.com/LMMS/lmms/wiki).

Before coding a new big feature, please _always_ [file an issue](https://github.com/LMMS/lmms/issues/new) for your idea and suggestions about your feature and about the intended implementation on GitHub, or ask in one of the tech channels on Discord and wait for replies! Maybe there are different ideas, improvements, or hints, or maybe your feature is not welcome/needed at the moment.
