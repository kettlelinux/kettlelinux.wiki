Most Steam games are x86-64 code, which Kettle runs with FEX. Some aren't: FNA, XNA and MonoGame games are written in .NET, and only the libraries around their code are x86-64. For those, Kettle can run the game's own code natively on ARM64, with no emulation.

## Turning it on
In Game Mode, open **Quick Access > Game Settings** for the game. When its engine allows it and Steam installed the Linux build, Game Settings offers **Run natively on ARM64**. Turning it on adds `kettle-native` to the game's launch options; turning it off takes it out again. Any game it can't run natively starts as before.

| Game built as | Runs on | Tested |
|---|---|---|
| .NET Framework (FNA, XNA, MonoGame on Mono) | Mono, with ARM64 builds of SDL3, FAudio and FNA3D | Terraria |
| .NET Core / 5 and newer (MonoGame and other .NET games) | .NET 10 | Stardew Valley |

The games still connect to Steam, through Kettle's own ARM64 Steam API library, which passes their calls to Steam's ARM64 client; Steam's overlay and Steam Input work in them.

How it works: [docs/NATIVE-GAMES.md](https://github.com/kettlelinux/kettlelinux/blob/main/docs/NATIVE-GAMES.md).
