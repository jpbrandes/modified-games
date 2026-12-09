# MGS ULTRAWIDE SUPPORT
These steps modify certain code in the file to enable support for Ultrawide. 

- Solution by: https://steamcommunity.com/id/ROCK-ON-LAW
- Post: https://steamcommunity.com/app/287700/discussions/0/5586172045664187890/

To access the game executable, simply go to this directory:

```bash
C:\SteamLibrary\steamapps\common\MGS_TPP\**mgsvtpp.exe**
```

**Step 1.** Open the hex editor and drag mgsvtpp.exe into it (or open with file -> open file)

**Step 2.** Press ctrl+f to open find (or Search -> find) then change Datatype to ""Hex-values"" and search for "39 8E E3 3F"

**Step 3.** "39 8E E3 3F" will be highlighted simply hit the left arrow key until you get to 39 and replace with the value for your aspect ratio. Don't delete or anything just move to 39 and start typing, it will replace as you go. (**5760x1080 = AB AA AA 40** / **3440x1440 = 8E E3 18 40** / **2560x1080 = 26 B4 17 40**)
"**NOTE YOU GOT TO DO REPLACE 3 TIMES**"

**Step 4.** Press ctrl+s to save (or press the floppy disc icon) it will automatically save a backup of the original as mgsvtpp.exe.bak in the original folder.

**Step 5.** ENJOY! 
