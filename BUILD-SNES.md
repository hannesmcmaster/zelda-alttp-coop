# Rebuild Zelda: A Link to the Past - Co-op, v1.0-rc.1

The source archive in this repository rebuilds the public two-player SA-1 release candidate. Supply your own headerless 1 MiB US revision 0 cartridge image. The public BPS can be used for a separate comparison after the build.

[Download the SNES source archive](v1.0-rc.1-snes-source.tar.xz)

Archive SHA-256 `9b36fa0b427a63de61b753c59286b006beb3c45416a65c9e58af98ca231b00ad`

## Windows build

Use 64-bit Python 3.12, Git, Visual Studio C++ Build Tools with the x64 C compiler and Windows SDK, and the official Asar 1.91 release ZIP. Keep the original Asar ZIP intact. The build checks its SHA-256. These two pinned upstream source checkouts provide the Zelda3 export helpers and the USDASM instruction references used during link validation.

~~~powershell
git clone https://github.com/snesrev/zelda3.git zelda3
git -C zelda3 checkout --detach 45a149d8b4bb8098f53d1009f76e76e7d8b79bbf
git clone https://github.com/spannerisms/usdasm.git usdasm
git -C usdasm checkout --detach bcdd96e96ee092824078754b6192a5b40f1f39ac
~~~

Extract the source archive with `tar -xf v1.0-rc.1-snes-source.tar.xz` and open the resulting `snes-source` directory. From the extracted directory, run the following command with your local paths. Choose a new output filename and allow about 3 GiB of temporary disk space.

~~~powershell
py -3.12 build.py --rom "C:\games\Zelda-USA.sfc" --asar-zip "C:\tools\asar191.zip" --zelda3 "C:\src\zelda3" --usdasm "C:\src\usdasm" --output "C:\games\zelda-coop-1.0-rc-1.sfc"
Get-FileHash "C:\games\zelda-coop-1.0-rc-1.sfc" -Algorithm SHA256
~~~

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| US revision 0 input | 1,048,576 | `66871d66be19ad2c34c927d6b14cd8eb6fc3181965b6e517cb361f7316009cfb` |
| Rebuilt SA-1 release candidate | 8,388,608 | `d261e850055c9c318616442d90f811e3101d7ab013b1b1006aaa78a289781e45` |
| Published BPS | 1,350,475 | `e2fd877f7fa17dc62ba920909e8189ca582302157020682c6e9f1fee2f8e44a1` |

## Source layout

* `project/snes` contains the native multiplayer routines and SA-1 implementation. `project/tools` contains the build and link code. The C policy exporters used in the cartridge build are under `project/snes` and `project/engine`. The engine edits apply to the pinned Zelda3 checkout.
* `native` contains the generated assembler sources for the historical native overlays, in release order. The assembler compiles them against freshly built parents. Where an original instruction is needed, its address lets the build read it from the supplied game.
* `link-inputs` and `project/release-links` contain the symbol index, relocation sites and retained compiler source listings. These distinguish gameplay data addresses from hardware and code addresses. Some filenames reflect the original development workflow.
* `worker-sa1` and `worker-tools` contain the current assembler and build changes that replace older files during the last stage. The asset helper comes from the pinned Zelda3 checkout.
* `revisions` and `worker-overlay` supply the source revisions used at different stages. Each stage checks its output hash. The final output file is written only after the release digest matches.

The build uses temporary files by default. To keep per-stage results, add `--work` with a directory that does not yet exist. The build performs no network downloads.

## Continuing development after restoring this archive

Keep one clean extraction as your reference. Rebuild once with the command above and verify the digest. The rebuild starts from your own US image. It needs no game image or intermediate from an earlier co-op release. Use the specified Git revisions and keep a copy of the third-party tool installers for offline use.

For a new change to the final SA-1 stage, edit the assembly in `worker-sa1` or the matching linker code in `worker-tools`. For a final-stage file inherited from an earlier stage, put an edited copy under the same relative name in the worker directory. Add `--development` to the build command and choose a new output path. This mode permits worker changes and reports the new digest. Earlier stage inputs and outputs remain pinned. Use `--work` to retain the generated source tree, assembler symbols and per-stage receipts. Use Flips with your clean US image as the source and your new output as the target to generate a BPS. Reapply the patch to another clean copy and compare the resulting file to your build before sharing a patch.

The additional `development` tree preserves the editable SNES worktree and testing tools. It is a reference snapshot, separate from the reproducible build inputs. The build uses the files described above. Keep the two copies consistent when preparing another archive. Old local emulator states, measurement logs and ROM-derived files are intentionally excluded. The historical QA scripts expect a populated testing workspace and cannot replay saved sessions from this archive alone.

For a quick check with two controllers, enter Link's house, join with L + R on controller 2 and open and close co-op settings from both controllers. Verify both heart meters after taking damage, check the magic meter after using a rod, then test moving in different directions in a dark room. Check simultaneous sword attacks against multiple enemies and floor changes during the Trinexx fight.
