# UFO - A Day in the Life (PS1) English translation v1.0

An unofficial fan translation patch for **UFO - A Day in the Life** (UFO - A Day in the Life / UFO ～A day in the life～).
It contains only the changes to the game's files, not the game. You need your own copy of
**UFO - A Day in the Life (Japan)** (SLPS-02032), the Redump version.

UFO - A Day in the Life is a puzzle adventure game from Love-de-Lic, published by ASCII in Japan in 1999 for the PlayStation. A small alien visits an apartment house on Earth, one room and one hour at a time, and photographs passengers that nobody can see. This release has the full game in English, with captions for the voices.

A cosmo bus on its way past Earth has engine trouble and comes down on an apartment house. Its 50 passengers are scattered through the building, and stray radio waves and freon gas have made them invisible. You are sent to bring them home. Choose a room and an hour of the day, watch the people who live there, and work out from what they do and what goes wrong around them where a passenger must be hiding. Then take a photograph. Back on the ship Mother develops the film, and shots taken at just the right moment, the Bang-On Scenes, are what it takes to rescue a passenger. Every rescue opens more rooms and more hours.

**[Download the patch (v1.0)](https://github.com/suddenlythis/ufo-a-day-in-the-life-psx-english/releases/tag/v1.0)**
 · [How to install](INSTALL.md) · [Checksums](SHA1SUMS.txt)

<p align="center">
  <img src="screenshots/01_title.png" alt="The opening menu, with the English credit at the top.">
</p>

## Progress

Version 1.0: the whole game in English, from the briefing to the endings, the passenger files, the menus and the staff roll, with captions for speech that had no text.

| Area | Status | Details |
|---|---|---|
| English text system | Done | A proportional English font in the dialogue, the menus and the staff roll |
| Story | Done | The briefing, the crew, the Boss, all 50 passengers and every ending |
| Mother and the passenger files | Done | Photograph results, hints, the passenger cards and the files |
| Voices | Done | Captions for the televisions, telephones and residents, where the speech is clear |
| Menus and system text | Done | Opening menu, room menu, settings, save and load, memory card messages |
| Pictures with text | Done | The passenger card and the hall on the map |
| Staff roll | Done | The whole roll in English |
| Tested on | DuckStation, PCSX-Redux, Beetle PSX | |

## About the game

| | |
|---|---|
| Released | 24 June 1999, Japan only |
| Genre | Adventure |
| Players | 1 |
| Publisher | ASCII |
| Developer | Love-de-Lic |
| Platform | PS1 |
| Product code | SLPS-02032 |

The PlayStation game came out only in Japan. A 2026 re-release for newer consoles has English menus around it, but the game itself is still in Japanese.

A cosmo bus on its way past Earth has engine trouble and comes down on an apartment house. Its 50 passengers are scattered through the building, and stray radio waves and freon gas have made them invisible. You are sent to bring them home. Choose a room and an hour of the day, watch the people who live there, and work out from what they do and what goes wrong around them where a passenger must be hiding. Then take a photograph. Back on the ship Mother develops the film, and shots taken at just the right moment, the Bang-On Scenes, are what it takes to rescue a passenger. Every rescue opens more rooms and more hours.

## Screenshots

| | |
|---|---|
| ![Mother explains the mission.](screenshots/02_briefing.png) | ![The crew explain how the ship works.](screenshots/03_crew.png) |
| ![A call from the Boss.](screenshots/04_boss.png) | ![The main monitor. Pick a room and an hour.](screenshots/05_map.png) |
| ![Room 102, just after midnight.](screenshots/06_first_room.png) | ![Taking a photograph with the Cosmo Scanner.](screenshots/07_scanner.png) |
| ![The menu inside a room.](screenshots/08_room_menu.png) | ![Mother develops the photographs and finds a Bang-On Scene.](screenshots/09_bang_on_scene.png) |
| ![A rescued passenger.](screenshots/10_rescued.png) | ![The passenger list keeps a card for everyone you have found.](screenshots/11_passenger_card.png) |
| ![Speech with no text in the original has captions, such as the news on TV.](screenshots/12_tv_news.png) | ![A television drama playing in Room 203.](screenshots/13_tv_drama.png) |
| ![The hall and the roof of the apartment house, at six in the evening.](screenshots/14_hall.png) | ![Saving a game.](screenshots/15_save.png) |

## How to patch

Short version: patch your `UFO - A Day in the Life (Japan).bin` with the `.xdelta` file and open the result
in a PlayStation emulator such as DuckStation, or a console that runs disc images. Put UFO - A Day in the Life (English).cue from the zip next to the patched file and open that cue.

Full instructions, with the checksums to verify your files and the result, are in [INSTALL.md](INSTALL.md).

A save state made on the Japanese game keeps the old program and text in memory, so boot the game fresh after patching. Memory card saves work.

## About this translation

- Each passenger, crew member and caller keeps a way of speaking of their own, from the crew member who cannot stop saying yo to passengers who barely know the language.
- The people in the apartment house, their televisions and their telephones speak Japanese with no text in the original. The English version adds captions to the speech that can be made out.
- The captions were written from the sound alone, because the game holds no script for them. Speech that is too unclear to be sure of has no caption.

## What is in English

- The briefing, the crew, the Boss, all 50 passengers and every ending.
- Mother's results and hints, the passenger cards and the files.
- Captions for the televisions, telephones and residents, which have no text in the original.
- Menus, settings, save and load, the memory card messages.
- The passenger card and the map.
- The staff roll.

## What was changed in the game

English takes more room than Japanese, so besides the words the patch changes how the game draws its
text. Nothing about the story, the events or the rules was changed.

- Text is drawn with a proportional English font, so a line holds about twice as many characters as the original.
- Dialogue types out faster, because English needs more letters for the same line.
- Captions were added at the bottom of the picture for speech that had no text, timed to the voice.
- The passenger card was redrawn in English in the style of the original, and the hall on the map says HALL.
- The opening menu has the English credit at the top.

If you find a problem, please open an issue and say where in the game it happened.

## Version history

| Version | Date | Notes |
|---|---|---|
| v1.0 | 2026-12-30 | First release. The whole game in English, with captions for the voices. |

---

This is an unofficial, non-commercial fan work. UFO - A Day in the Life and everything in it belong to their
owners. The patch contains no game data that can be used without an original copy of the game.
