# UltraSmartSaveInstance
- A smart **SaveInstance** that correctly saves any games **the way they look**.

## Usage
```lua
local Params = {
    RepoURL = "https://github.com/wilsonliu2/saving/raw/refs/heads/main/",
    SSI = "saveinstance",
}

local synsaveinstance = loadstring(
    game:HttpGet(Params.RepoURL .. Params.SSI .. ".luau", true),
    Params.SSI
)()

-- Stable capture: game content, unions, and LocalPlayer.PlayerScripts.
local Options = {
    mode = "optimized",
    Decompile = true,
    DecompileIgnore = {},
    DecompileTimeout = 10,
    SaveBytecode = true,
    BytecodeTimeout = 3,

    IgnoreList = { "CoreGui", "CorePackages" },
    IgnoreDefaultPlayerScripts = false,
    IsolateLocalPlayer = true,
    SaveNotCreatable = true,
    NilInstances = false,

    IgnoreDefaultProperties = true,
    IgnoreSpecialProperties = false,
}

synsaveinstance(Options)
```

This captures normal client-visible game content and the LocalPlayer's PlayerScripts
without the extremely expensive full/nil-instance scan. Server-only scripts,
server-only storage, private assets, and properties blocked by the executor cannot
be recovered from the client.

## Lazy-loaded maps

Place saves wait for initial replication, then allow at least 5 seconds for the
map loader to start and require 2 seconds without new parts, models or terrain
instances. After 30 seconds total the saver warns and continues with the current
snapshot. Single-object saves skip this wait.

For a map that starts loading later, add these fields to the Options table above.
Use the name of a boolean Workspace attribute your loader sets to true when
the map is ready. Omit LoadReadyAttribute if your place has no such signal.

```lua
    LoadReadyAttribute = "MapReady",
    LoadTimeout = 90,
    LoadMinWait = 5,
    LoadQuietTime = 2,
```

All times are seconds. Set LoadTimeout to 0 to skip waiting. A quiet interval
can occur between batches. This does not load distant streamed regions, retain
objects that stream out, or detect terrain voxel edits.

<details>
<summary><h3>What's different from the original / Why use this version</h3></summary>

- **Faster, lighter saves** - the file is assembled with a table buffer instead of repeated string concatenation, fixing the `O(n²)` growth that caused "not enough memory" on large games.
- **Terrain `SmoothGrid` / `PhysicsGrid`** are serialized and render properly.
- **Unions render correctly** - Re-enabled `gethiddenproperty` during the save (it was being disabled unconditionally) so the union's `MeshData2` is actually read, and stopped `IgnoreSharedStrings` from dropping the `MeshData2` / `ChildData2` / `PhysicalConfigData` SharedStrings. On executors that can't read union mesh data, unions fall back to a visible bounding-box Part instead of being invisible.
- **Part Color & Size are saved** - uses the official Roblox CDN API dump (other dumps strip the serialized `Color3uint8` / `size` members, which made parts load grey & default-sized).
- **Decals, images & sounds are saved** - the new `Content` DataType (`Image` / `Texture` / `SoundId`) is handled.

</details>

## Credits
- [astralsc](https://github.com/astralsc/UniversalSynSaveInstance) - UniversalSynSaveInstance
- [centerepic](https://gitlab.com/centerepic/ussiprepass) - USSI Prepass
- [lua.expert](https://lua.expert) - Lua(u) Decompiler
