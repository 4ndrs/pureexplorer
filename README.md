# PureExplorer

PureExplorer is an experiment in browsing large media folders over SMB. It’s still in the planning stage. There’s no app to install yet.

The first test starts on macOS. Open a favorite, find a recent video, play it in mpv and return to the same spot. If the server stops responding halfway through, you should still be able to go Back and browse a local folder.

[PureViewer](https://github.com/4ndrs/pureviewer) inspired the experiment. We want to see how its progressive loading, sorting and in-memory thumbnails translate to folders containing a mix of files and subfolders. In newest-first order, folders should stay above files.

Linux is a reference for desktop browsing and shared bookmarks. On iOS, we want to try SwiftUI and find out what happens to SMB access after a disconnect.

Follow the [experiment map](https://github.com/4ndrs/pureexplorer/issues/1) for the open questions and research findings. See the [glossary](GLOSSARY.md) for the terms used there.
