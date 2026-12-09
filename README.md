# Job Control

Installers and updates for the Job Control desktop app are on this repository's [Releases](https://github.com/mohammed-emdad-hosain/job-control-releases/releases/latest) page. The app's source code is not here.

## Download

From the newest release on the Releases page, take the file for your computer:

- **Windows:** the file whose name ends in `x64-setup.exe`
- **macOS** (Intel and Apple Silicon): `.dmg`
- **Linux:** `.AppImage`

The app tells you when a new version is out. Every update is signed, and the app checks the signature before it takes the update.

## License

Job Control needs a license. The first 14 days are a trial. When the trial ends without a license, the app becomes read-only.

## Check your download

Each release has a `SHA256SUMS.txt` file. Compare the SHA-256 of the file you downloaded with the value in that list.

Windows (PowerShell):

```powershell
Get-FileHash .\file-name -Algorithm SHA256
```

macOS:

```sh
shasum -a 256 file-name
```

Linux:

```sh
sha256sum file-name
```
