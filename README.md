# TOH Alert for SDR# — preview 0.2.0

A top-of-hour reminder for SDR# 1922 Beta on Windows x64 / .NET 10. Choose how many minutes and seconds before each hour to alert, using a solid red visual indication, an audible sound, or both.

## Install and use

1. Close SDR# and extract the **preview ZIP** into the folder containing `SDRSharp.exe`.
2. Keep one DLL at `Plugins/SDRSharp.TOHAlert/SDRSharp.TOHAlert.dll`. Store backups outside SDR# and its Plugins folders.
3. Open **Menu → Plugins → Navigation : TOH Alert**.
4. Open **Options…**, choose the hour basis and lead time. Use **Hours / Days…** to limit when alerts may fire, then check **Enabled**. Use **Test alert** to confirm the result.

First-use defaults are one minute before UTC TOH, with visual and audible alerts selected. Scheduling starts disabled. Preferences, including Enabled, are saved on normal SDR# exit.

The compact panel has Enabled, a large status/alert banner, Test, Dismiss, Options, **Hours / Days…**, a schedule summary, and the next target date/hour. Options can be collapsed after setup. The panel uses SDR#'s normal docking and tab stacking.

## Choose alert hours and days

Open **Hours / Days…** to select any of the 24 hours and seven weekdays. Hours use a 24-hour clock in the selected **UTC** or **PC local** basis. The editor stages changes until **Save**; **Cancel** keeps the previous schedule.

Shortcuts include **All hours**, **None**, **Night hours (18–08)**, **Every day**, **Mon–Fri**, and **Sat–Sun**. The night shortcut selects TOHs from **18:00 through 08:00, inclusive**. Edit individual boxes to suit your DX session. It is a fixed clock-hour selection, independent of sunrise and sunset.

**The filter applies to the hour being announced, not the earlier alert time.** For example, Monday 00:00 with a one-minute lead alerts Sunday at 23:59. Day selections apply separately to each target hour; a Friday-night session continuing into Saturday needs the desired Saturday hours selected too. Unselected daytime hours do not generate either audible or visual scheduled alerts.

Selecting no hours or no days suspends scheduled alerts and displays **No alert hours/days selected**. Manual **Test alert** and **Preview sound** still work. Existing installations retain all hours/every day until configured; upgrading does not silently change a previous schedule. The docked summary always shows the selected hours/days and basis.

## Timing

- **Before TOH:** 0–59 minutes plus 0–59 seconds. This marks the start of playback, not the end of the clip. Zero alerts at the hour itself.
- **Hour basis:** UTC, or the PC's configured local time zone. Local scheduling accounts for its DST rules and fractional-hour offsets. For example, local :00 can differ from UTC :00 in a half-hour or quarter-hour zone.
- **Next TOH:** the next allowed date/hour, with its UTC offset. The alert occurs the configured lead time before that target. Hours and days may be skipped until the next selected slot.

This is a **live computer-clock reminder**, independent of the tuned station and of IQ recording timestamps. It works while SDR# is open, even if the radio is stopped. It does not wake the PC, launch SDR#, tune the receiver or start a recording.

Enabling after an hour's lead deadline arms the following hour. A target hour alerts once per running plugin instance. The timer tolerates short UI delays, but skips stale reminders after sleep, a large clock jump or a UI pause longer than five seconds. A backward clock change does not immediately repeat a previously alerted hour. SDR# and the PC must be awake and responsive for timely alerts. Changing the PC time zone while SDR# is running should be followed by reselecting the hour basis or restarting SDR#.

With filters, “following hour” means the next selected target whose lead deadline has not passed. PC-local scheduling skips nonexistent spring-DST hours; a weekly slot in the missing hour advances to the following week. Both distinct occurrences of a selected repeated autumn hour may alert once each. UTC hours do not repeat at local DST changes.

## Visual alert

**Red visual alert** changes the large panel banner to solid red with white text for the selected **Show for** duration (3–120 seconds). It does not flash. Text accompanies the color indication.

**Also show a small alert window** displays a red reminder above other windows without taking keyboard focus. It remains visible when the plugin panel is hidden behind another docked tab. Dismiss it early with **Dismiss / stop sound** or the reminder's Dismiss button.

The semantic red banner uses fixed red/white alarm colors in either SDR# theme; ordinary controls retain the host theme.

