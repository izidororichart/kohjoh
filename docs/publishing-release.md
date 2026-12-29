# Publishing a Johjoh-compatible release

The release is built and uploaded from your Windows PC. This does not use GitHub Actions or its artifact storage.

## One-time setup

1. Install [GitHub CLI](https://cli.github.com/).
2. Run `gh auth login` and sign in to the GitHub account that can publish releases in `izidororichart/kohjoh`.
3. Keep devkitPro installed at `C:\devkitPro`, Git for Windows installed, and native Windows Python 3.12+ on PATH.

## Publish

Commit and push the source changes you want the release to represent. Then, from the Kohjoh repository, run in PowerShell:

```powershell
pwsh tools/game/publish-release.ps1
```

The script:

1. Refuses to publish if the working tree is dirty or the current branch is not pushed to `origin`.
2. Uses native Windows Python with the local devkitPro/MSYS2 toolchain to build the normal Gold and Silver variants sequentially.
3. Checks that both outputs are valid 3DSX files.
4. Publishes a timestamped GitHub Release containing exactly these asset names:
   - `kohjoh-gold.3dsx`
   - `kohjoh-silver.3dsx`

Those names match the assets Johjoh expects. The latest release is then available to Johjoh through the existing release resolver.

To reduce build time, set the number of parallel compiler jobs:

```powershell
pwsh tools/game/publish-release.ps1 -Jobs 16
```

A failed build or validation stops before creating a Release. Temporary upload copies are deleted automatically. Build output stays under the ignored `build/` directory.

## Notes

- The script publishes the normal variants, not the profiling builds.
- SoulSilver is built as a separate edition; the script never duplicates the Gold binary under the Silver filename.
- The script uses the GitHub CLI for authentication and upload. No personal access token is stored in the repository.
- GitHub Releases store the downloadable binaries separately from Actions artifacts.
