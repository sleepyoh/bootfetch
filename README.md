# bootfetch

A fetch tool for [bootc-arch](https://github.com/sleepyoh/bootc-arch), my own Arch Linux bootc image,
which includes it. bootc's mascot is a seal in a container, Arch's logo is a peak, and the image is
sealed. So the peak is a seal.

![bootfetch in a terminal: a pixel-art seal in a striped crate next to the image, seal and system info](docs/screenshot.png)

One Python file, standard library only. It needs no root and runs no other programs.

```
bootfetch               the page
bootfetch --animate     the seal climbs out of its crate first
bootfetch --wake        wake the seal up (an old image: it dozes off again)
bootfetch --no-logo     only the text
bootfetch --color       colors and logo even when piped
bootfetch --mood MOOD   preview the seal's mood: awake, asleep, alarmed (the checks stay real)
```

## The seal's mood

The seal shows how the image is doing:

| The seal is | Because |
|---|---|
| **Awake** | All is well: the image is sealed and fresh |
| **Asleep** | The image is more than 14 days old, time to update (`STALE_DAYS` in the script) |
| **Alarmed** | The image isn't sealed: at least one of the checks below failed |

The **stripes on its crate** come from the running image's digest, so every build has its own. The
same stripes mark each image under Deployments.

## What SEALED means

Sealed means that what's running is the image as it was built, from the firmware to the files. The
word isn't just printed: bootfetch checks four things on the running system every time, and all four
have to pass. If one fails, it gets a red ✗, the page says NOT SEALED and the seal is alarmed.

| Check | What it means | Where bootfetch reads it |
|---|---|---|
| **SecureBoot** | The firmware only starts signed boot files | The firmware's own Secure Boot setting |
| **UKI** | The kernel and its command line are one signed file, so neither can be swapped | bootc's record of how it installed the image |
| **composefs** | The mounted system is the one that command line names | The digest on the kernel command line, compared with the mounted root |
| **verity** | A file that was changed on disk fails to read | The options the root is mounted with |

Each check builds on the one before it, so together they cover everything from power-on to the files
in `/usr`. bootfetch reports what the running system says about itself. The protection comes from the
firmware and the kernel, not from bootfetch.

### Updates

Sealed is about the image you're running. The **Updates** line is about the next one: whether bootc
refuses an image without a valid signature. It's read from the containers policy (`policy.json`).
