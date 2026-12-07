# Build and reconstruction notes

## Current state

This repository is being reconstructed from the supplied compiled mod archive. Decompiled Java is not equivalent to original authoring source: comments, names, formatting, and some generic/signature information may be missing.

## Known blockers

- Decompiled Minecraft references may still use intermediary identifiers such as `class_310`.
- Mixin targets, descriptors, access wideners, and generated metadata must be checked against the exact Minecraft/Fabric mappings.
- Gradle dependency/plugin versions are provisional scaffolding and have not been validated by a clean build in this repository.
- The original mod resources and `fabric.mod.json` must be committed alongside `src/main/java` before a meaningful build can be attempted.

## Required verification

1. Add the decompiled `src/main/java` tree and original resources.
2. Confirm `fabric.mod.json` entrypoints, mixin config, and access widener paths.
3. Migrate intermediary names consistently to the selected Yarn mappings.
4. Run `./gradlew clean build` with JDK 21 and resolve compiler/mixin errors.
5. Test the resulting JAR in Minecraft 1.21.11 with the intended Fabric Loader and API versions.

Do not treat a successful decompilation or a successful Gradle configuration as proof that the mod builds or runs.
