# Review the 0.0.1 alpha changes

Circle Jump Pulse starts from [abmyii’s Ubuntu Touch port at `36722f1`](https://gitlab.com/abmyii/ubports-circle-jump/-/commit/36722f13844b7c7bc6ac21850091f4de21219f1a). The original game is [KidsCanCode’s Circle Jump](https://github.com/kidscancode/circle_jump).

The initial GitHub upload was a source snapshot. It lost the upstream ancestry and the split between the two changesets in the public commit graph. The original local history is available as a [complete Git bundle](https://github.com/SovaDevLabs/circle-jump-pulse/releases/download/v0.0.1-alpha/circle-jump-pulse-0.0.1-alpha-history.bundle).

| Change | Original commit | What to look for |
| --- | --- | --- |
| [Ubuntu Touch port and gameplay changes](0.0.1-alpha.patch#L1) | `0326f9a` | Godot 3.6.2 and source-based Click packaging, pause and retry, aiming guide, and a fix to the limited-ring countdown. |
| [Pulse branding and alpha packaging](0.0.1-alpha.patch#L4246) | `9c53bf2` | Pulse title, icon and default palette, a separate app ID, version `0.0.1-alpha`, and credits for both upstream projects. |

[Read both patches](0.0.1-alpha.patch). The review patch shows textual changes and marks binary file changes. The bundle contains the original commits and binary assets. The release tag and the bundle tip have identical file contents. The browser uploader normalized some executable file modes.

To inspect the history locally, download the bundle and run these commands from its directory.

```sh
git clone -b circle-jump-2.1 circle-jump-pulse-0.0.1-alpha-history.bundle pulse-history
git -C pulse-history log --oneline 36722f1..9c53bf2
git -C pulse-history diff 36722f1..9c53bf2
```
