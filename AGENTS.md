
# Project

Java Minecraft mod.

Determine the Minecraft version, mod loader, mappings,
Java version and dependency versions from the build files.

# Development

- Use the existing Gradle wrapper.
- Build with `bash ./gradlew build`.
- Run relevant tests when available.
- Preserve compatibility with the supported Minecraft versions.
- Verify Minecraft and mod-loader APIs against the actual
  dependency versions rather than relying on memory.
- Prefer public APIs over mixins when practical.
- Keep mixins narrowly scoped and compatible with other mods.
- Avoid unnecessary allocations in frequently executed game code.
- Keep client-only code separate from common/server code.
- Do not change dependencies or supported versions unnecessarily.

# Validation

- Inspect compilation errors and fix their root causes.
- Distinguish compilation success from in-game correctness.
- Report any changes requiring manual in-game testing.
- Do not publish artifacts without permission.
