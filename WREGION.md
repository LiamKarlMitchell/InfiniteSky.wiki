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