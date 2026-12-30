# Changelog

## [Unreleased]

## [2.6.7] - 2026-12-30

### Added
- **Tile panel 1.54: power off.** A button on the system page (asks first) and the button "Power off" over the network.
  On USB power the panel goes off when the cable is pulled within 10 minutes. It comes on again only with the power
  button of the board or by plugging in USB, not over the network.

## [2.6.6] - 2026-12-28

### Added
- **Tile panels with a microphone: the wake words Alexa, Okay Nabu, Hey Jarvis and Hey Mycroft** next to
  "ioBroker", "Hey Bro" and "Alisa", the same choice as on the voice satellite.

### Fixed
- **Tile panel 1.54: a restart on the battery no longer switches it off.** The power line of the board is now held
  through the restart; before, an update installed on the battery left the panel off and was then rolled back.

## [2.6.5] - 2026-12-03

### Added
- **Tile panels with a microphone: the voice settings of the voice satellite.** "Wake word sensitivity"
  (Slightly / Moderately / Very sensitive / Custom) with the "Wake word threshold" slider for Custom, "Wake sound"
  (a short tone after the wake word, then it listens) and "Microphone Mute". The tile panel 1.54 also gets
  "Mic gain (ES7210)" (0-36 dB, 24 by default).

## [2.6.4] - 2026-11-26

### Changed
- **Tiles: long status text fits** (such as the "now playing" title of a radio tile). On a square status tile a
  text that does not fit in one line of the value font is shown in the font of the tile name, in up to 2 lines;
  short values look as before. Status tiles now show up to 48 characters (was 32), with dots where they do not fit.

## [2.6.3] - 2026-11-23

### Changed
- **Tile panels: the volume scale on every volume change**, like on the voice satellite: not only for the volume
  buttons of the media bar but also for a change by voice or from ioBroker, and on every page (tiles too), for 2 s.

## [2.6.2] - 2026-11-23

### Added
- **Tiles: a tall thermostat** (size `t`, 1 x 4 cells: half the width over the whole page): the arc with the
  temperature at the top, the target under it, large - and + below. A thermostat now comes in 1 x 2, 1 x 4, 2 x 2
  and 2 x 4.

## [2.6.1] - 2026-11-23

### Fixed
- **Tile panel 1.54: the screen sometimes stopped turning.** Now and then the IMU did not answer its setup at boot
  (like the ES7210 before); like the ES7210 it is now set up again every 2 s until it answers.

## [2.6.0] - 2026-11-23

### Added
- **Tile panel 1.54** (new firmware "panel154", card *ESP32-S3-Touch-LCD-1.54* on the install page): the Waveshare
  ESP32-S3-Touch-LCD-1.54 in its square case (240 x 240) as a tile panel and voice satellite. Its own ES8311,
  speaker and ES7210 with two microphones (shared I2S clock as on the voice satellite), so no soldering; clock,
  four pages of tiles, the screen lock and the voice of the panel with a microphone. The grid of the tiles stays
  2 columns x 4 rows (cells 111 x 52 px), so the editor of the adapter works unchanged. The screen turns with the
  board to all four sides (IMU).
- **Tiles: a thermostat over the whole page** (size `f`, 2 x 4 cells): a big arc with the temperature and large
  - / + buttons.

### Changed
- **Tile panel with a microphone: no wake word while the screen is locked.**

## [2.5.2] - 2026-11-22

### Added
- **Tile panel with a microphone: tap to talk over music.** While music plays, a tap on a free area of the clock
  page (time, date, empty space; the media buttons, the gear, the lock and swipes keep working) silences the music,
  and after 1.5 s a small microphone at the top shows that the panel listens for a wake word for 6 s. Without a
  wake word the music comes back.
- **Tile panel: volume scale.** The volume buttons of the media bar show a scale with the percent for 2 s.
- **Install page shows the version** of every firmware (from its manifest, linked to its release).

### Changed
- **Tile panel with a microphone: no wake word from the music.** Without echo cancellation words in songs woke the
  panel now and then; while music plays a wake word now counts only after the tap on the clock page.