The VDK has no documented public operation for selecting a particular plugin's docked tab. This preview leaves dock layout and tab selection under the user's control; it uses the optional reminder window to make a hidden visual alert visible.

## Sound library and preview

Open **Options… → Sound group** and choose **Voices**, **Sounds**, or **Custom**. Select a clip, then press **Preview sound** to hear it. Changing a selection stays silent; it does not automatically play the clip.

- **Voices:** Bea, Chi, Karl, Kendis, Lawrence, Loyd, Peter and Rachel.
- **Sounds:** Abandon Ship, Accepted, Achievement, Airy, Beep, Bell, Chime, Countdown, Down Chime, Glassy Chime, Marimba, Police and Red Alert.
- **Starter tones:** the existing Two-note chime, Short beeps and Rising bells are also retained under Sounds.
- **Custom:** your own imported PCM WAV.

The 21 supplied clips are embedded in the DLL, so no separate sound-library folder or external player is required. The supplied MP3s were decoded to 16-bit PCM at their original sample rates/channel counts, without level normalization or manual trimming. Source files are unchanged. Voice wording is pre-recorded; changing the lead time does not rewrite it.

**Preview sound** auditions only the selected audio. It works with scheduled alerts disabled and with Audible alert unchecked. **Stop preview** stops it immediately; otherwise it finishes at the clip's duration. Previewing does not show the red banner/popup, rearm the schedule or consume an hourly reminder. Selecting a different clip stops an existing preview. An alert takes priority over a preview; dismiss an active alert before starting another preview.

**Audible alert** controls sound for hourly alerts. **Test alert** tries the full selected notification, including its visual options, without consuming the next scheduled hour. It also works while scheduling is disabled. **Dismiss / stop sound** ends an alert or preview immediately. The normal alert hold still limits playback of a long custom alert sound.

Playback uses Windows' default sound output through [SoundPlayer](https://learn.microsoft.com/en-us/dotnet/api/system.media.soundplayer?view=net-10.0), separately from SDR#'s demodulated audio. Use the Windows mixer/default output to adjust the audible level and try Preview on the intended headphones/speakers. Audible alerts and previews can be included in an external recording that captures that Windows output device. They are not inserted into SDR#'s audio or IQ buffers.

## Custom sound files and upgrades

Choose **Choose custom WAV…** to import an uncompressed 8-bit or 16-bit mono/stereo PCM WAV, up to 16 MiB. Custom MP3 and floating-point/compressed WAV are not supported in this preview; the bundled MP3 originals have already been converted for you.

Imported audio is copied into the plugin's own `Sounds` subfolder with a content-derived filename. The original file is unchanged. Keep that subfolder when moving your configured plugin to another installation. Import needs write permission to the plugin folder. A rejected import reports an error while leaving the previous valid sound available. Personal custom files are excluded from the distribution ZIP.

The 0.1.0 starter/custom selections migrate automatically. New selections are saved by a stable sound key, so category ordering does not change the chosen clip after restart. Replace the existing DLL when upgrading and retain any personal `Sounds` folder.

## Preview validation

See `VALIDATION.json` for the tested DLL and actual native SDR# results. The 0.2.0 checks exercise hour/day masks against an independent local-calendar calculation across UTC, Central, half-hour, quarter-hour and Lord Howe time zones; overnight lead boundaries, weekly spring-DST skips, autumn repeats, sleep/clock changes, editor shortcuts, empty selections, manual Test and actual restart persistence. The sound library and playback implementation are unchanged from 0.1.1; earlier all-clip/preview/custom-import testing is historical evidence, not a repeated acoustic test of this DLL.

Sound files were validated and preloaded with Windows SoundPlayer; native preview/stop and automatic completion paths were exercised. Acoustic output, headphone/speaker selection, screen-reader announcement behavior and long unattended sessions still need user testing. A prompt visual alert is provided without relying on the hidden tab being selected.

## Source

The **source ZIP** is for developers. Place `TOHAlert` beside `lib` in Airspy's VDK, follow its runtime setup instructions for `TOHAlert/sdrsharp`, then run `dotnet build -c Release` with the .NET 10 SDK. The source ZIP includes the 21 converted WAV resources and their provenance manifest under `Audio`, so building requires no MP3 converter. No SDR# runtime, reference binaries, receiver configuration, personal custom audio or development probes are included. The VDK license is retained for the template-derived code.
