## Build time

To speed up the build time create a separate build partition. 
Deactivate ext4 journaling:

 `root: $ tune2fs -O ^has_journal /dev/SDX1  # replace SDX1 with build partition`

and add these option in fstab:

 `noatime,barrier=0,commit=6000`