- **Tile panel with a microphone: music fully silent** while the panel listens to a question and answers (was
  -30 dB, under which the microphone heard the radio more than the voice).

## [2.5.1] - 2026-11-22

### Fixed
- **Tile panel with a microphone: answers cut after the first words.** Without echo cancellation the microphone
  next to the speaker heard the panel's own answer as the wake word "Alisa" and stopped it about a second in. While
  the panel speaks, and while the assistant thinks, a wake word is now ignored; a touch on the voice box still ends
  both.
- **Tile panel with a microphone: questions closed in the middle.** The voice reached only 120-190 against the speech
  gate 100 of ioBroker.assistant, so quieter syllables counted as the pause after the question. The microphone gain
  for the question is doubled (wake words unchanged).

## [2.5.0] - 2026-11-22

### Added
- **Tile panel with a microphone** (new firmware "panel-mic", card *With microphone* on the install page): an
  INMP441 on the header (SCK GPIO15, WS GPIO9, SD GPIO11, own I2S bus) makes the Waveshare ESP32-S3-Touch-LCD-2 a
  voice satellite for ioBroker.assistant. Wake words "ioBroker", "Hey Bro" and "Alisa"; the answer is spoken on
  the MAX98357A; the screen shows listening, thinking, the heard words and the answer over every page, with Ja/Nein
  buttons when the assistant asks (event `confirm_answer`), a touch ends the session. A dark screen wakes on the wake
  word. One phrase that wakes two listening words at once starts one session, not a cancelled one.

## [2.4.0] - 2026-11-17

### Added
- **Four new tile types** (with ioBroker.satellite-display): `group` (a title and up to four rows "name … value",
  e.g. outside, inside and water temperature in one tile), `level` (a tank: a vertical bar with marks, the fill in
  percent and a second amount such as litres), `battery` (a battery symbol, filled, with a bolt while charging, the
  state of charge and the power) and `status` (an icon that lights up while on, with a text such as "an" or "Offen",
  e.g. shore power or a window). Not touchable. Docs in [docs/TILES.md](docs/TILES.md).
- **Items of a tile:** actions `tile_item`, `tile_item_value`, `tile_item_text` and `tile_item_color` carry the extra
  values of these tiles (the rows of a group, the litres of a tank, the power of a battery). The adapter takes
  `tile_item` as the sign that the firmware has the new types.

## [2.3.1] - 2026-11-17

### Added
- **Wake word "Alisa" (Алиса)** built in, trained on the Russian Piper voices (Colab, like "Hey Bro"), cutoff
  0.9.

## [2.3.0] - 2026-11-17

### Added
- **Tile panel: battery.** The charge of a LiPo on the battery connector (GPIO5, divider 1:3) as an icon with percent
  at the top right of the clock (red below 15 %), on the system page, and as sensors "Battery" and "Battery voltage"
  over the API; hidden without a battery. The percent comes from the voltage (a LiPo curve), so it is rough.
- **Tile panel: update progress.** While a new firmware is written the panel shows a blue screen with a warning, a
  progress bar and the percent, as the voice satellite does; a failed update says so.
- **Wake word "Hey Bro"** built in next to "ioBroker" (English, microWakeWord trained in Colab with Piper
  samples); switch it on in ioBroker.assistant (Satellites tab) like the others.

## [2.2.3] - 2026-11-17

### Changed
- **Tile panel:** the button "Update &lt;version&gt;" sits at the top right of the system page, like "FW Update" on the
  voice satellite.

## [2.2.2] - 2026-11-17

### Added
- **Tile panel: update on the system page.** The ready-made panel firmware shows a button "Update &lt;version&gt;" on
  the system page when a newer release is out; after Ja (the same question as for a restart) it installs it from
  GitHub and restarts. A failed download says so and keeps the button.

## [2.2.1] - 2026-11-16

