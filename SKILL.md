---
name: fivem-ped-workflow
description: Build or fix FiveM / GTA V Enhanced peds and clothing the way Rockstar builds theirs - streamed vs non-streamed peds, freemode addon clothes (ydd / ytd / ymt / shop meta / creaturemetadata), addon peds (yft / ymt / peds.meta), Sollumz drawable dictionaries with an external skeleton, cloth yld, gen9 stream_enhanced, collection natives, and a symptom table. Use when making or packaging addon clothing, an addon or replacement ped, a fursuit or costume on mp_m_freemode_01 / mp_f_freemode_01, "clothes are invisible / purple", "ped T-poses or has no textures", heels, hats that squash hair, or porting a Blender character into GTA slots.
---

# FiveM ped and clothing workflow

Peds and clothes are the same asset family: drawable dictionaries (`.ydd`), texture dictionaries (`.ytd`), a
variation `.ymt`, and a skeleton `.yft`. Clothing is extra drawables on a ped that already exists. An addon ped is a
new name with its own `peds.meta`.

**Rockstar's way is the default.** Dump a vanilla freemode component or a vanilla ped of the same kind before inventing
a structure. Keep Rockstar dumps and other people's meshes out of repos.

A character you will also use in VRChat or Blender is authored as a **master** first (`fursona` skill if installed,
else `blender`). Organic masters use Skin / Metaball / Voxel Remesh (`blender` skill, `references/characters.md`), not
sphere-cone boolean soup. Kemono / fursuit construction (turnaround empties, sockets, follow-me cups, metaball **body**
only) lives there. This skill is the GTA port: cut and bake that master onto freemode slots or onto a donor ped.
Digitigrade costume feet will not match freemode `feet` — port last.

Shared GTA facts (Sollumz export, gen9, Alchemist, texture names): `blender` skill, `references/gta5-sollumz.md`.
Test in game with `fivem-local-harness`. Use the `asset-library` skill (if installed) to find where to keep custom reusable meshes.

Before handback, record the cold-join result and screenshot paths. Remove test resources and close the game.
Run `review-gate` (if installed) and record its checks and render paths for the reviewer named by
AGENTS.md. Run `stop-check` (if installed) and resolve or record any purple, invisible or T-pose result.

**Texture sizes: game defaults.** Use the size vanilla uses for the same kind of asset (check a vanilla one first); no cap of our own.

## Two pipelines

| | Freemode clothes | Addon ped |
|---|---|---|
| Who wears it | `mp_m_freemode_01` / `mp_f_freemode_01` (the player WHIP stores) | A new model name, or a replacement of a vanilla name |
| Mesh | One `.ydd` per slot item | Streamed: a folder of `.ydd` per part. Non-streamed: one `.ydd` |
| Meta | Shop `.meta` as `SHOP_PED_APPAREL_META_FILE` plus a collection `.ymt` | `peds.meta` as `PED_METADATA_FILE` plus the ped's `.ymt` |
| Names | `mp_m_freemode_01_<pack>^jbib_000_u.ydd` | Streamed: `<ped>^uppr_000_u.ydd`. Non-streamed: `<ped>.ydd` |
| Policy | Caret names need `subdir_file_mapping` | Streamed peds need that policy too |
| Face blend, hair fades, tattoos | Keep working | Dropped. Those natives are freemode-only |
| Skeleton | Freemode `.yft`. Sollumz cannot author a player skeleton | Donor `.yft`. Ped YFT ragdoll is unsupported in Sollumz |

Prefer **freemode clothes** for a player costume (onesie, fursuit, uniform). Prefer an **addon ped** for an NPC that
should never be a player, or a full animal that cannot sit on human slots.

Sollumz does not export custom player skeletons. Skin to the freemode or donor bones.

## Vanilla first

Every slot you fill is a vanilla component unless nothing vanilla fits. Export the male and female freemode skeletons
once (`mp_m_freemode_01.yft`, `mp_f_freemode_01.yft` from `streamedpeds_mp.rpf`) and reuse them. Export a nearby
vanilla item of the same slot (a `jbib`, a `berd` mask, a `feet`) and copy its LODs, shaders, and embedded normal /
specular setup.

GTA V already ships a fox mascot ped, `ig_furry` (Drug Wars / `mpchristmas3`). Dump that locally to see how Rockstar
builds a full-body mascot. Do not commit the dump. Measured on Enhanced, all seven drawables together: high 14,970
triangles (`ped.sps`), medium 5,511 and low 1,517 (`ped_default.sps`), 128 bones; diffuse and normal 512, specular 256 on
head, `uppr` and `lowr`, 4 elsewhere.

## Streamed vs non-streamed

Peds use `.ydd`, not `.ydr`.

- **Streamed:** each part is its own `.ydd` (head, uppr, lowr, feet, …). Freemode is streamed. Easier to edit one
  piece. `peds.meta` `IsStreamedGfx` true. Files use the caret prefix.
- **Non-streamed:** every part sits in one `.ydd` plus one `.ytd`. `IsStreamedGfx` false. A mismatch (true on a
  single-file ped) spawns invisible.

