# VaultClean for Android

Finds what fills your phone, reads your files to see what they are, and helps you sort and clean them. Everything happens on the phone. There is no account and no sign-up, and the app has no internet permission, so Android itself blocks any connection.

## [Download VaultClean-Mobile.apk](https://github.com/riothunder00/VaultClean-Android/releases/latest/download/VaultClean-Mobile.apk)

For Android 8 and newer. For computers, see [VaultClean for Windows](https://github.com/riothunder00/VaultClean-PC).

<img src="first-start.png" width="250" alt="First start: only the file access question"> <img src="home.png" width="250" alt="Home: what fills the phone"> <img src="watching-a-video.png" width="250" alt="A video, with its text and speech written down">

## What it does

- **Documents:** reads PDF (scanned pages too), Word, Excel and PowerPoint (also the old `.doc`, `.xls` and `.ppt`), OpenDocument, e-book and text files.
- **Pictures:** says what is in them and reads English and Hindi text.
- **Videos:** looks at moments across the video, reads text in them and writes down what is said.
- **Sound:** tells speech from music and silence, and writes down speech.
- **Archives:** looks inside `.zip`, `.7z`, `.rar` and `.tar` files without unpacking them.
- **Cleaning:** finds exact copies, look-alike pictures, temp files, empty folders and old installers.
- **Typed commands:** `create folder Bills in Downloads`, `read contract.pdf`, `watch birthday.mp4`, `move all pdfs from Downloads to Documents`, `undo`.

VaultClean asks before it does anything, unless you turn on auto-approval. Removed files wait in a vault, and moves, renames and removals can be undone. Deleting for good, one file or the whole vault, always needs you to type `DELETE`.

## Install

1. Open the download link on your phone, then tap the finished download.
2. Android asks to allow installs from your browser or file app. Allow it, go back and tap **Install**.
3. If Play Protect does not know the app, choose **More details**, then **Install anyway**.
4. Open VaultClean and tap **Allow all files**, turn the switch on, and go back. You can also start with only photos and media.

## Good to know

- Tested in simulated phones with Android 11 and Android 16, and installed on one real phone so far. Try it on a few unimportant files first.
- Android closes the private files of other apps (`Android/data` and `Android/obb`) to every app, so VaultClean cannot show or clean them.
- Descriptions, text and speech come from small models on the phone. They can be wrong, so what a picture or recording seems to show is never a reason by itself to mark a file "can go". Watching a video can take a minute or more on slower phones.
- Files protected with a password cannot be read. The app says so and leaves them alone. The same goes for `.rar` archives split into parts, and for some older `.rar` files packed in "solid" mode.

To check a download, compare it with `SHA256SUMS.txt` on the [release page](https://github.com/riothunder00/VaultClean-Android/releases/latest).

The work of others used in this app is listed in [LICENCES.txt](LICENCES.txt).
