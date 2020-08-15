## Getting Started

Android Studio 4.0 or later is required.

Open the Build Variants tool window by clicking __View > Tool Windows > Build Variants__. Then, set the active build variant to `masterQa` in Android Studio. Now, you can build the debuggable APK(s). Or, you can use the following commands to build the APK with the main product flavor:

```bash
./gradlew assembleMasterQa
```

To install the build to your device (or emulator), follow the steps in [the Android documentation](https://developer.android.com/studio/run). Or, use the following command:

```bash
./gradlew installMasterQa
```

### Verification

To verify the signature, create the JSON string from the `SortedProofInformation` class and use it as the message. See the [README](./util/verification/README.md) in `/util/verifcation/` for the Python example.