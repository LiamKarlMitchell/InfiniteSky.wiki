#.IMG file formats

The .IMG file format is used extensively in TwelveSky. However there are at least **3 known** types of IMG file formats - **none** of which, are related in structure.

The types are as follows:

###1.IMG Sprite
The first .IMG file type holds **sprite data**. The sprite data is stored in a **DDS format,** and compressed archive in a **zlib archive.**

An example of this format can be found in the **...\TwelveSky1\G03_GDATA\D01_GIMAGE2D\001** directory.

More information on the IMG Sprite format can be found here: **[IMG Sprite Format](https://github.com/LiamKarlMitchell/InfiniteSky/wiki/IMG-File-Format-%28Sprite%29)**

###2.IMG Text
The second .IMG file type holds **text data and game records** such as in game object names, item name, text, item stats etc. The method in which the data within this .IMG format is stored, is currently **unknown**.

An example of this format can be found in the **...\TwelveSky1\G03_GDATA\D01_GIMAGE2D\005** directory.

###3.IMG zip
The third.IMG file type is actually a compressed **zip archive**, and is in **no way related** to the .IMG Sprite format - nor is this file type related to zlib. 

This file type is simply a .ZIP file renamed to .IMG.

An example of this format can be found in the **...\TwelveSky1** directory.