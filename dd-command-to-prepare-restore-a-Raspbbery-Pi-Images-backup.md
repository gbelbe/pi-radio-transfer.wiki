### Creating a backup image of an SDcard

1. Locate sd card mount point
      diskutil list
should get you something last /dev/diskX


2. Backup SD card image:
      sudo dd if=/dev/disk2 of=~/Desktop/raspberrypi.dmg

### Restoring an SDcard backup image to a SDcard

1. Locate your sdcard
       diskutil list

2. unmount it 
       diskutil unmountDisk /dev/diskX

3. if needed, format your sdcard
       sudo newfs_msdos -F 16 /dev/diskX

4. Restore the image on the disk
       sudo dd if=~/Desktop/raspberrypi.dmg of=/dev/diskX