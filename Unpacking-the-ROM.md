All the files that are needed to translate the game are contained in a PGD encrypted CPK archive named **INSTALL.DNS**. To get to the files it's necessary to extract it from the ROM, decrypt it and unpack it.
## Necessary tools
* [UMDGen](https://www.romhacking.net/utilities/1218/): to extract files from the ROM.
* [pgdecrypt](https://www.dropbox.com/s/m60abir4gbgthr1/pgdecrypt.rar?dl=0): To decrypt the archive. Credit goes to [Belmondo](https://gbatemp.net/threads/pgd-encrypter.432029/)
* [CriPackTools](https://github.com/esperknight/CriPakTools): To unpack the decrypted CPK.

## Steps
1. Open the ROM's ISO file in UMDGen and navigate into **INSDIR**.
2. Right-click **INSTALL.DNS** and select **Extract Selected...**

[[/images/umdGenExtract.png | width=600px | alt=UMDGen Extract Selected]]

3. Extract the file into the folder where you have **pgdecrypt**. The exctracted file is encrypted and needs to be decrypted. To do this we use **pgdecrypt**.
4. Rename extracted **INSTALL.DNS** to **data.bin**.
5. Run **pgdecrypt**. After it closes you should see a new file called **DATA.BIN.decrypt** appear in the folder. There will also be 2 other new files: **header** and **vkey**. Keep these because they will be necessary for repacking.
6. Move **DATA.BIN.decrypt** and **CriPackTools.exe** to some folder where you want to have the unpacked scripts.
7. Open this folder in CMD and run:
```
CriPakTools.exe DATA.BIN.decrypt ALL
```
CriPackTools doesn't show any progress in CMD and unpacking could take a while so be patient.

[[/images/criPackTools.png | width=600px | alt=CriPackTools]]

8. After unpacking is done you should see 10 new folders. Contents of these are explained in [INSTALL.DNS File Structure](https://github.com/kubo25/Diabolik-Lovers-STCM2L-Editor/wiki/INSTALL.DNS-File-Structure).
9. Congratulations you have unpacked all the files necessary to translate the game.