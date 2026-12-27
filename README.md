# light-sdk
or: a tool for building Tools

## tl;dr
This repository contains the scaffolding for building simple tools for the Light Phone III. Included are a library ([:sdk:client](./sdk/client)) and placeholder application ([:tool](./tool)) that depends on it. To create a tool that is fully compatible with LightOS, you must write your application code within the `tool` module, using the primitives provided by the sdk client library.

You can and should use current Android best practices: Kotlin for all source code, Compose for UI, Coroutines for async programming, and MVVM architecture. **Although this is appears to be a fairly standard Android dev environment, you will quickly find out that we are (gently but broadly) restricting which Android APIs and third-party libraries can be used. This is in an effort to provide a secure and distinctly _light_ experience for our users. These restrictions are _not_ set in stone and should ease up over time. If there is a stable, open-source library that you'd like us to allow, please let us know! More on this later.**

## Quickstart

### Running your Tool
**You can test your tool on any Android device or emulator**, but certain functionality (receiving push notifications, requesting special permissions) can only be tested with:
A) Real Light Phone hardware running LightOS
B) An Android emulator (on your computer) set up to run our LightOS emulator app as a _system app_ ([see advanced instructions](docs/system_app))

You can quickly [create an emulator](https://developer.android.com/studio/run/managing-avds) that generally feels like an LPIII by using the following settings:
* 1080 X 1240, 3.92" display
* Android API 34
* NO Google Play Services installed

### Start Building
1. Fork and/or clone this repository into your local dev environment.
2. Install Android Studio and open this project within it. (IntelliJ IDEA should also work)
   - Set your tool's `id` in [`tool/lighttool.toml`](tool/lighttool.toml) to a package name you own (e.g. `com.yourname.mytool`). Ids in the `lightphone` and `thelightphone` namespaces (e.g. `com.lightphone.*`, `org.thelightphone.*`) are reserved for Light. See [tool metadata](docs/tool_metadata).

3. Edit the code in `HomeScreen` and `HomeScreenViewModel` to get started. `Homescreen` surfaces a `@Composable` method named `Content`. This is the UI that is shown when the tool first boots. You'll notice this UI sources data from it's `viewModel` field, which is an instance of `HomeScreenViewModel`. Edit that class with your screen's logic and expose the data to the UI using either Compose `State` or Coroutine `Flow`s. If you want to create a new screen, create a new Screen/ViewModel pair: your screen should extend from `LightScreen` and your VM from `LightScreenViewModel`. Your screen implementation will need:
   1. A direct reference to your ViewModel's class type
   2. A factory method for creating a new instance of your ViewModel.

Look at `HomeScreen` as an example for how this is done. To navigate to your new screen, use the `navigateTo` function built into `LightScreen` - just pass it a lambda to create an instance of your new screen. Note that the `LightScreen` constructor takes in a `SealedLightActivity`. The lambda is provided an instance of this as a default parameter.

Since LightOS does not use Android system navigation, we provide a back button for you. As long as you use `navigateTo` to move between screens, our back button should work great. If need be, you can override the `onBackPressed` method in your `LightViewModel`.

### Submitting Your Tool
Given our relatively limited resources and desire to keep our users safe, we're requiring that all community tools be open source (including our own!). 
Tools are built and signed directly from a publicly available git commit, and we'll be archiving the source at build time.
You're free to build and share privately, but LightOS won't let you install tools that are not signed by us without acknowledging privacy and performance risks.
We won't block users from performing these "dangerous" sideloads, but we're not going to encourage it either. 
Using the Dashboard, developers are able to queue up a build of your tool on our servers, and if it follows our guidelines and compiles cleanly, we will hand you back a signed, shareable APK.

1. Review the [Tool Guidelines](TOOL_GUIDELINES.md) to get a sense of the kind of tools we're hoping to showcase.
2. Ensure your tool is built with the latest Light SDK version and is accessible via a public Github repo.
  - Keep the [files the build server requires](docs/repo/README.md#required-files) when trimming the repo down to your tool.
3. Enable developer mode on the [dashboard](https://dashboard.thelightphone.com/): Settings -> Account -> Developer Account.
4. From there, you can create your tool: Settings -> Account -> Developer Account -> Manage Custom Tools -> Submit New Tool:
  - The package name is unique for all tools and can't be changed later. It is pulled from the default branch of the Github repo submitted upon registering the tool.
  - You'll then have the opportunity to add images. You can add them later on as well, but we'll require at least one for a tool to be approved.
5. Now go in the tool detail page and press "submit build":
  - Enter the git ref of the version of the tool to be built and a small description of the changelog.
  - If your tool already has an active build, you won't be able to submit another.
  - The `versionCode` of the submitted build should be higher than the one of the last version listed in the Tool page.
6. Wait for the build to finish:
  - In case of an error, use the "view details" button on the "Builds" section of the Tool page to check the error message. The "retry build" can be used to re-attempt building from the same git ref if necessary.
  - If you believe the build error is due to an issue on our end (e.g. with light-sdk or our infrastructure), please feel free to open an Issue on this repo!
  - In case of success, the "download apk" button should appear. A new "Version" entry will be created with "pending approval" status.
7. Our team will review the builds and reach out to you via e-mail if we have any feedback regarding the approval process.
8. If you have any questions, please e-mail us at tools@thelightphone.com

### Sharing Your Tool
The SDK's install policy evaluates an APK's source stamp, trust statement, signing certificate, version, current trust bundle, and device filter level. Its filter levels are `ExcludeAllApks`, `AllowLightApprovedApks`, `AllowLightSignedApks`, and `AllowAllApks`; they respectively disable third-party installs, allow tools approved in the trust bundle, allow Light-signed tools, or allow any APK. The policy also evaluates trust-bundle purge entries according to its documented override rules. These are SDK policy levels; which choices a particular LightOS release presents is outside this repository. See [tool signing and trust statements](docs/tool_signing/) and the [install policy](docs/tool_signing/install_policy.md).

## [Complete Documentation](./docs)
