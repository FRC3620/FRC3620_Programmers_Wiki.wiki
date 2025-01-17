# Preparing a thumb drive

1. Connect to roboRIO with putty as user 'admin'. There is no password.

2. Insert the thumb drive you will use as swap space in the roboRIO. **All contents of the thumb drive will be destroyed.**

3. Use the `df` command to see if there are any mounted partitions on the thumb drive. If so, use `umount` to unmount them.

<pre>
admin@roboRIO-3620-FRC:~# <strong>df</strong>
Filesystem           1K-blocks      Used Available Use% Mounted on
ubi1:rootfs             395580    141628    249116  36% /
devtmpfs                124564         4    124560   0% /dev
tmpfs                   125076       152    124924   0% /run
tmpfs                    65040       128     64912   0% /var/volatile
ubi0:bootfs              50128     46876      3252  94% /boot
ubi0:config               2012        84      1792   4% /etc/natinst/share
/dev/sda2              3937324      7832   3729480   0% /media/sda2
/dev/sda3              1762160         4   1762156   0% /media/sda3
admin@roboRIO-3620-FRC:~# umount /dev/sda2
admin@roboRIO-3620-FRC:~# umount /dev/sda3
admin@roboRIO-3620-FRC:~# df
Filesystem           1K-blocks      Used Available Use% Mounted on
ubi1:rootfs             395580    141624    249120  36% /
devtmpfs                124564         4    124560   0% /dev
tmpfs                   125076       152    124924   0% /run
tmpfs                    65040       128     64912   0% /var/volatile
ubi0:bootfs              50128     46876      3252  94% /boot
ubi0:config               2012        84      1792   4% /etc/natinst/share
admin@roboRIO-3620-FRC:~#
</pre>

4. Make sure you have one and only one sd* device. If you have more than one, stop and get a mentor.