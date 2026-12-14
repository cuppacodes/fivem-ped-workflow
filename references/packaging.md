# Packaging notes

Facts for addon clothing and peds that do not belong in the main flow. Tools (grzyClothTool, Durty Cloth Tool, YMT
Creator) write the XML; CodeWalker (or equivalent) writes the binary `.ymt`.

## Shop meta

```xml
<ShopPedApparel>
  <pedName>mp_m_freemode_01</pedName>
  <dlcName>my_clothes</dlcName>
  <fullDlcName>mp_m_freemode_01_my_clothes</fullDlcName>
  <eCharacter>SCR_CHAR_MULTIPLAYER</eCharacter>
  <creatureMetaData>mp_creaturemetadata_m_my_clothes</creatureMetaData>
  <pedOutfits />
  <pedComponents />
  <pedProps />
</ShopPedApparel>
```

`dlcName` hashes must match the ymt `dlcName`. A one-gender pack gets one meta. Creature metadata can be named even
when the file does not exist.

## Ymt header

`availComp` is 12 numbers, one per component: index into `aComponentData3`, or `255` if this pack has none of that
slot. `propMask` 1 = plain `_u`, 17 = skin `_r`. Texture letters map to `aTexData` in order. `ownsCloth` true only
with a `.yld`.

Drawable numbers are list positions. A gap in source files closes up and later items get new numbers.

## peds.meta (trimmed)

`<Name>` = yft basename, lowercase. One entry per ped. Duplicates across resources: last load wins. Keep the full
vanilla-shaped entry from a working donor; only change what you understand.

## What not to commit

Rockstar dumps, escrowed packs, paid bases, GTA VI extracts, Mixamo (its terms ban ML/training use). CC-BY meshes
used as study refs stay out of this skill repo; credit them in the project that uses them.
