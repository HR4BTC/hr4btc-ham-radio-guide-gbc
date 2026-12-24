# Bitcoiner's Guide to Getting a US Ham Radio License

**Get on the air!**

An animated, fully narrated HR4BTC guide for the Game Boy Color that helps Bitcoiners learn how to get their amateur radio license and make their first on-air contact.

**Free amateur radio education.** This guide is available at no charge for individual learners, radio clubs, instructors and community study groups. Use it to help others get licensed and get on the air. Reviews, demonstrations, videos and streams are welcome, including monetized content and use in paid educational venues.

<p align="center">
  <img src="screenshots/title.gif" alt="Animated title screen with the purple ostrich at the radio" width="320">
</p>

The complete presentation runs directly from the cartridge ROM, including the narration. No separate audio file, internet connection or companion app is required.

## Download and play

**[Download the v1-0 Game Boy Color ROM](HR4BTC_US_Ham_Radio_License_Guide_v1-0.gbc)** — 4 MiB.

- **Game Boy Color:** Load the ROM using a compatible flash cartridge that supports CGB-only MBC5 games and 4 MiB ROMs.
- **ModRetro Chromatic:** Enjoy the guide on the Chromatic using a compatible Game Boy Color flash cartridge.
- **Game Boy Advance:** Use a compatible Game Boy Color cartridge or GBC flash cartridge in the GBA's native GB/GBC mode.
- **Emulators:** Open the `.gbc` file in a Game Boy Color-capable emulator with sound enabled and playback at normal speed.

The guide is made for original Game Boy Color hardware and the ModRetro Chromatic. It is a Game Boy Color-only ROM, not a monochrome Game Boy or native GBA program. The original hardware's wave-channel audio delivers a classic low-fidelity listening experience.

### Sideband-style voice feature on select emulators

Certain emulators unlock a special sideband-style voice experience, giving the narration the distinctive sound of an amateur radio operator heard over a single-sideband (SSB) radio transmission. It's a fitting audio experience for a guide about getting on the air!

This alternate voice character has been reported when using Goomba Color on a GBA flash cartridge. The sound of the narration varies depending on how the emulator or hardware reproduces the ROM's audio. No additional audio files or separate downloads are required.

## Screenshots

<p align="center">
  <img src="screenshots/chapter.gif" alt="Animated chapter selection screen" width="245">
</p>
<p align="center">
  <img src="screenshots/technician.gif" alt="Technician class license slide" width="245">
</p>

*Animated previews of the ROM artwork, enlarged from 160 × 144 pixels.*

## User guide

At the title screen, choose **START** to watch the guide from the beginning or **SELECT A CHAPTER** to jump to a topic. After a brief black transition, narration begins and the slides advance automatically. When the presentation ends, the title screen returns.

| Button | Action |
| --- | --- |
| D-pad | Move between menu selections |
| A or START | Confirm the highlighted option |
| Left / Right | Change pages in chapter selection |
| B | Return from chapter selection or resume from pause |
| START during playback | Pause the presentation |

### Pause menu

- **Resume:** Continue where you stopped.
- **Return to Title:** Return to the main menu.
- **Go to Chapter Selection:** Choose another topic.
- **Skip Back 15 Seconds:** Rewind and resume automatically, including across slide boundaries.

### Chapters

The full presentation lasts approximately 9 minutes and 52 seconds.

| Start | Chapter |
| --- | --- |
| 00:00 | Introduction |
| 00:07 | HR4BTC's Mission Statement |
| 00:44 | Topics |
| 01:08 | License Types |
| 01:30 | Technician Class License |
| 02:32 | General Class License |
| 03:23 | Amateur Extra Class License |
| 04:05 | Test Preparation |
| 05:55 | Registering with the FCC |
| 07:07 | Finding a Test Site |
| 07:43 | Taking the Test |
| 09:04 | After the Test |

The Taking the Test chapter includes a Test Results slide.

## Release information

| Feature | Specification |
| --- | --- |
| Public version | v1-0 |
| Platform | Game Boy Color (CGB-only) |
| Cartridge type | MBC5, 4 MiB, no save RAM |
| Display | 160 × 144 pixels |
| Content | 12 chapters, 13 illustrated presentation screens |
| Narration | 8,192 Hz, 4-bit mono PCM |
| ROM size | 4,194,304 bytes |

The original ROM was preserved byte-for-byte for this public release. The [SHA-256 checksum](SHA256SUMS.txt) can be used to verify your download. From the repository directory, Linux users can run `sha256sum -c SHA256SUMS.txt`; on macOS use `shasum -a 256 -c SHA256SUMS.txt`. In Windows PowerShell, run:

```powershell
Get-FileHash -Algorithm SHA256 .\HR4BTC_US_Ham_Radio_License_Guide_v1-0.gbc
```

Compare the resulting hash with the one in the checksum file.

Focused functional and animation checks passed during development. Full-duration audio playback on physical hardware and all emulators has not been verified for this public package.

## License

Free to download, play and share the unmodified ROM. Educators, amateur radio clubs and event organizers may use the guide and distribute it free of charge, including at paid courses and venues. Reviews, demonstrations, gameplay videos, livestreams and monetized content are expressly welcome. Personal cartridges and free educational giveaways are also permitted.

Selling the ROM or charging for copies or physical cartridges requires prior written permission from HR4BTC. Earning income from teaching, admission, sponsorships, advertising, reviews or streams does not require permission merely because the guide is featured or distributed free of charge.

See [LICENSE.md](LICENSE.md) for full terms.

## Feedback

We welcome feedback about your experience with the guide, including which consoles, emulators and flash cartridges bring the narration to life. If you've discovered the sideband-style voice feature on your setup, we'd love to hear about it! Share your findings on GitHub, including the console or emulator, flash cartridge (if applicable), and a description of your experience.

This guide is introductory educational material, not an official FCC exam course. Confirm current licensing requirements, exam procedures and question pools with the appropriate official sources before sitting an exam or transmitting.

An independent HR4BTC project for Game Boy Color. Not licensed by or affiliated with Nintendo.