### Added
- **Tile panel on the install page:** `release-panel.yaml` is the ready-made firmware of the tile panel
  (ESP32-S3-Touch-LCD-2) without Wi-Fi in it: flash it from the install page, set up Wi-Fi in the browser (Improv) or
  over the access point "Tile Panel Setup". The release builds it with the voice firmware (assets
  `tile-panel-lcd2-<version>.*.bin`, manifest `firmware/panel/manifest.json`, update entity "Firmware").

## [2.2.0] - 2026-11-16

### Added
- **Brightness from ioBroker on the voice satellite:** action `display_brightness` (as on the tile panel) sets the day
  brightness; 0 keeps the display dark until a touch, the assistant or a timer wakes it. ioBroker.satellite-display
  then shows a brightness slider for the satellite (state `satellites.<name>.brightness`, tab Devices).
- **Stop a reply:** Key2 (play/pause) stops what the assistant says or an announcement, and ends a listening
  session; on the display a touch on the answer does the same and closes it (not while the Ja/Nein buttons wait).
  The wake word could not do it reliably: while the speaker plays, the microphone hears the reply louder than the
  user. ioBroker.assistant drops the rest of the answer when the session is stopped.
- **Tile panel without voice:** `panel-lcd2.yaml` for the Waveshare ESP32-S3-Touch-LCD-2 (2 inch, 240x320, CST816D):
  clock, four pages of tiles, screen lock, brightness and language, time over SNTP. No ready-made image yet.
  System page, screen off after some minutes, Wi-Fi over USB (Improv), the screen turns with the board (IMU
  QMI8658), brightness from ioBroker (action `display_brightness`), and an optional MAX98357A amplifier: a media
  player for streams (actions `media_play`, `media_stop`, `media_volume`, `media_title`, event
  `esphome.media_state`) with a now-playing bar on the clock.

### Fixed
- **Panel audio:** the I2S chain runs fixed at 48 kHz, 16 bit, with a 500 ms buffer (the default of 16 kHz played
  choppy and too fast); a new stream stops the playing one first; a player that hangs while it stops a stream
  (seen with chunked HTTP streams) makes the panel restart and play the requested URL afterwards.

## [2.1.0] - 2026-11-10

### Added
- **Screen lock with a PIN** (component `screenlock`, actions `lock_config` and `lock_set`, event
  `esphome.screen_lock`): only the clock with a lock, no swipes and no wake word until the PIN is typed on a keypad.
  The PIN is checked on the satellite against a SHA-256 hash kept in flash. Relock after some minutes, when the
  display goes back to the clock, or by hand (the open lock next to the gear). Needs ioBroker.satellite-display 0.1.0.

## [2.0.4] - 2026-11-10

### Added
- **Background of a tile** (action `tile_background`), e.g. from the settings or from another state.
- **Icons on small, wide and large tiles**: left in the middle (small, wide) or top left (large). With an empty
  name the icon replaces it; a small or wide switch with an icon and a name becomes a tile switch without the
  toggle, lit when on. Needs ioBroker.satellite-display 0.0.8.
- **Switch without its toggle** (action `tile_toggle`), for every size: the whole tile switches and lights up.

## [2.0.3] - 2026-11-09

### Added
- **Colour of a tile** (action `tile_color`): the value and its arc, bar or line take a colour that ioBroker sends,
  e.g. red when a value crosses a threshold. `0` brings back the colours of the theme. Needs
  ioBroker.satellite-display 0.0.7.

## [2.0.2] - 2026-11-09

### Added
- **Small bar and chart tiles** (1 x 1): the name and the value on one line, the bar or the line below. Needs
  ioBroker.satellite-display 0.0.3.

## [2.0.1] - 2026-11-09

### Added
- **Thermostat tile** (square and large): the current temperature in an arc, the target temperature between
  − and + buttons, and a dot for the heating relay (green on, grey off). The buttons change the target on
  the screen at once and send it to ioBroker one second after the last press (event input `setpoint`).
  New action `tile_setpoint`; `tile_state` also sets the relay dot. Needs ioBroker.satellite-display 0.0.2.

