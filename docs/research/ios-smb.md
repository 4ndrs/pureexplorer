# Reopening an SMB favorite on iOS

For [the first PureExplorer experiment on a large SMB share][map], try the Files picker first. The decisive test is whether a saved folder opens and yields a readable child after a disconnect. If Files requires a manual reconnect, measure that extra step. Try a direct SMB client if automatic recovery or early results matter enough to justify managing connections. Defer File Provider until other apps need to browse the share.

[Which iOS routes can reopen an SMB folder after a disconnect?][question] was investigated through documentation and source inspection. No device or share was tested.

## What each route can recover

### Pick a directory in Files

Apple supports [SMB shares][smb] and describes [connecting, ejecting and revisiting recent servers][files] in Files. Separately, [the directory picker][picker] grants recursive access to a selected folder. **Still unknown** is whether the picker offers a connected SMB root or subfolder for selection on the target device, and whether a bookmark remains usable after ejection and reconnection.

Try SwiftUI’s [`fileImporter`][importer] with `.folder`. For a successful selection, follow [Apple’s bookmark example][picker].

1. Save a `.minimalBookmark` alongside a local favorite label. Resolve it again on relaunch and check for staleness.
2. Start security-scoped access, coordinate reads with `NSFileCoordinator`, and use a [shallow enumeration][shallow]. Balance successful access calls when all consumers finish.
3. Treat resolution, access, enumeration and opening a child as separate failure points. Permissions can change in Settings. Keep the favorite visible, offer retry after reconnecting in Files, and offer reselection for stale or revoked access.

### Connect inside PureExplorer

Store the endpoint, share and relative folder locally. Keep any saved password in [Keychain][keychain]. For local TCP connections, explain access with `NSLocalNetworkUsageDescription` and initiate the first connection in the foreground. [Local Network permission][privacy] can change independently of server credentials. On return, retry a read, reconnect and list again if needed. Distinguish an unreachable host from a rejected login or denied folder where the client can tell.

A candidate client, [libsmb2][client], exposes asynchronous connect and read calls. Its [high-level directory implementation][listing] accumulates replies until the server reports no more files, then closes the handle before reporting success. For early rows, evaluate a client that exposes individual replies and time the first batch. No client has been selected.

### Publish a File Provider location

A [replicated extension on iOS 16+][provider] lets other apps browse remote content through system interfaces. The system manages local copies. PureExplorer would still supply SMB access, map a [domain][domain] and [persistent item IDs][identity] to remote objects, advertise [read and enumeration capabilities][capabilities], serve [pages and changes][pages], and [fetch requested files][fetch] for preview or opening.

Report [authentication and reachability errors][errors] separately. On recovery reconcile changes and [signal the affected enumerator][signal]. Test whether previously fetched files remain readable offline and what happens after access is revoked. A listed item alone gives no evidence that its bytes are available.

## Preview and handoff

[Quick Look][preview] needs a file URL. [Check preview support][canpreview] and request [thumbnails][thumb] only near visible rows, keeping the app cache in memory. For a picked file, test a coordinated read with the scope held through use. For direct SMB, stage a complete private copy on demand. Measure transfer time and disk cost for large videos before adopting that fallback.

Offer a [`ShareLink`][share] with a typed [`FileRepresentation`][export] for a readable copy. Verify that a compatible player appears, can still open the file after the app backgrounds, and can return to the same folder. Avoid promising a particular player, streaming or continued access to the original.

## SwiftUI experiment

- Enumerate off the main actor. Feed batches through [`AsyncThrowingStream`][stream] to a [lazy stack][lazy]. Keep folders first and newest first within each group. Mark results incomplete until enumeration finishes. A failed scan must leave partial results distinguishable from an empty folder.
- Key [`.task(id:)`][task] by folder and attempt. [Cancellation is cooperative][cancel], so let Back leave immediately and discard late updates from older attempts.
- On iOS 17+, pair `scrollTargetLayout()` with [`scrollPosition(id:anchor:)`][scroll]. Save the top item ID per folder before leaving. Restore it when it reappears, falling back to a surviving neighbor if missing after completion. SwiftUI attempts to preserve identity across reordering. Measure visible movement.
- [Suspension][background] can interrupt work. On [scene activation][scene] retry the current folder if interrupted. Treat [network path updates][network] as hints. Confirm recovery with an actual read and keep a manual Retry action available.

