The mod system allows you to replace dynamically loaded files by putting the replacement on the file system at a specific path.

**.csv**, **.resjson** and **.json** files **support partial modification**. So you can add a new row, or modify any value (even one cell) without changing the entire file.

For example, you can increase the attack range of an Agi skill, another modder can increase its damage, and your changes will not conflict.

# Configuration
All changes are **turned on by default**. To change them you need to edit the [configuration file](https://github.com/Albeoris/Memoria.Persona5T/wiki/Features-Assets.cfg).

# File System Structure 

By default, the game will look for mods in the `%StreamingAssets%/Mods` folder

This directory should contain folders with mod names. For example: `Albeoris - One button to rule them all`

Folders are sorted by name. The higher the folder, the less important the changes you make are considered - on a collision, a mod from the next folder can override resources from previous mods. You can use this to sort mods with conflicting changes.

If the game is installed in `C:\Games\Persona 5 Tactica` and we want to make changes to the `Databases\Data\SkillDatabase_UZCOWU_U1Q6SM.csv` file (use [export](https://github.com/Albeoris/Memoria.Persona5T/wiki/Features-Assets.cfg) to extract files and getting the correct folder structure), then the modified file should be located along the path `C:\Games\Persona 5 Tactica\Persona 5 Tactica_Data\StreamingAssets\Mods\Albeoris - One button to rule them all\Databases\Data\SkillDatabase_UZCOWU_U1Q6SM.csv`
* `C:\Games\Persona 5 Tactica\Persona 5 Tactica_Data\StreamingAssets\Mods\` is the path specified in [configuration file](https://github.com/Albeoris/Memoria.Persona5T/wiki/Features-Assets.cfg).
* `Albeoris - One button to rule them all` - mod name
* `Databases\Data\SkillDatabase_UZCOWU_U1Q6SM.csv` - the name of the modified file

# Naming of CSV
Pay attention to the two checksums at the end of some file names, such as databases: SkillDatabase_**UZCOWU**_**U1Q6SM**.csv
* The first checksum describes the set of columns that are present in the database.
* The second checksum describes all the data in the database.
* To load your mods, their names must contain correct checksum data:
1. SkillDatabase_UZCOWU.csv - will be applied if set of column has not been changed
2. SkillDatabase_UZCOWU_U1Q6SM.csv - will be applied if any data has not been changed
If you don't care about changes that developers may make, prefer using the first naming option with 1 checksum.

# Partial CSV

### Change certain cell
We want to change `Range` of skills Eiha/Eiga from 4/5 to 10/20.

Example: SkillDatabase_UZCOWU.csv
```
@Sheet; @Index; Range;                                                                                                                               
Main  ;     87;    10; # Eiha
Main  ;     88;    20; # Eiga
```

Logs:
```
[Info   :Memoria IL2CPP] [Mod] Applying mods to database pack 028CB7AD (Data) of type Game.Common.CommonResource+DatabasePack.
[Info   :Memoria IL2CPP] [Mod] Merging data from %StreamingAssets%\Mods\MyTestMod\Databases/Data/SkillDatabase_UZCOWU.csv
[Info   :Memoria IL2CPP] [Mod] Changed row [87].  Range (4 -> 10)
[Info   :Memoria IL2CPP] [Mod] Changed row [88].  Range (5 -> 20)
```

### Add new entries
To add new entry you must specify all column values:

Example: CharaEmoDatabase_44PY1H_RN13GV.csv
```
@Sheet;@Index;EmoId;EmoLocateId;
Main;20231226;170;2
```
Logs:
```
[Info   :Memoria IL2CPP] [Mod] Merging data from %StreamingAssets%\Mods\MyTestMod\Databases/Data/CharaEmoDatabase_44PY1H_RN13GV.csv
[Info   :Memoria IL2CPP] [Mod] Added new row: Main; 20231226; 170;2.
```

### Remove existing entry
We want to remove entry with id `19`

Example: CharaEmoDatabase_44PY1H_RN13GV.csv
```
@Sheet;@Index;
Main;-19;
```
```
[Info   :Memoria IL2CPP] [Mod] Merging data from %StreamingAssets%\Mods\Albeoris\Databases/Data/CharaEmoDatabase_44PY1H_RN13GV.csv
[Info   :Memoria IL2CPP] [Mod] Removed existing row [19]. Main; 19; 160;1;.
```