## [2.0.0] - 2026-11-09

### Added
- **Tile pages on the display.** Up to four pages on a grid of 2 x 4 cells, each with up to eight tiles in
  four sizes and seven types (value, gauge, bar, chart, switch, dimmer, button). ioBroker sends the layout and
  the values with the API actions `tile_set`, `tile_value`, `tile_text`, `tile_state`, `tile_history` and
  `tile_clear`; a touch comes back as the event `esphome.tile_input`. Meant for the adapter
  ioBroker.satellite-display; format in docs/TILES.md.

### Removed
- **The values and switches pages** and their entities Value 1..4, Switch 1..4, their labels, units and
  decimals (`assistant.0.satellites.<room>.controls.value_*` / `switch_*`). Scripts that wrote them have
  nothing to write to any more: this is why the next release is 2.0.0.

## [1.3.9] - 2026-11-05

### Added
- **Now playing on the display.** While the media player plays or is paused
  (music, a radio stream), a bar at the bottom of the clock shows the title
  (text entity Media title, written by ioBroker) and play/pause, stop and
  volume buttons. A stream URL from ioBroker needs ioBroker.assistant to pass
  it on (requested).

## [1.3.8] - 2026-11-05

### Added
- **Labels of the values and switches pages from ioBroker.** Text entities
  Value 1..4 label / unit and Switch 1..4 label, numbers Value 1..4 decimals
  (ioBroker.assistant 1.4.8+ mirrors them as writable states). The ready-made
  firmware no longer shows only "Wert 1" / "Schalter 1"; the substitutions are
  the first values.

## [1.3.7] - 2026-11-05

### Fixed
- **Clock one hour behind in the ready-made firmware.** The clock had no time
  zone of its own, so ESPHome took the one of the computer that built the
  firmware - UTC on GitHub Actions. It is now set from posix_timezone.

## [1.3.6] - 2026-11-04

### Added
- **Restart** on the system page (bottom right, asks first), and a **Reboot**
  switch in the ready-made firmware: ioBroker.assistant does not show ESPHome
  buttons, so the Restart button of the core is not reachable from ioBroker.

### Changed
- The update button on the system page is smaller: **FW Update**, at the
  right edge.

## [1.3.5] - 2026-11-04

### Added
- **Microphone gain on the settings page**: a slider in dB (0-36, 3 dB steps
  of the ES7210), the same as the entity Mic gain (ES7210).

## [1.3.4] - 2026-11-04

### Fixed
- **Display colors.** The panel takes blue first: with `color_order: rgb` red
  and blue came out swapped. Now `bgr`.

### Changed
- The screen while a firmware is written is blue, the ringing screen orange.

## [1.3.3] - 2026-11-04

### Added
- **Yes / No by touch.** A question of the assistant gets Yes / No buttons;
  a touch sends the event Confirm answer (confirm_answer: yes / no) and stops
  listening, the answer comes as an announcement with its text on the screen.
  Needs ioBroker.assistant 1.4.7 or newer.
- The text of an announcement is shown on the screen, and hidden after it
  played.
- **Red screen while a firmware is written** (every OTA: screen, ioBroker,
  ESPHome): do not unplug, with a progress bar. Before, the screen froze and
  looked as if the device hung.

## [1.3.2] - 2026-11-04

### Added
- **Switches page** (swipe left from the values): four tiles for the
  entities Switch 1..4; a touch switches, ioBroker connects them with its
  states in both ways. Labels: substitutions switch_1_label ... switch_4_label.

## [1.3.1] - 2026-11-04

### Added
- **Firmware version on the system page**: the release, or the build date of
  a build of your own.
- **Firmware-Update button** (system page, top right): looks for a new
  release; without one a message says that the latest firmware is installed,
  with one it asks Yes/No and installs it over the air with the progress on
  the screen.

### Changed
- The release workflows use the actions on Node 24.

## [1.3.0] - 2026-11-04

First release of this fork: ready-made firmware from the install page
https://sadam6752-tech.github.io/esphome-waveshare-esp32-s3-audio-va/

