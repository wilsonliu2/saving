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

-- Maximum client-visible capture, including LocalPlayer.PlayerScripts.
local Options = {
    mode = "full",
    Decompile = true,
    DecompileIgnore = {},
    DecompileTimeout = 30,
    SaveBytecode = true,
    BytecodeTimeout = 30,

    IgnoreList = {},
    IgnoreDefaultPlayerScripts = false,
    IsolateLocalPlayer = true,
    IsolateLocalPlayerCharacter = true,
    IsolateStarterPlayer = true,
    SavePlayerCharacters = true,
    SaveNotCreatable = true,
    NilInstances = true,

    IgnoreDefaultProperties = false,
    IgnoreSpecialProperties = false,
}

synsaveinstance(Options)
```

This captures everything the client and executor can read. Server-only scripts,
server-only storage, private assets, and properties blocked by the executor cannot
be recovered from the client.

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
