## Necessary tools
* [UMDGen](https://www.romhacking.net/utilities/1218/): To create a new ROM ISO.
* [pgdecrypt](https://www.dropbox.com/s/m60abir4gbgthr1/pgdecrypt.rar?dl=0): To encrypt the new archive. Credit goes to [Belmondo](https://gbatemp.net/threads/pgd-encrypter.432029/)
* [CPKTools](http://www.mediafire.com/file/osutzusowu5m6h8/): To create a new archive.

## Repacking the ROM
All translated script files have to overwrite their original japanese counterparts and no new files should be added for the repacking to succeed.

1. Run CPKTools and in the bottom section select the folder which contains all the unpacked files and the translations.
2. Set all the settings according to this image.

[[/images/cpkTools.png | alt=CPKTools settings]]

3. For save path select the folder with pgdecrypt and save the file as **data.cpk**.
4. Click build. Building the CPK archive might take a while.
5. Run pgdecrypt. Make sure that that its folder contains **vkey** and **header** files created during unpacking.
6. After pgdecrypt is done you should see a new file named **DATA.cpk.encrypt** appear.
7. Rename this file to **INSTALL.DNS** (case sensitive).
8. Run UMDGen and open the original ROM ISO.
9. In UMDGen navigate to **PSP_GAME/INSDIR**.
10. Drag and drop **INSTALL.DNS** from pgdecrypt directory into UMDGen and replace the original file.
11. In UMDGen select **Save** as uncompressed. Creating a new ISO might take a while.
12. Congratulations you created a new ROM with translations.

**Warning:** When running a new ROM don't load emulator save states from older ROM versions. The file changes will cause the emulator to crash (at least in PPSSPP).

<sup>I totally don't know anyone who spent multiple hours looking for errors because of it.</sup>