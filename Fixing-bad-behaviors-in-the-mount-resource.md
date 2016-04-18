[PR 4775](https://github.com/chef/chef/pull/4775) reverted a well-intentioned attempt to make the `mount` resource be options-aware. During the investigation some fundamental issues arose:

- Mounted filesystems are not convergent objects. You can't usually modify their attributes without unmounting them, which is essentially destroy+re-create.

- We claim to modify mount options, but it's unclear whether you have to specify the complete list, or if what you specify on the resource gets added to the existing options. In a way it's moot, because...

- ...mount options and their keywords vary immensely across platforms and versions, and there is no hope of accurately tracking them. In other words, we cannot reliably get the current set of options for a mount.

- The resource doesn't distinguish between a mounted filesystem and an entry in /etc/fstab, and in fact tries to manage /etc/fstab directly, and uses it for some of its mounted filesystem shenanigans.


***
## Going Forward

### Mount Behavior
- Add an `unmount_ok` boolean attribute, which defaults to `false`. If this is false, refuse to unmount a filesystem unless the `:umount` (not `:remount`) action is explicitly specified. The CCR then fails-safe, by never implicitly unmounting a filesystem.

### Options Behavior
- We default the `:options` attributes to the string `"defaults"`, which many systems will translate to a reasonable set of defaults.
- If the user sets `:options` to something else, they must specify _all_ the mount options: the `mount` resource will not merge their options with the defaults.