### Added
- **Optional touch display.** `base/display.yaml` drives the Waveshare
  2.8inch Capacitive Touch LCD on the LCD connector: clock and date, the
  running timer, a question of the assistant while it waits for the answer,
  and a full-screen "Stop" that silences a ringing timer or alarm by touch.
  New entities: Display language, Display brightness, Display night
  brightness (used while Night mode is on). The core is unchanged; without
  the package nothing changes.
- **Display pages**: the conversation (what was heard, the answer, a hint for
  a question), the volume while it changes, the alarm time, several timers as
  T1/T2, a status icon, settings behind the gear, a system page (swipe right),
  four values from ioBroker (swipe left, entities Value 1..4) and Wi-Fi setup
  on the screen (scan, pick, password).
- **Ready-made firmware**: `release-display.yaml` and `release-core.yaml` without
  secrets, built and published by `.github/workflows/release.yml` on a tag,
  with an install page (ESP Web Tools), Improv and a setup access point for
  Wi-Fi, and OTA updates from GitHub Pages.
- **CST3530 touch driver** (`components/cst3530`) for Rev 1.1 of that
  display, which ESPHome does not support.

### Changed
- **Timer ring.** 3 s of silence between two rings instead of 0.5 s, so the
  wake word can be heard in the gap (the mic hears the speaker, there is no
  echo cancellation). The ring gives up after 1 minute instead of 15. The
  **Timer ringing** switch is visible, so a ring can also be stopped remotely.

