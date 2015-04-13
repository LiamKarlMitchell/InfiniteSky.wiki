The .IMG files in this games `G03_GDATA\D01_GIMAGE2D\` directory are compressed with zlib.

# .IMG File Structure

They have the following structure.

```
unsigned int uncompressedFileSize; // Size of data uncompressed
unsigned int compressedFileSize; // Size of compressed data
BYTE compressedFile[compressedFileSize];
```

# .ddsH structure

Inside this compressed File the game has DDS files with an added Header which we call ddsH.

This ddsH appears to assist the game in loading/drawing the sprite.
If it does not work for the game to load then the game does not load the dds texture.

```
unsigned int width;   // Width and Height of the image inside the dds that we want to show
unsigned int height;  // This of this as the clipped region as DDS files in a power of 2 size.
unsigned int unknown1; // 0x1
unsigned int unknown2; // 0x1
unsigned int compression; // (0x14 DXT1, 0x15 DXT3)
unsigned int unknown3; // 0x3
unsigned int unknown4; // 0x2
char ddsType[4]; // (mismatched in some dds headers)
unsigned int ddsFileSize;
BYTE DDS[ddsFileSize]; // follows and is the size of ddsFileSize
```

Credits to @hobomchob for finding this structure out.


# DDS File

This is just a standard dds file which can be viewed/edited easily.

You can get tools to view and edit DDS file here
http://developer.nvidia.com/object/nv_texture_tools.html

I suggest you use the thumbnail viewer.
Irfan view can also view dds files or there is the viewer in the Direct X SDK.

When using the photoshop plugin for DDS files by Nvidia: (Same applys for GIMP plugin)

When saving DDS textures in photosop, select DXT3 from the drop down, and select the "No MIP maps" radio button under 'MIP Map Generation'.

Make sure your alpha channel in Photoshop has been edited too :)

to get the black outline around the text, duplicate your white text layer and under Layer Effects give it a stroke of 1px, with the the color set to white.

Then simply copy this to the alpha channel

# Game Directorys

Inside `G03_GDATA\D01_GIMAGE2D\` you will find the following kinds of sprites/textures for the game GUI.

|Directory | What is in there|
| --- | --- |
| 001 | GUI |
| 002 | Items |
| 003 | Skills/Actions |
| 004 | Skill Information Popups |
| 005 | Game Data (Technically not .IMG/Graphics just shares the same extension) |
| 006 | Help Screen |
| 007 | Buff Icons |
| 008 | Loading Screens |
| 010 | Effects |

Inside `G03_GDATA\D07_GWORLD` There are Minimap files. 3 zoom levels for each.

Note: In TS2 the Game Data .IMG files were compressed in the same way in TS1 they are uncompressed.


# Tools for working with .IMG

IMGTool
https://www.dropbox.com/s/f477qkrp7ibnxck/IMGTools.rar?dl=0
But it won't work every time it does not generate a ddsH according to your dds.

Convert 2 DDS online.
http://online-converting.com/image/convert2dds/
An online tool for converting png to dds etc.