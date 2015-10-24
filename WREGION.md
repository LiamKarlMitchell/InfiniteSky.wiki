# NPC

Summon NPC Files

```
typedef struct {
  uint unknown; // Type 0 == Point 1 == Area probably.
  uint ID;

  int direction;
  int u1; // In case of area eg monster it is probably like
          // x,y top left, xy bottom right
  int x; // Monster / NPC or maybe point / rectangle?
  int y;
  int z;
  int u2; // Clearly not amount for NPC
} record;

LittleEndian();
uint count;
record records[count] <optimize=false>;
```

# Monster

Summon Monster files.

```
typedef struct {
  uint unknown; // Type 0 == Point 1 == Area probably.
  uint ID;

  int direction;
  int u1; // In case of area eg monster it is probably like
          // x,y top left, xy bottom right
  int x; // Monster / NPC or maybe point / rectangle?
  int y;
  int z;
  int u2; // Clearly not amount for NPC
} record;

LittleEndian();
uint count;
record records[count] <optimize=false>;
```



The spawns are all done in circles.
But we are currently not sure if it is radius or diameter.




You may find this script handy to count the total # of things that would be spawned.



```
//--------------------------------------
//--- 010 Editor v5.0 Script File
//
// File: WREGION Count Amount
// Author: Liam Mitchell
// Revision: 1
// Purpose: Counts the total amount of things in the WREGION and gives a breakdown.
//--------------------------------------
int u1Total = 0;
int i;
for (i=0;i<count;i++) {
   u1Total += records[i].u1;
}

Printf( "Total u1: %d\n", u1Total ); 
```