# Rebuild Zelda: A Link to the Past - Co-op, v0.1.0-beta.1

The source archive in this repository rebuilds the public two-player SA-1 beta. Supply your own headerless 1 MiB US revision 0 cartridge image. The public BPS can be used for a separate comparison after the build.

[Download the SNES source archive](v0.1.0-beta.1-snes-source.tar.xz)

Archive SHA-256: `749a271f8607e33524bff1dee3081d12b0eea585266d025237de50118eb6f7f8`

## Windows build

Use 64-bit Python 3.12, Git, Visual Studio C++ Build Tools with the x64 C compiler and Windows SDK, and the official Asar 1.91 release ZIP. Keep the original Asar ZIP intact. The build checks its SHA-256. These two pinned upstream source checkouts provide the Zelda3 export helpers and the USDASM instruction references used during link validation.

~~~powershell
git clone https://github.com/snesrev/zelda3.git zelda3
git -C zelda3 checkout --detach 45a149d8b4bb8098f53d1009f76e76e7d8b79bbf
git clone https://github.com/spannerisms/usdasm.git usdasm
git -C usdasm checkout --detach bcdd96e96ee092824078754b6192a5b40f1f39ac
~~~

Extract the source archive with `tar -xf v0.1.0-beta.1-snes-source.tar.xz` and open the resulting `snes-source` directory. From the extracted directory, run the following command with your local paths. Choose a new output filename and allow about 3 GiB of temporary disk space.

~~~powershell
py -3.12 build.py --rom "C:\games\Zelda-USA.sfc" --asar-zip "C:\tools\asar191.zip" --zelda3 "C:\src\zelda3" --usdasm "C:\src\usdasm" --output "C:\games\zelda-coop-beta-1.sfc"
Get-FileHash "C:\games\zelda-coop-beta-1.sfc" -Algorithm SHA256
~~~

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| US revision 0 input | 1,048,576 | `66871d66be19ad2c34c927d6b14cd8eb6fc3181965b6e517cb361f7316009cfb` |
| Rebuilt SA-1 beta | 8,388,608 | `d9eb93bce79f879d364c93e0eb2c1e961e0b762d84d452f9627cea70801e5c54` |
| Published BPS | | `9e639e03c037683c0fb8797cd258f39c35ff9daeff138507160d4c579305c150` |

## Source layout

* `project/snes` contains the native multiplayer routines and SA-1 implementation. `project/tools` contains the build and link code. The C policy exporters used in the cartridge build are under `project/snes` and `project/engine`. The engine edits apply to the pinned Zelda3 checkout.
* `native` contains the generated assembler sources for the historical native overlays, in release order. The assembler compiles them against freshly built parents. Where an original instruction is needed, its address lets the build read it from the supplied game.
* `link-inputs` and `project/release-links` contain the symbol index, relocation sites and retained compiler source listings. These distinguish gameplay data addresses from hardware and code addresses. Some filenames reflect the original development workflow.
* `revisions` and `worker-overlay` supply the source revisions used at different stages. Each stage checks its output hash. The final output file is written only after the release digest matches.

The build uses temporary files by default. To keep per-stage results, add `--work` with a directory that does not yet exist. The build performs no network downloads.
