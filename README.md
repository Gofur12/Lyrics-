# LyricsZymu Mobile 1.3

Reconstruction project for the Minecraft Fabric mod targeting Minecraft 1.21.11.

## Repository status

This repository currently contains initial Gradle scaffolding and reconstruction notes. The decompiled Java source tree, original compiled classes, and mod resources have **not yet been committed** here.

The Java source archive was produced separately from the supplied mod archive using Vineflower 1.12.0. Decompiled source may contain intermediary Minecraft identifiers (for example, `class_310`) and is not guaranteed to compile without mapping migration and fixes.

## Target environment

- Java 21
- Minecraft 1.21.11
- Fabric Loader and Fabric API versions are provisionally recorded in `gradle.properties`.
- Loom version is provisionally recorded in `build.gradle`.

## Build status

A clean Gradle build has **not** been verified. Dependency/plugin versions and mappings must be validated, then the source and resources added before a meaningful build can be run.

See [BUILD-NOTES.md](BUILD-NOTES.md) for the next required steps.
