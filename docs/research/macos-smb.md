# First useful results on a macOS SMB share

[What can macOS deliver while a large SMB folder is still loading?](https://github.com/4ndrs/pureexplorer/issues/2)

Try an **already mounted share** first. It gives mpv a [normal file path][mpv-path] and lets us test the [favorite → recent video → return](https://github.com/4ndrs/pureexplorer/issues/1) flow. The key uncertainty is how much work macOS does before returning the first entry. No timings or network traces were collected.

## Three mounted scans to compare

- **Foundation baseline.** Use the [URL enumerator][foundation] with [shallow enumeration][shallow]. Prefetch [directory status][dir-key] and [modification date][date-key]. Consume the cached URL values as entries arrive and record enumeration errors. A date can be missing. These keys classify folders and provide sort dates. Treat video extensions as hints until a decoder or player opens the file.
- **Darwin bulk metadata.** Repeat [`getattrlistbulk`][bulk] on an open directory until it returns zero. Request the required `ATTR_CMN_NAME` and `ATTR_CMN_RETURNED_ATTRS`, plus [`ATTR_CMN_OBJTYPE` and `ATTR_CMN_MODTIME`][attrs] and per-entry `ATTR_CMN_ERROR`. Check the returned mask and errors before using each field. Order is unspecified and link metadata describes the link.
- **Names first.** [`readdir`][readdir] supplies entries whose [type can be unknown][dirent]. Publish names immediately. Fetch missing types and modification dates separately with bounded [`fstatat`][stat] work. Count the extra lookups and measure how long provisional rows take to settle.

**Why test all three?** In [Apple’s published SMB client][smbfs], the bulk path caches entries and fetches metadata before filling the caller’s buffer. It requires SMB2 or later, named streams and a non-FAT share. On unsupported paths [XNU can fall back][fallback] to [per-entry attribute work][emulate]. A small application buffer therefore gives no first-row latency or network request bound. Verify behavior on the target macOS and server versions.

## What direct SMB changes

A direct client can publish each [`QUERY_DIRECTORY` response][query] after opening the directory. [`FileDirectoryInformation`][fields] includes names, attributes and last-write times together. Check the client API before benchmarking. In the [reviewed libsmb2 implementation][opendir], high-level async directory open accumulates entries until the server reports completion and the handle closes. Compare a page-level callback and time connection and authentication separately.

| Concern | Mounted path | Direct client |
| --- | --- | --- |
| Leaving a stalled folder | [Task cancellation is cooperative][task]. Drop stale results immediately and account for blocked calls until they return. | Stop requesting pages. [SMB CANCEL][cancel] is best effort. Configure [command deadlines][deadline] and keep servicing the client. |
| Video previews | Request frames only for visible items. [AVAssetImageGenerator cancellation][frames] covers pending requests. Measure bytes even after scrolling away. | A decoder needs a source of media bytes. Test bridging [requested ranges][range] to [offset reads][pread]. Count seeks, reads and bytes per usable frame. |
| Opening in mpv | Pass one absolute path argument or use [NSWorkspace][workspace] with a file URL and the mpv app. Track launch errors and first playback separately. | Check [`mpv --list-protocols`][protocols] and test access independently. [FFmpeg SMB support][ffmpeg] depends on the build. Keep credentials out of URLs and arguments. If playback requires a mount or staging a copy, count that cost. |

## Keep the browser usable

[PureViewer discovery][discovery] demonstrates two workers, latest pending selection, progressive sorted merges and selection by occurrence. [Its image gallery][gallery] limits visible jobs, deduplicates reads per path and bounds memory. Stalled reads retain their slots. Smaller images can still require the whole stream. These are precedents for scheduling. Video traffic and mixed-folder ordering remain open questions.

For this experiment, isolate discovery, previews and launch work. On navigation invalidate the old view immediately. Keep favorites and Back usable even if all workers are occupied. Retain partial rows on failure and mark the listing incomplete. Leave failed previews as placeholders. Flag a delayed launch and avoid silently retrying an open that might still succeed.

Sort known folders above files, newest first within each group, missing dates last. Keep unknown types provisional. Preserve the selected entry and its viewport offset as batches arrive and on return from mpv. A newly discovered video can displace the current newest result.

## Evidence to collect

Compare Finder and each candidate on the same synthetic mixed folder, with matching view settings where possible. Separate first visits from repeats, and run with previews off and on.

1. Time first name, first selectable video with a date, appearance of the known newest video, complete order, first thumbnail and first playing frame. Check selection and scroll position on return.
2. Count metadata calls, SMB operations and bytes separately where observable. Record peak preview memory and traffic after leaving.
3. Stall listing, metadata, preview and open independently. Repeat navigation until workers are occupied. Time Back, the next successful listing and eventual worker recovery. Check for stale updates and duplicate launches.

[mpv-path]: https://github.com/mpv-player/mpv/blob/af4a2cd74959d5f734f3d772dae7362c661cf740/DOCS/man/mpv.rst#L526-L547
[foundation]: https://developer.apple.com/documentation/foundation/filemanager/enumerator%28at%3Aincludingpropertiesforkeys%3Aoptions%3Aerrorhandler%3A%29
[shallow]: https://developer.apple.com/documentation/foundation/filemanager/directoryenumerationoptions/skipssubdirectorydescendants
[dir-key]: https://developer.apple.com/documentation/foundation/urlresourcekey/isdirectorykey
[date-key]: https://developer.apple.com/documentation/foundation/urlresourcekey/contentmodificationdatekey
[bulk]: https://github.com/apple-oss-distributions/xnu/blob/f6217f891ac0bb64f3d375211650a4c1ff8ca1ea/bsd/man/man2/getattrlistbulk.2#L36-L191
[attrs]: https://github.com/apple-oss-distributions/xnu/blob/f6217f891ac0bb64f3d375211650a4c1ff8ca1ea/bsd/man/man2/getattrlist.2#L440-L530
[readdir]: https://pubs.opengroup.org/onlinepubs/9799919799/functions/readdir.html
[dirent]: https://github.com/apple-oss-distributions/xnu/blob/f6217f891ac0bb64f3d375211650a4c1ff8ca1ea/bsd/sys/dirent.h#L88-L138
[stat]: https://github.com/apple-oss-distributions/xnu/blob/f6217f891ac0bb64f3d375211650a4c1ff8ca1ea/bsd/man/man2/stat.2#L123-L257
[smbfs]: https://github.com/apple-oss-distributions/SMBClient/blob/99da2d9a4bbe17cde3cee382ad3edc16e25f5535/kernel/smbfs/smbfs_vnops.c#L16102-L16184
[fallback]: https://github.com/apple-oss-distributions/xnu/blob/f6217f891ac0bb64f3d375211650a4c1ff8ca1ea/bsd/vfs/vfs_attrlist.c#L4387-L4415
[emulate]: https://github.com/apple-oss-distributions/xnu/blob/f6217f891ac0bb64f3d375211650a4c1ff8ca1ea/bsd/vfs/vfs_attrlist.c#L3970-L4086
[query]: https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-smb2/10906442-294c-46d3-8515-c277efe1f752
[fields]: https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-fscc/b38bf518-9057-4c88-9ddd-5e2d3976a64b
[opendir]: https://github.com/sahlberg/libsmb2/blob/994bc153788935882a3079ca2dfc355312d37aba/lib/libsmb2.c#L529-L677
[task]: https://developer.apple.com/documentation/swift/task/cancel%28%29
[cancel]: https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-smb2/57bae3d3-5dd7-4a5f-92cb-fc52e2087dad
[deadline]: https://github.com/sahlberg/libsmb2/blob/994bc153788935882a3079ca2dfc355312d37aba/include/smb2/libsmb2.h#L322-L330
[frames]: https://developer.apple.com/documentation/avfoundation/avassetimagegenerator/cancelallcgimagegeneration%28%29
[range]: https://developer.apple.com/documentation/avfoundation/avassetresourceloadingdatarequest/requestedlength
[pread]: https://github.com/sahlberg/libsmb2/blob/994bc153788935882a3079ca2dfc355312d37aba/include/smb2/libsmb2.h#L1042-L1044
[workspace]: https://developer.apple.com/documentation/appkit/nsworkspace/open%28_%3Awithapplicationat%3Aconfiguration%3Acompletionhandler%3A%29
[protocols]: https://github.com/mpv-player/mpv/blob/af4a2cd74959d5f734f3d772dae7362c661cf740/DOCS/man/options.rst#L832-L833
[ffmpeg]: https://ffmpeg.org/ffmpeg-protocols.html#libsmbclient
[discovery]: https://github.com/4ndrs/pureviewer/blob/9d497f5e676b27b8af780380ba4671dcfc33cfe5/docs/technical-notes.md#L408-L449
[gallery]: https://github.com/4ndrs/pureviewer/blob/9d497f5e676b27b8af780380ba4671dcfc33cfe5/docs/technical-notes.md#L254-L345
