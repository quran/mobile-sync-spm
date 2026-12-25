# mobile-sync-spm has moved to mobile-core

This repository is archived. The Swift package now lives in
**[quran/mobile-core](https://github.com/quran/mobile-core)**, together with the Kotlin code it wraps.
Please open new issues and pull requests there.

## Moving an iOS app

1. Replace the package:

   ```swift
   .package(url: "https://github.com/quran/mobile-core.git", .upToNextMinor(from: "0.2.0"))
   ```

2. Rename the products and imports: `MobileSync` is now `MobileCore`, and `MobileSyncTestSupport` is now
   `MobileCoreTestSupport`. Types such as `MobileSyncGraph` keep their names.

mobile-core 0.2.0 is newer than 0.5.1, the last version released here: the package now shares its version
number with the Kotlin code.

Released versions stay available but get no more updates.
