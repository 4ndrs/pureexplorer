# How desktop favorites reach Firefox

[How do desktop favorites reach Firefox’s file picker?](https://github.com/4ndrs/pureexplorer/issues/3)

Keep PureExplorer favorites private and available offline. Offer a separate user action to bookmark the folder in Thunar or Finder. Picker visibility depends on the desktop and can be tested independently of the browsing experiment in [Plan the first PureExplorer experiment on a large SMB share](https://github.com/4ndrs/pureexplorer/issues/1).

## Linux

1. **Save in Thunar.** Select a folder and press Ctrl+D, or clear the selection to bookmark the current folder. [Add Bookmark][add] writes through the [shortcuts model][model], which monitors and rewrites a list of URIs, one per line with an optional space and label. [Thunar’s GIO helper][path] and the [GTK 3 bookmarks manager][manager] both use `gtk-3.0/bookmarks` under the [user configuration directory][config], normally [`~/.config`][xdg].
2. **Identify the picker.** In the [Firefox code examined][choice], [`widget.use-xdg-desktop-portal.file-picker`][prefname] selects direct GTK (0), portal first (1), or automatic (2). Automatic prefers the portal for file picking. [Firefox][linux] also falls back to a GTK dialog on portal proxy or method-call failure. The [FileChooser portal][portal] delegates the UI to a backend. Check the desktop and user [`portals.conf` preferences][prefs] for `org.freedesktop.impl.portal.FileChooser` and the default. The [GTK backend][backend] creates a GTK dialog. Other backends may use their own places.
3. **Check the location type.** Even with the same configuration directory, the [GTK 3 sidebar][sidebar] skips non-native bookmarks when [`local-only`][local] is enabled by default. [Firefox’s direct dialog][linux] disables this filter when URLs are allowed. A GIO `smb://` shortcut can disappear while a `file://` bookmark for a mounted share passes the filter. [GIO’s native flag][native] describes how the path is represented, independent of where the bytes live.

Treat the shared file as an implementation detail. Avoid rewriting the user’s list. GTK’s [application shortcut API][shortcut] affects only the calling chooser and saves nothing. For a missing shortcut, try bookmarking the mounted folder in Thunar and reopen the picker. Check the backend before assuming a save failed.

## macOS

| Item | Who controls it and what it does |
| --- | --- |
| PureExplorer favorite | The app should store a stable ID, display label and private locator so it can draw the row before contacting the share. |
| Permission to revisit | For a sandboxed build, let the user choose the folder and persist a read-only [security-scoped bookmark][sandbox]. Resolve it on reuse, refresh stale data after successful resolution, and balance each successful start of access with a stop. This grant belongs to the app. |
| Finder favorite | The user [drags the folder or disk into Finder’s Favorites][finder]. Apple [deprecates the legacy favorites list][legacy]. [Finder Sync][sync] can decorate a monitored folder after the user adds it. Keep sidebar changes user-controlled. |
| Firefox picker | [Firefox on macOS][cocoa] uses `NSOpenPanel` for opening and `NSSavePanel` for saving. [Apple documents that Finder sidebar items also appear in Open and Save dialogs][panels]. Adding a folder in Finder is the supported route to try. |

## If the share disappears

Keep the row and allow immediate navigation away. Attempt access only on selection. On failure, offer **Retry** and **Choose Folder Again**. On Linux, request an [asynchronous GIO mount][mount] where supported or ask the user to remount the filesystem. On macOS, use [Finder → Go → Connect to Server][connect], then resolve the bookmark again. If access fails or a new mount path leaves the target uncertain, ask the user to confirm the folder before replacing its locator. Preserve the old favorite on cancellation.

**Pending checks.** No live share or picker was tested. Compare Firefox upload and Save As with a native mount and a GIO URI under direct GTK, a GTK portal and another backend. On macOS compare an app-only favorite with a Finder favorite. Repeat offline and after remounting at a changed path. Record picker visibility, successful opening and any authorization prompt separately. Verify that a different share occupying the old path cannot silently replace the target.

[add]: https://github.com/xfce-mirror/thunar/blob/master/thunar/thunar-action-manager.c
[model]: https://github.com/xfce-mirror/thunar/blob/master/thunar/thunar-shortcuts-model.c
[path]: https://github.com/xfce-mirror/thunar/blob/master/thunar/thunar-gio-extensions.c
[manager]: https://github.com/GNOME/gtk/blob/gtk-3-24/gtk/gtkbookmarksmanager.c
[config]: https://docs.gtk.org/glib/func.get_user_config_dir.html
[xdg]: https://specifications.freedesktop.org/basedir/latest/
[prefname]: https://github.com/mozilla-firefox/firefox/blob/main/modules/libpref/init/StaticPrefList.yaml
[choice]: https://github.com/mozilla-firefox/firefox/blob/main/widget/gtk/WidgetUtilsGtk.cpp
[linux]: https://github.com/mozilla-firefox/firefox/blob/main/widget/gtk/nsFilePicker.cpp
[portal]: https://flatpak.github.io/xdg-desktop-portal/docs/doc-org.freedesktop.portal.FileChooser.html
[prefs]: https://flatpak.github.io/xdg-desktop-portal/docs/portals.conf.html
[backend]: https://github.com/flatpak/xdg-desktop-portal-gtk/blob/main/src/filechooser.c
[sidebar]: https://github.com/GNOME/gtk/blob/gtk-3-24/gtk/gtkplacessidebar.c
[local]: https://docs.gtk.org/gtk3/property.FileChooser.local-only.html
[native]: https://docs.gtk.org/gio/method.File.is_native.html
[shortcut]: https://docs.gtk.org/gtk3/method.FileChooser.add_shortcut_folder.html
[sandbox]: https://developer.apple.com/documentation/security/accessing-files-from-the-macos-app-sandbox
[finder]: https://support.apple.com/en-qa/guide/mac-help/mchl83c9e8b8/mac
[legacy]: https://developer.apple.com/documentation/coreservices/klssharedfilelistfavoriteitems
[sync]: https://developer.apple.com/library/archive/documentation/General/Conceptual/ExtensibilityPG/Finder.html
[cocoa]: https://github.com/mozilla-firefox/firefox/blob/main/widget/cocoa/nsFilePicker.mm
[panels]: https://support.apple.com/guide/mac-help/change-finder-settings-on-mac-mchlp2803/mac
[mount]: https://docs.gtk.org/gio/method.File.mount_enclosing_volume.html
[connect]: https://support.apple.com/guide/mac-help/connect-mac-shared-computers-servers-mchlp1140/mac