## Device checks still pending

Use a synthetic mixed folder with a known item count and a large video. Record the OS build and route.

1. Try selecting the share root and a nested folder separately. Relaunch, eject, reconnect and resolve each bookmark. Record which steps need user intervention and whether a child opens.
2. Interrupt listing and playback separately. Leave during a stall, background the app, restore connectivity and retry. Record first row, final count, time to leave, late rows, thumbnail traffic and the visible item after return.
3. Revoke and restore folder or Local Network access as applicable. Reject a login separately. Check that the favorite survives, inaccessible data stays hidden and recovery works without recreating unrelated favorites.

[map]: https://github.com/4ndrs/pureexplorer/issues/1
[question]: https://github.com/4ndrs/pureexplorer/issues/4
[smb]: https://developer.apple.com/videos/play/wwdc2019/710/
[files]: https://support.apple.com/en-euro/guide/iphone/iphe9aff429a/27/ios/27
[picker]: https://developer.apple.com/documentation/uikit/providing-access-to-directories
[importer]: https://developer.apple.com/documentation/swiftui/view/fileimporter(ispresented:allowedcontenttypes:oncompletion:)
[shallow]: https://developer.apple.com/documentation/foundation/filemanager/directoryenumerationoptions/skipssubdirectorydescendants
[keychain]: https://developer.apple.com/documentation/security/adding-a-password-to-the-keychain
[privacy]: https://developer.apple.com/documentation/technotes/tn3179-understanding-local-network-privacy
[client]: https://github.com/sahlberg/libsmb2/blob/994bc153788935882a3079ca2dfc355312d37aba/include/smb2/libsmb2.h#L637-L1045
[listing]: https://github.com/sahlberg/libsmb2/blob/994bc153788935882a3079ca2dfc355312d37aba/lib/libsmb2.c#L470-L624
[provider]: https://developer.apple.com/documentation/fileprovider
[domain]: https://developer.apple.com/documentation/fileprovider/nsfileproviderdomain
[identity]: https://developer.apple.com/documentation/fileprovider/nsfileprovideritemprotocol/itemidentifier
[capabilities]: https://developer.apple.com/documentation/fileprovider/nsfileprovideritemcapabilities
[pages]: https://developer.apple.com/documentation/fileprovider/nsfileproviderenumerator
[fetch]: https://developer.apple.com/documentation/fileprovider/nsfileproviderreplicatedextension
[errors]: https://developer.apple.com/documentation/fileprovider/nsfileprovidererror/code
[signal]: https://developer.apple.com/documentation/fileprovider/nsfileprovidermanager/signalenumerator(for:completionhandler:)
[preview]: https://developer.apple.com/documentation/quicklook/qlpreviewitem/previewitemurl
[canpreview]: https://developer.apple.com/documentation/quicklook/qlpreviewcontroller/canpreview(_:)
[thumb]: https://developer.apple.com/documentation/quicklookthumbnailing/qlthumbnailgenerator
[share]: https://developer.apple.com/documentation/swiftui/sharelink
[export]: https://developer.apple.com/documentation/coretransferable/filerepresentation
[stream]: https://developer.apple.com/documentation/swift/asyncthrowingstream
[lazy]: https://developer.apple.com/documentation/swiftui/lazyvstack
[task]: https://developer.apple.com/documentation/swiftui/view/task(id:name:priority:file:line:_:)
[cancel]: https://developer.apple.com/documentation/swift/task/cancel()
[scroll]: https://developer.apple.com/documentation/swiftui/view/scrollposition(id:anchor:)
[background]: https://developer.apple.com/documentation/uikit/preparing-your-ui-to-run-in-the-background
[scene]: https://developer.apple.com/documentation/swiftui/scenephase
[network]: https://developer.apple.com/documentation/network/nwpathmonitor
