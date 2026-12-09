# FireSafe (防火强)

Immersive fire-escape training project developed by a four-person student team. This repository provides the supplied **Windows build and Ruihan Liu's graduation report**.

## Download the complete Windows build

[Download FireSafeWindows.zip](https://github.com/lrhtom/fire_saver/releases/latest/download/FireSafeWindows.zip) from the [Releases page](https://github.com/lrhtom/fire_saver/releases/latest). The ZIP contains all 180 original supplied files, including the graduation report and all Unity runtime assets.

Extract the full ZIP into one folder on Windows. Keep `火灾安全技巧.exe`, `UnityPlayer.dll`, `UnityCrashHandler64.exe`, `火灾安全技巧_Data/` and `MonoBleedingEdge/` together, then launch `火灾安全技巧.exe`.

The release also provides `SHA256SUMS.txt` for verifying the archive. Do not use GitHub's automatically generated source-code ZIP as the complete game download: three runtime resources larger than 100 MiB are distributed inside the complete release ZIP instead of Git, because this account's LFS budget is currently exhausted. A plain Git clone therefore needs those three resources from the full ZIP before it can run.

## Graduation report

[Graduation report (DOCX)](https://github.com/lrhtom/fire_saver/blob/main/22190115%E5%88%98%E7%9D%BF%E6%B6%B5_%E6%AF%95%E4%B8%9A%E8%AE%BE%E8%AE%A1%EF%BC%88%E8%AE%BA%E6%96%87%EF%BC%89.docx?raw=true), June 2025, Shenzhen Polytechnic University.

## Team contribution and materials

Ruihan Liu's report identifies his contribution as the escape-drill and escape-tutorial modules, including transition subtitles and success/failure flows. The work includes interactive objects, event-driven guidance and scenario state changes. Other team members contributed the museum, specialist training, modelling and UI design.

The project uses Unity, Unity Visual Scripting and Blender. The supplied material is a compiled distribution with an accompanying report, rather than the full editable Unity project.

## Archive integrity and verification scope

All 180 supplied files are retained byte-for-byte in the complete release ZIP. The Git tree contains the other 177 original files, plus this README, exact-path ignores and byte-preserving attributes. Preparation checks compare all original file paths, sizes and SHA-256 hashes with the ZIP and committed Git files; they do not constitute a new end-to-end play-through on the current machine.

Original third-party components and the report's existing notices remain in place. This repository does not add a new license grant.