All peds keep skeleton data in a separate `.yft`. Import and export clothing with Sollumz **Import External Skeleton**
and that `.yft` beside the `.ydd`. Vertex groups named `UNK.001` mean the skeleton was missing.

## Freemode clothing

Addon clothes add a collection after the game's own items. Replacement clothes overwrite a named vanilla drawable
(`mp_m_freemode_01^feet_007_u.ydd`) and need no `.ymt`.

### Files

| File | Role |
|---|---|
| `.ydd` | One drawable. Numbers `000`, `001`, `002` with **no gaps** |
| `.ytd` | Diffuse only in the ymt. Letters `a`–`z` (26 max). Normal and specular stay **embedded** in the ydd |
| `.ymt` | `CPedVariationInfo`: how many drawables and textures per slot |
| shop `.meta` | `ShopPedApparel`. Without it the collection never loads. Lives next to `fxmanifest.lua`, not in `stream/` |
| `.yld` | Optional character cloth. Same base name as the ydd |
| `mp_creaturemetadata_*.ymt` | Optional. Heel lift and hats that squash hair. Counts as another ymt slot |

### Names

```
mp_m_freemode_01_<pack>.ymt
mp_m_freemode_01_<pack>^jbib_000_u.ydd
mp_m_freemode_01_<pack>^jbib_diff_000_a_uni.ytd
mp_m_freemode_01_p_<pack>^p_head_000.ydd
mp_m_freemode_01_p_<pack>^p_head_diff_000_a.ytd
```

Female uses `mp_f_freemode_01`. Collection name lowercase, unique on the server. Props insert `_p_` between ped and
pack. FiveM maps `a^b` to folder `a` / file `b`.

- `_u` drawables use `_uni` textures (fully covered, no skin).
- `_r` drawables show skin and use a race suffix (`_whi`, `_bla`, `_chi`, `_lat`, `_ara`, `_pak`, …). `propMask` 1
  for `_u`, 17 for `_r`. Wrong pair = purple or broken skin.

### Slots (`SET_PED_COMPONENT_VARIATION` / `SET_PED_PROP_INDEX`)

| Prefix | Id | Slot |
|---|---|---|
| `head` | 0 | Face. Leave it on freemode. Masks hide it |
| `berd` | 1 | Mask / suit head |
| `hair` | 2 | Hair. Bald under a full head |
| `uppr` | 3 | Arms. First person sees this |
| `lowr` | 4 | Legs. A tail mesh can live here |
| `hand` | 5 | Bags |
| `feet` | 6 | Shoes / paws |
| `teef` | 7 | Necklaces |
| `accs` | 8 | Undershirt |
| `task` | 9 | Armor |
| `decl` | 10 | Decals |
| `jbib` | 11 | Tops. A jacket forces a matching `uppr` |
| `p_head` | prop 0 | Hats |
| `p_eyes` | prop 1 | Glasses |
| `p_ears` | prop 2 | Earrings |
| `p_lwrist` | prop 6 | Watches |
| `p_rwrist` | prop 7 | Bracelets |

WHIP's appearance creator saves every component and only those prop slots. A hip-prop tail will not save.

A onesie / fursuit that should swap faces and tail poses: **head** as `berd` (several drawables = expressions),
**body** cut into `jbib` + `uppr` + `lowr` + `feet` so elbows and knees bend. One texture set. Worn as a set. The
master can be two meshes (head, body) with shape keys and a tail chain; this port bakes a few shapes into extra
drawables.

### Manifest

```lua
fx_version 'cerulean'
game 'gta5'

files {
  'mp_m_freemode_01_my_clothes.meta',
  'mp_f_freemode_01_my_clothes.meta'
}

data_file 'SHOP_PED_APPAREL_META_FILE' 'mp_m_freemode_01_my_clothes.meta'
data_file 'SHOP_PED_APPAREL_META_FILE' 'mp_f_freemode_01_my_clothes.meta'
```

Shop meta `dlcName` must match the ymt collection name. `fullDlcName` is `ped_collection`. Tools: grzyClothTool,
Durty Cloth Tool, or a ymt XML converted in CodeWalker. Do not stream `.ymt.xml`.

### Scripts

Addon numbers shift when the game or another pack adds clothes. Use collection natives:

```lua
SetPedCollectionComponentVariation(ped, 11, 'my_clothes', 0, 0, 0)
SetPedCollectionPropIndex(ped, 0, 'my_clothes', 0, 0, true)
```

### Heels, hats, first person, cloth

- Heel height on `feet` writes `creaturemetadata` (game heels use `1`).
- Hair scale on `p_head` squashes hair under a hat.
- Hoods and bulky `jbib` / `accs` / `task` / `teef` take a `_1.ydd` first-person alternate
  (`first_person_alternates.meta`). Masks can keep a rim with a first-person mask model.
- `Hide in First Person` hides the item in FP. Vanilla heads and many hats use it.
- Character cloth (coats, tails, skirts): a `CLOTH` vertex group on the visible mesh, a Character Cloth Mesh proxy
  (≤ 254 verts, one per drawable), pinned at the attachment, exported as a paired `.yld`. Not a Blender cloth bake.
