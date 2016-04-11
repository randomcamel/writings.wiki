[PR 4775](https://github.com/chef/chef/pull/4775) reverted a well-intentioned attempt to make the `mount` resource be options-aware. During the investigation some fundamental issues arose:

- mounted filesystems are not convergent objects. you can't usually modify their attributes without unmounting them, which is essentially destroy+re-create.

- we claim to modify mount options, but it's unclear whether you have to specify the exhaustive list, or if what you specify on the resource gets added to the existing options. in a way it's moot, because...

- ...mount options and their keywords vary immensely across platforms and versions, and there is no hope of accurately tracking them.

- the resource doesn't distinguish between a mounted filesystem and an entry in /etc/fstab, and in fact tries to manage /etc/fstab indirectly, and uses it for some of its mounted filesystem shenanigans.