### Changed
- **Updates no longer need a clean build.** The example config now uses
  `refresh: 0s`, so every build fetches the latest `main` and a plain
  **Install** is enough. Before, the package was re-checked only once a day.
  To get this, change `refresh: 1d` to `refresh: 0s` in your own
  `waveshare-va.yaml` (#11).

## [1.2.1] - 2026-10-21

### Fixed
- **Builds on ESPHome 2026.10.** ESPHome 2026.10 made audio files `const`,
  which broke the four `play_sound` calls with `invalid conversion from
  'const esphome::audio::AudioFile*'`. The core now compiles on 2026.10 and
  still on 2026.8 and 2026.9. If you added a local `!extend play_sound`
  workaround, remove it, then `esphome clean` and rebuild (#11). Thanks to
  [@clemenszwerg](https://github.com/clemenszwerg) for the report and the fix.

## [1.2.0] - 2026-10-07

**Switch your config to `ref: main`.** The example config now uses
`ref: main`, so every rebuild picks up the latest changes. If your
`waveshare-va.yaml` still has `ref: v1.1.1` (or older) in the `packages:` block,
change it to `ref: main` once, then `esphome clean` and rebuild.

### Added
- **Static IP example** at the bottom of `waveshare-va.yaml`: a commented-out
  `wifi: manual_ip:` and `mdns: disabled:` block. Your own `wifi:` keys are
  merged into the core config, so OTA and logs use the IP instead of
  `<name>.local` (#9).
- **Timer countdown on ring** switch (config). Turn it off to keep the ring
  dark while a timer counts down, e.g. for a nap timer in a dark room. The
  ring still lights when the timer rings and during a voice interaction.
  Defaults to on, so nothing changes until you flip it (#8).

### Changed
- **Example config tracks `main`** instead of a pinned tag.
- **Play/Pause silences a ringing timer or alarm.** While a timer or alarm is
  ringing, the Play/Pause key stops it instead of toggling playback. It works
  even with the microphone muted, when the wake word cannot be used. The rest
  of the time the key still does play/pause.

## [1.1.1] - 2026-10-02

Tagged `v1.1.1`; the example config now pins this tag.

### Changed
- **One wake word threshold slider instead of two.** *Wake word threshold*
  replaces *Wake word 1 threshold* and *Wake word 2 threshold*, which only
  covered the `alexa` and `okay_nabu` slots. In **Custom** sensitivity the single
  slider applies to whichever wake word is active, including Hey Jarvis and Hey
  Mycroft. On first boot it starts at the active model's default cutoff. The two
  old entities become unavailable in Home Assistant and can be deleted.

## [1.1.0] - 2026-10-02

Feature release: more wake words, a night mode, tunable wake word thresholds
and a CI build. Tagged `v1.1.0`; the example config now pins this tag. Requires
ESPHome 2026.8.0 or newer.

### Added
- **Two more wake words: Hey Jarvis and Hey Mycroft**, next to Alexa and Okay
  Nabu. The active one is picked with the **Wake word** select on the device
  page in Home Assistant. Models that are not selected are not loaded, so they
  cost flash only. Giving each satellite its own wake word avoids the
  `duplicate_wake_up_detected` beep-and-nothing when two satellites on one Home
  Assistant instance hear the same word.
- **Night mode.** A **Night mode** switch dims the ring to the new **Night LED
  Ring Brightness** slider and skips the wake beep and the boot chime. Replies,
  timers and the alarm are unaffected.
- **CI build.** A GitHub Actions workflow compiles the firmware with the latest
  ESPHome release on every push and pull request (`ci/build.yaml` builds the
  core from the working tree).
- The mic gain restored from flash at boot is now logged
  (`[MIC] restored ES7210 gain -> ... dB`).
- **Per-wake-word threshold sliders.** A new **Custom** option in *Wake word
  sensitivity* hands control to two sliders, *Wake word 1 threshold* (`alexa`
  slot) and *Wake word 2 threshold* (`okay_nabu` slot), from 0.50 to 0.99. On
  first boot they start at each model's default cutoff. This makes a custom
  wake word model tunable without editing the firmware.
- **Opt-in deep sleep** on a long press of the BOOT button (GPIO0), behind the
  `enable_deep_sleep` substitution (off by default).

### Changed
- **Wake word sensitivity presets are relative to each model's default
  cutoff** instead of fixed values tuned for the stock models, so they stay
  sensible after swapping a model. *Moderately sensitive* is the default minus
  0.16, *Very sensitive* the default minus 0.29. With the stock `alexa` model,
  *Very sensitive* is now 0.61 instead of 0.50 (`okay_nabu` is effectively
  unchanged).
- **The Restart button is enabled by default** in Home Assistant. On a device
  that was already added to Home Assistant the entity stays disabled, because
  Home Assistant remembers the earlier default; enable it once from the device
  page.
- **Minimum ESPHome version is now 2026.8.0.** The LED ring uses
  `channel_colors` in place of `rgb_order`, which ESPHome deprecated and will
  remove in 2027.3.0.
- **Mic gain slider moves in 3 dB steps, 0 to 36 dB** (was 1.5 dB steps up to
  37.5 dB). The ES7210 gain register only has 3 dB resolution below 33 dB, so
  every second slider position did nothing. A saved off-grid value keeps
  working until the slider is next moved.
- **Wake word sensitivity presets apply to every wake word model**, not only
  `alexa` and `okay_nabu`.

## [1.0.1] - 2026-09-20

Patch release fixing the mic gain control. Tagged `v1.0.1`; the example config
now pins this tag.

### Fixed
- **Mic gain slider snapped back to its old value in Home Assistant.** The
  `Mic gain (ES7210)` number had a `set_action` but was not `optimistic`, so the
  new value was never published back. The ES7210 was reprogrammed correctly (the
  device log showed the new gain), but HA kept displaying the previous value and
  reset the slider on the next visit. The number now publishes its state after
  every change.
- **A saved mic gain was not applied to the ES7210 after a reboot.** A template
  number restores its value from flash in `setup()` and publishes it, but does
  not run `set_action`, so HA showed the saved gain while the codec started at
  the default from `audio_adc`. `on_boot` (priority -100) now pushes the restored
  value to the ES7210. `set_mic_gain()` is safe to call there because the driver
  stores the value even before its own setup completes.

## [1.0.0] - 2026-07-18

First stable release. The full voice assistant is confirmed on hardware, the
regressions found during bring-up testing are fixed, and the project ships with
complete documentation and a wiki. Tagged `v1.0.0`; the example config pins this
tag so a build is reproducible instead of tracking a moving `main`.

### Fixed
- **Boot loop into safe mode after selecting a ring effect.** The three
  effect selects restore their saved option during `setup()` (at HARDWARE
  priority), which fired `on_value` and ran the LED state machine before the
  light/RMT and voice_assistant were initialised, painting an effect on an
  uninitialised strip and crashing the boot. The `on_value` is now gated on
  `init_in_progress` (cleared by `on_boot` at priority -100), so it only runs
  once setup is complete; a live effect change from HA still repaints the ring.

### Changed
- **Boot chime is now a bundled sound, not the wake-word beep.**
  `base/sounds/startup.mp3` (16 kHz mono, ~11 KB) plays on connect to HA and is
  swappable through the `boot_sound_file` substitution (any URL or local
  MP3/FLAC/WAV; the media player decodes all three).

### Removed
- **The Flicker ring effect** (weak visually); 15 effects remain.

## [0.2.0] - 2026-07-18

First on-hardware bring-up. The full voice assistant works: on-device wake word,
STT/intent/TTS, clean playback, no boot hiss - all on stock ESPHome components.

### Changed
- **Audio reworked to two I2S buses with the mic as master; the patched es8311
  and `force_master` are gone.** The board shares BCLK/LRCLK between the DAC and
  ADC, and ESPHome can't run one bus full-duplex (the speaker hits "Parent bus
  is busy"). Two buses over the shared pins, with the always-capturing mic
  mastering the clock and the speaker slaving to it, gives simultaneous capture
  and playback on stock components. The mic is pinned to 16-bit so its master
  frame matches the DAC (a 32-bit frame played back as noise).
- **The amplifier is gated on playback** (`ALWAYS_OFF` at boot, turned on by the
  media_player `on_state`) to remove the idle hiss the always-on amp produced
  before the first playback.
- **API encryption dropped** (LAN-only device); `secrets.yaml` is now just Wi-Fi.
  Re-enable it via the commented block in `base/core.yaml` if you want it.
- **Timers are visible in HA** (the "Next timer" / "Next timer name" sensors are
  no longer `disabled_by_default`).
- **Boot chime**: a short "ready" sound plays once the device connects to HA,
  played after the mic (I2S master) is clocking so the slave speaker can output
  it. New `boot_sound` switch toggles it. The sound ships with the repo
  (`base/sounds/startup.mp3`, 16 kHz mono) and is swappable via the
  `boot_sound_file` substitution (any URL or local MP3/FLAC/WAV).

### Added
- **Per-phase ring animation, pickable from HA.** New "Listening effect",
  "Thinking effect" and "Replying effect" selects choose the animation for those
  voice-assistant phases (the phase colour stays fixed). 15 effects to choose
  from: solid, three pulses, Breathe, Wipe, Scan, Spinner, Comet, Twinkle,
  Random Twinkle, Fireworks, Fire, and two rainbows. Breathe / Spinner /
  Comet / Fire are custom `addressable_lambda` effects.

### Fixed
- **The Pulse LED effects showed a solid colour instead of pulsing.** Their
  `update_interval` (16 ms) was shorter than the transition (300-1000 ms);
  `update_interval` is how often the pulse flips its brightness target, so it
  flipped faster than the brightness could move. Now ~2x the transition, with
  30-100% min/max brightness.
- Compile-time issues found during bring-up: a quoted `mclk_multiple`
  substitution (string vs the int a `cv.one_of` wants), a `template select`
  missing its `options:`, `select` `.state` -> `current_option()`, the dead
  microWakeWord model URLs (404), and a `/` in a switch name.

### Removed
- **The `stop` wake word.** This board has no usable hardware AEC, so the mic
  hears the device's own TTS far louder than the user; "stop" is detected only
  weakly and too late to be useful.
- **The daily-alarm entities** (Alarm time / Alarm on / Alarm action), the
  device-clock text sensor, and the diagnostic mic-disable switch are now
  `internal:` (hidden from HA). The logic stays; the clutter is gone.
- The dead "Mute and unmute sound" switch and its unused sound files.
- `components/es8311/` and the `external_components:` block - no longer needed.

## [0.1.0] - 2026-07-17

First cut. A working single-file config for the Waveshare ESP32-S3-AUDIO-Board,
restructured into a core package + a thin user config, with the patched
`es8311` component brought in-tree so nothing depends on an upstream repo that
has gone quiet.

### Added
- `base/core.yaml`: the always-on core with ES8311 speaker, ES7210 dual mic,
  on-device wake word (`alexa` + `okay_nabu`), the HA Assist pipeline,
  music/announcement mixing with ducking, the 7x WS2812 status ring state
  machine, the three onboard buttons, voice timers and an alarm clock.
- `waveshare-va.yaml`: thin user config. Pulls the core from GitHub at compile
  time, so it is the only file you keep.
- `components/es8311/`: vendored fork of ESPHome's `es8311` adding
  `force_master` + `mclk_multiple`. Origin, credits and the licensing situation
  are in the README.
- `docs/HARDWARE.md`: board pinout and the I2C device map.
- `skill/waveshare-esp32-s3-audio/`: Claude Code skill with pinout + gotchas.
- `scripts/validate.py`: offline YAML check (syntax, substitutions, duplicate
  ids) so a typo does not cost a dashboard round trip.
- `scripts/esplog.py`: stream device logs over the native API.

### Fixed
Bugs carried over from the config this started as:

- **The mic was stopped on every boot.** The `diag_disable_mic` check was
  inverted: with the switch in its default OFF position `on_boot` ran
  `micro_wake_word.stop` + `microphone.stop_capture`. It only ever recovered
  because `on_client_connected` restarted the wake word, so the switch also did
  not actually work, in either direction.
- **"Microphone Mute" did not mute.** It dropped the ES7210 gain to `0.0f`,
  but 0 dB is *unity* gain, not silence. The mic kept hearing the room and only
  the wake-word handler ignored it. It now uses ESPHome's own `microphone.mute`,
  which hands every consumer a zero-filled buffer, so the wake word hears actual
  silence with no I2S restart.
- **A test sound fired on every LED repaint during boot.** A leftover
  `id(play_sound).execute(1, id(wake_word_triggered_sound)); //TEST` sat in the
  `init_in_progress` branch of `control_leds`.
- **Wake word sensitivity did nothing.** The select only set cutoffs on
  `okay_nabu`, while the primary wake word is `alexa`. It now sets both.
- **Mic gain slider promised 42 dB.** The ES7210 caps at 37.5 dB and the driver
  silently clamps, so the top third of the slider was a lie. Range is now
  0 to 37.5 dB in 1.5 dB steps (the chip's real granularity), and the boot value
  in `audio_adc` matches the number entity instead of contradicting it (24 dB vs
  a 32 dB global).
- **The API encryption key was hard-coded in the config.** It now comes from
  `!secret api_encryption_key`.
- **The `time:` block was half-commented-out**, leaving `id: rtc` dangling under
  `platform: homeassistant`. Cleaned up. PCF85063 support is not in this build.
- **Two `on_boot: priority: -100` blocks** ran in an order nobody had chosen.
  Merged into one.

### Changed
- All pins, audio format and the HA-facing values are `substitutions:` with
  documented defaults, instead of literals scattered through the file.
- `${mic_channel_${which_mic}}` nested-substitution trickery replaced with two
  plainly named knobs: `mic_channel` (the I2S slot) and `mic_va_channel` (the
  index handed to Assist). These are genuinely different things and the old
  names implied they were the same one.
- Dropped dead substitutions (`i2s_bits_per_sample`, `i2s_mode_speaker`,
  `rtc_int`, `mic_channel_2`) and the now-unused `mic_gain_saved` global.
- Timezone is a `posix_timezone` substitution rather than a hard-coded `UTC0`.
