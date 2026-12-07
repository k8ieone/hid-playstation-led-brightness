# hid-playstation-led-brightness

Out-of-tree build of the Linux `hid-playstation` driver with DualSense player
LED brightness control.

This branch (`ci`) only holds the automation. The code lives elsewhere:

| Branch | Contents |
| --- | --- |
| `master` | Pristine copies of `drivers/hid/hid-playstation.c` and `drivers/hid/hid-ids.h` from the latest torvalds/linux release. Never commit here. |
| `custom` | `master` plus my changes: the LED brightness patch (one self-contained commit, ready for `git format-patch`), then the DKMS/PKGBUILD packaging, then the docs. |
| `ci` | This branch. Kept as the default branch so that scheduled workflows run. |
| `the-chosen-one` | The original history from before the repository was reorganised. |

`.github/workflows/sync.yml` runs daily. It downloads the two files from the
latest release tag of torvalds/linux, commits them to `master` if they changed,
rebases `custom` onto it in a scratch branch (`custom-next`), builds the module
against the current and LTS Arch kernels, and only then moves `custom`. If the
rebase conflicts or the build fails nothing is published, and an issue is opened
until the next successful run.

The workflow lives here, not on `custom`, because the built-in `GITHUB_TOKEN`
may not push commits that touch `.github/workflows/`, and a rebase rewrites
every commit on `custom`.
