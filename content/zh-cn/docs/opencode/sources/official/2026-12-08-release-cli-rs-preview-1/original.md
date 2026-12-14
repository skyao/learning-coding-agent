来源：https://github.com/anomalyco/opencode/releases/tag/cli-rs-v0.1.0-preview.1
取文：2026-12-14，经 GitHub API 取 Release 说明正文

`opencode-native` is a new terminal client for OpenCode, written in Rust. It looks and works like the `opencode` TUI and uses the same server, which is included in the download.

**This is a preview.** Please report problems at https://github.com/anomalyco/opencode/issues and say that you use `opencode-native`.

## Install

Download the file for your computer:

| Computer | File |
| --- | --- |
| Linux, Intel or AMD | `opencode-native-0.1.0-preview.1-x86_64-unknown-linux-gnu.tar.gz` |
| Linux, ARM | `opencode-native-0.1.0-preview.1-aarch64-unknown-linux-gnu.tar.gz` |
| Mac, Apple silicon | `opencode-native-0.1.0-preview.1-aarch64-apple-darwin.tar.gz` |
| Mac, Intel | `opencode-native-0.1.0-preview.1-x86_64-apple-darwin.tar.gz` |
| Windows, Intel or AMD | `opencode-native-0.1.0-preview.1-x86_64-pc-windows-msvc.tar.gz` |

There is no build for Alpine or other musl-based Linux systems.

Unpack it where you want to keep it, then start `opencode-native` from the folder of your project.

**Linux and macOS**

```sh
mkdir -p ~/opencode-native
tar -xzf opencode-native-0.1.0-preview.1-*.tar.gz -C ~/opencode-native --strip-components=1
cd your-project
~/opencode-native/opencode-native
```

To start it by name, link it into a folder on your `PATH`:

```sh
ln -s ~/opencode-native/opencode-native ~/.local/bin/opencode-native
```

**Windows**, in PowerShell:

```powershell
mkdir ~\opencode-native
tar -xzf opencode-native-0.1.0-preview.1-x86_64-pc-windows-msvc.tar.gz -C $HOME\opencode-native --strip-components=1
cd your-project
~\opencode-native\opencode-native.exe
```

**Keep the two programs together.** The folder also holds a program called `opencode`, the server this client needs. Leave it there, and link only `opencode-native`. Do not copy the files into the folder of an OpenCode you already have: that would replace your `opencode`.

### The first start on macOS and Windows

The Mac and Windows programs are signed by Anomaly Innovations, the company behind OpenCode. Apple has also checked the Mac ones.

- **macOS:** be online the first time you start it. Your Mac may ask Apple whether the programs are safe, and can refuse to open them if it gets no answer.
- **Windows:** SmartScreen may still warn about a program that few people have used yet. Choose **More info**, check that the publisher is Anomaly Innovations, then choose **Run anyway**.

## If you already use OpenCode

You can use both. They share your sessions, settings and background server, so you can switch between them at any time.

**First update your `opencode` to v2.4.6 or later, and close any OpenCode windows you opened before that.** This download includes opencode 2.4.6:

- **If yours is the same version or newer,** `opencode-native` uses the server that is already running.
- **If yours is older,** each of them restarts the server with its own version when you start it. Terminals and background commands keep running. A session that was working continues by itself, but the model may repeat the step it was on, so a command can run twice.

You can go back to opencode 2.4.5 after using 2.4.6, and your sessions stay as they are. Only **artifacts**, an experiment that is off by default, do not go back: 2.4.5 shows none of them, and one you make there does not show up in 2.4.6. The others are back when you use 2.4.6 again.

## Update

`opencode-native` does not update itself, and `opencode upgrade` updates only your own `opencode`, not the one in this folder. Quit `opencode-native`, download the newest release whose tag starts with `cli-rs-v`, and replace the whole folder.

## Remove

Quit `opencode-native`, run `~/opencode-native/opencode service stop`, and delete the folder and the link. Your sessions and settings stay.

Includes [opencode 2.4.6](https://github.com/anomalyco/opencode/releases/tag/v2.4.6).
