# FFXIV 7.58h compatibility hotfix

This unofficial build updates the 26 packet opcodes used by FFXIV ACT Plugin 3.0.3.5 for the Global and Korean game clients on build `2026.11.25.0000.0000`. [Lodestone hotfix notes](https://na.finalfantasyxiv.com/lodestone/news/detail/2de3df1d205f860d3bcde4f83cd116539bf09d36)

## Install in ACT

1. Close ACT and FFXIV. Back up `FFXIV_ACT_Plugin.dll` and any `deucalion-1.5.1.distrib.dll` alongside it in your ACT plugin folder.
2. Extract both DLLs from the [hotfix ZIP](../../Releases/FFXIV_ACT_Plugin_3.0.3.5_7.58h.zip) into that folder. Restart ACT and FFXIV.
3. Check that a short combat encounter produces new entries in ACT. To roll back, restore your backup.

The ZIP SHA-256 is `0fc51b583965b026a36d051e129a05b4c8e3593a1581fdc5194ac197f75afeb5`.

## Rebuild

The input is [Ravahn's 3.0.3.5 release](https://github.com/ravahn/FFXIV_ACT_Plugin/releases/tag/3.0.3.5), with ZIP SHA-256 `9e1487831e9b9d89a4452cb75cec4cbef578ab43b2246733eb1ecce03cb28011`. The two tables in `opcodes/` were derived from the [7.58h opcode diff](https://github.com/xivdev/opcodediff/blob/975445ba444a0c06ac36f520ee76b4d7ae6d5a84/diffs/7.58h.diff.json) and cross-checked against the [community hotfix](https://github.com/pnsdh/FFXIV_ACT_Plugin_HotFix/releases/tag/7.58h).

Build the [ActPluginRepack 2.3.4 CLI](https://github.com/pnsdh/ActPluginRepack/tree/6fccd51bc853ad8dffe2d677d8d690e856411e8c) with the .NET 10 SDK. Pass the extracted official plugin and this hotfix's `opcodes/` directory to the CLI. Replace the paths below with absolute paths and use an existing directory for `--root`.

```text
dotnet ActPluginRepack.dll repack --root <workspace> --plugin <official>/FFXIV_ACT_Plugin.dll --out <patched>/FFXIV_ACT_Plugin.dll --opcodes <hotfix>/opcodes --data - --overrides - --signatures -
```

Package the resulting DLL alongside `deucalion-1.5.1.distrib.dll` from the official ZIP. Both embedded tables and the archive contents were verified locally. Windows ACT and in-game parsing still need a live test.
