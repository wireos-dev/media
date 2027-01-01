# Media

Clips and pictures of [WireOS](https://github.com/wireos-dev/wireos) and
[ViewWire](https://github.com/wireos-dev/viewwire), which their documents
link to. They are kept here, apart from the code, so that a clone of the
code stays small.

A file is named for what it shows and the release it was recorded from,
such as `tour-small-v0_4_0.webp`. A file that a document links to is
never replaced: a new recording gets a new name.

| File | Shows | Recorded with |
|---|---|---|
| `tour-small-v0_4_0.webp` | The home screen, the calculator, the folder of demos, and a card flipped in 3D, at 700 × 525 | `scripts/record.py --clip tour` in `wireos`, at v0.4.0 |
| `tour-small-v0_5_1-dev.webp` | As above, then the Terminal: fastfetch, btop, three themes from its menu, and a larger font, at 700 × 525 | `scripts/record.py --clip tour` in `wireos`, after v0.5.1, before its next release |
| `tour-small-v0_5_1-dev2.webp` | As above, recorded again without the second fastfetch, at 700 × 525 | `scripts/record.py --clip tour` in `wireos`, after v0.5.1, before its next release |
| `tour-small-v0_7_0-dev.webp` | Calendar's month, week, and day, a note whose list is made as it is typed, and the Terminal with fastfetch and two themes from its system menu, at 700 × 525 | `scripts/record.py --clip tour` in `wireos`, after v0.7.0, before its next release |
| `ai-tour-small-v0_9_0.webp` | The agent at work: an app written from one line on the home screen, a day length chart; tomorrow's meetings moved an hour later in Calendar; reminders for a trip in Reminders, after it asks what is needed; and a note typed with its toolbar in Notes, at 700 × 525 | `scripts/record.py --clip ai-tour` in `wireos`, at v0.9.0 |
| `og-ai-tour-v0_9_0.png` | One frame of `ai-tour-small-v0_9_0.webp`, Reminders with the four reminders the agent added, at 1200 × 630, the size of a link's preview, for the home page's `og:image` | Frame 1396 of the recording above, on the bar's color |
| `demo-small-v0_9_2.webp` | The demo of v0.9.2: the agent under Calendar asks before booking a meeting over a dentist and books it an hour later; a theme of the Terminal picked in Settings; a file written with vi in the Terminal; and a countdown timer written from one line on the home screen, at 700 × 525 | `scripts/record.py --clip demo` in `wireos`, at v0.9.2; the countdown timer is from a second recording of its phase, joined on the home screen, and the last 1.4 seconds, a tap of Home, are cut |
| `og-demo-v0_9_2.png` | One frame of `demo-small-v0_9_2.webp`, Calendar with the agent's question about the dentist, the user's answer, and the meeting it booked at 3 pm, at 1200 × 630, the size of a link's preview, for the home page's `og:image` | Frame 420 of the recording above, on the bar's color |
| `stackfall-v0_9_2.png` | Stackfall, a falling-block game that the agent wrote from a description of one paragraph on the home screen, with a pad of arrow buttons beside its well, at 1400 × 1050 | `scripts/test-generated-apps.py` in `wireos`, at v0.9.2, the first of three runs |
| `launcher-background-fuji.jpg` | Mount Fuji over Lake Kawaguchi, with reeds in front, at 8192 × 5464: the background of the launcher's home screen, which the server downloads and checks against its SHA-256, so it is never replaced | A photo by Justin Chuang, under CC BY 4.0, its metadata removed without re-encoding |

## License

[MIT](LICENSE)

Except `launcher-background-fuji.jpg`, a photo by Justin Chuang, which is
under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): it may
be used with its author named.
