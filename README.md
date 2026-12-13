# Homebrew tap for Faster Mac Use

On macOS with Xcode Command Line Tools installed, review the [formula](Formula/faster-mac-use.rb) before trusting it. Homebrew 7 requires trust for the full formula name when installing via the alias.

```sh
brew tap lifan-builds/tap
brew trust --formula lifan-builds/tap/faster-mac-use
brew install lifan-builds/tap/fmu
fmu --help
fmu doctor
```

The formula installs both `fmu` and `faster-mac-use`. For a signed-in Chrome profile, run `fmu extension install`. Native app control requires macOS Accessibility permission.

[Quickstart and benchmarks](https://github.com/lifan-builds/faster-mac-use) · [Releases](https://github.com/lifan-builds/faster-mac-use/releases)

Based on Faster Mac Use by lifan-builds (https://github.com/lifan-builds/faster-mac-use)