- No extra bones. A tail is pelvis weights, cloth, or a scripted object. Digitigrade walks need new clips, not a
  new skeleton.

### Policy, pools, gen9

- Caret clothing needs `subdir_file_mapping`. Legacy grants it free at `sv_maxclients` 10 or below. Bigger servers
  need it on the Cfx key (Element Club). Enhanced needs a subscribed key; the 10-slot exception does not apply.
- FiveM warns above 16 MiB per streamed file. Tools flag 48 MiB as oversized. Clothes use the sizes vanilla clothes use.
- Enhanced (Nov 2026 patch): about 256 clothing slots. Convert `.ydd` / `.ytd` / `.yft` with Alchemist. Copy `.ymt`
  and `.meta` unchanged. `stream_enhanced/` must be **complete**; when it exists, Enhanced ignores `stream/`.
- Each new `.ymt` (including creaturemetadata) wants one `increase_pool_size` on `MapDataStore` and `MetaDataStore`
  (Cfx maintainer, Nov 2026).
- A closed ymt slot, a missing shop meta, or XML left in `stream/` looks like "nothing shows".

## Addon peds

| File | Role |
|---|---|
| `<name>.yft` | Skeleton / fragment. `peds.meta` `<Name>` matches this |
| `<name>.ymt` | Which drawables exist |
| streamed parts | `<name>^head_000_r.ydd` and matching `_diff_` ytds |
| non-streamed | `<name>.ydd` and `<name>.ytd` |
| `peds.meta` | Clip sets, capsule, personality, `IsStreamedGfx` |

```lua
files { 'peds.meta' }
data_file 'PED_METADATA_FILE' 'peds.meta'
```

Copy clip sets from a donor of the same kind. A human clip set on a dog T-poses. Animal peds need animal
`Pedtype`, capsule, and movement clip set. Replacement of a vanilla name needs no `peds.meta`.

## Sollumz and shaders

- Clothing ydd: import with the matching ped `.yft` (or `.yft.xml`) in the same folder and the add-on preference
  **Import External Skeleton** on Auto. In a script: `preferences.import_settings.dwd_import_external_skeleton =
  "FROM_DIR"`.
- Sollumz 2.8+ writes the binaries itself: `sollumz.export_assets` and `export_ytd` with `target_formats={"NATIVE"}` and
  `target_versions={"GEN9"}` (or `"GEN8"`). Re-import the result and check drawables, shaders and vertex groups. The
  older route still works: CodeWalker XML, `mapscan xml2bin` to gen8, Alchemist to gen9.
- Ped YFTs (ragdoll) are unsupported. Cloth YFTs (props) are a different path.
- Painted fur: `ped.sps` / `ped_default.sps`. Layered shells: `ped_fur`. Hair: `ped_hair_spiked` or
  `ped_hair_cutout_alpha` — diffuse **red** is a tint-ramp coordinate, alpha cuts out at 128. Do not multiply a
  blonde colour over a dark strand map.
- Preview: Sollumz shaders render pink. Swap Principled for the picture only (`blender` skill).

## A costume port from a master

1. Agree the character in stills (`fursona` skill). No GTA files yet.
2. Master: humanoid armature, extra bones for tail / ears / jaw, shape keys on the head, two meshes if the head
   comes off. Plantigrade on freemode `feet` unless the master is locked digitigrade — then FiveM last, and `feet`
   will not match the hock.
3. Bake a few head shapes to `berd` drawables and a few tail poses into `lowr` (or cloth on one tail).
4. Cut the body to `jbib` / `uppr` / `lowr` / `feet`. Skin to freemode bones. `_u` if fur covers skin. Vertices on a
   shared cut line need the same position **and the same weights** in both parts, or the join opens as soon as it bends:
   pose walk, reach and sit before export.
5. Pack, convert gen9, one in-game test of the head first, then the body.

Do not ship a GTA VI mesh, a Workshop port, or a paid base. Visual inspiration is stills. Construction study is a
local vanilla dump.

## Symptom table

| Symptom | Usual cause |
|---|---|
| Nothing in the clothing menu | Shop meta missing from `files` / `data_file`, ymt still XML, or no `subdir_file_mapping` |
| Invisible drawable | Gap in `000`… numbers, ymt count ≠ files, or streamed ped without `^` prefix |
| Purple / missing texture | `_u` with a race suffix, or `_r` with `_uni` |
| Broken skin | `_r` with `propMask` 1. Use 17 |
| Ped invisible | `IsStreamedGfx` true on a one-file ped, or parts not prefixed |
| T-pose | Clip set does not match the skeleton |
| Client crash on join (Enhanced) | Pool sizes, or `stream_enhanced` incomplete |
| First person inside the head | No FP alternate / hide flag on a closed helmet |
| Tail sticks out rigid | No `.yld`, or tail not in the `CLOTH` group |
| File size warning | YTD too big. Deduplicate textures or split the dictionary first. Match any resized texture to a vanilla asset of the same kind. |

Limits and naming checks: [references/packaging.md](references/packaging.md).
