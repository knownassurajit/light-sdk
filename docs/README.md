# Light SDK Docs

Technical guides for building and signing tools for Light Phone III.

## Topics

- [Navigating this repository](repo)
- [Overview of Light primitives (tool building blocks)](../sdk/client)
- [Declaring tool metadata (name, version, etc.)](tool_metadata)
- [Tool signing and trust statements](tool_signing)
- [Using the LightOS Emulator](system_app)
- [Installing tools locally](sideloading)
- [Allowing users to transfer files using the Tool Manager](tool_manager)
- [Letting users back up your tool's data](backups)
- [Why parts of the SDK are built the way they are](design_decisions)

## Quick reference

- Create a tool by editing `tool/lighttool.toml` and its `HomeScreen.kt`.
- Configure an Android Virtual Device by following the [system app guide](system_app).
- Check the dependency allowlist in `plugin/src/main/kotlin/com/thelightphone/plugin/LightSdkPlugin.kt`.
