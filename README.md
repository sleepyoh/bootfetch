# bootfetch

A fetch tool for bootc-arch, my own Arch Linux bootc image. bootc's mascot is a seal in a container,
Arch's logo is a peak, and the image is sealed. So the peak is a seal.

![bootfetch in a terminal: a pixel-art seal in a striped crate next to the image, seal and system info](docs/screenshot.png)

One Python file, standard library only. It needs no root and runs no other programs.

```
bootfetch               the page
bootfetch --animate     the seal climbs out of its crate first
bootfetch --wake        wake the seal up (an old image: it dozes off again)
bootfetch --no-logo     only the text
bootfetch --color       colors and logo even when piped
bootfetch --mood MOOD   preview a mood: awake, asleep, alarmed
```

## What the logo says

- **The stripes on the crate** come from the running image's digest, so every build has its own. The
  same stripes mark each image under Deployments.
- **Awake**: all is well.
- **Asleep**: the image is more than 14 days old (`STALE_DAYS`).
- **Alarmed**: the image isn't sealed.

## What SEALED means

All four links hold, each vouching for the next:

1. **SecureBoot**: the firmware only starts signed boot files.
2. **UKI**: bootc recorded that it boots a unified kernel image, so the kernel command line is signed too.
3. **composefs**: the mounted root has the digest that command line names.
4. **verity**: the root is mounted with `verity=require`, so changed files fail to read.

That covers booting. Downloading is the **Updates** line: whether the containers policy
(`policy.json`) makes bootc refuse an image without a valid cosign signature.
