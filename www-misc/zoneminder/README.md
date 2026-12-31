# ZoneMinder: open upstream pull requests and local fixes

Each patch is either one ZoneMinder pull request that upstream has not merged
yet, squashed into a single diff, or a local fix. The first lines of each file
say which.

There are none at present. 0040 (Montage: a single monitor in fullscreen keeps
its aspect ratio) was merged upstream as
[#9276](https://github.com/ZoneMinder/zoneminder/pull/9276) and is in master
`e08deb194`, the commit `zoneminder-1.39.65_pre20261231` builds.

The overlay's master ebuilds carry the open pull requests themselves, in
`www-misc/zoneminder/files/master-security`: as of 2026-12-31
[#9367](https://github.com/ZoneMinder/zoneminder/pull/9367) and
[#9369](https://github.com/ZoneMinder/zoneminder/pull/9369). Don't add those
here too: the build would apply them twice and fail.

## Which builds

A patch added here should apply to the commit the newest snapshot builds.
9999 builds master too, so it applies there until upstream changes the same
lines. Don't use this directory on 1.38 hosts or older snapshots: the build
would fail.

## Dropping a patch

When a PR is merged, drop its patch. To check against an upstream checkout,
`git apply --check -R <patch>` succeeds when the change is already there.
