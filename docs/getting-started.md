# Get started

You need an Apple silicon Mac running macOS 14 or later.

## Install

[Download Dictator for Mac](https://noamlitt.com/api/dictator-download). Open the ZIP if your browser hasn’t unpacked it, drag **Dictator** to **Applications** and open it there. If you land on [GitHub Releases](https://github.com/noamlittvock/dictator/releases/latest), choose the file ending in **macOS-arm64.zip** under **Assets**. Skip the source code and appcast files.

Prefer Terminal? This command downloads the same release, checks its signature and macOS approval, installs the app and opens it.

```sh
curl -fsSL https://raw.githubusercontent.com/noamlittvock/dictator/main/install.sh | sh
```

## First dictation

1. Keep the default **Right Option** key. In Welcome, allow **Microphone** so Dictator can hear you, **Input Monitoring** to detect the key, and **Accessibility** to insert text. Return to Dictator after each step in System Settings.
2. Select **Set up speech**. Keep the recommended Whisper model and choose **Download**. Stay online and leave Dictator open until it finishes. Apple speech recognition is also available on macOS 26 or later.
3. Choose **Continue** to try the sample. Leave **For every dictation** selected and click **Done**. Finish Welcome. You can skip the optional fields and leave typed history off.
4. Open a blank note, click in it, hold **Right Option**, say “This is my first note” and let go. Give the model time to load on the first run.

You can dictate on one Mac without an account, Ollama or Tailscale. Add Ollama later if you want AI clean-up.

Change the keys or switch to tap-to-start in **Settings › General**. A recording stops at two minutes and transcribes what you said; start another to continue.

## Choose how much to change

- **Clean up the text:** remove fillers and restore punctuation.
- **Polish the text:** also fix grammar and tighten sentences.
- **Skip AI clean-up:** use the speech recognition result.

Click a dictation's result on Home to compare what was heard with what was inserted. Add names and specialist words to the Dictionary, or let Dictator learn them from corrections. [What learning saves](privacy.md).

## If it doesn't work

| Problem | Try |
|---|---|
| Setup was interrupted | Choose **Resume setup** on Home if available. Otherwise, check **Settings › General** for missing permissions and **Your Macs** for speech models. |
| A permission prompt doesn’t appear | In **System Settings › Privacy & Security**, open the permission and enable Dictator. Reopen the app if macOS asks. |
| The key does nothing | Check Input Monitoring access and the keys in Settings › General. |
| No audio | Check Microphone access and the recording source in Settings › Your Macs. |
| Text isn't inserted | Check Accessibility access and try a normal text field. Some apps restrict insertion. |
| Clean-up is unavailable | Check Ollama and the chosen model. Speech recognition can still return text. |
| Another Mac is offline | Check Tailscale and Settings › Your Macs. A configured backup can take over. |

A failed dictation shows an explanation and keeps the recording for recovery from Home or History & Privacy. Recovery audio expires after 14 days; older recordings may go sooner if storage exceeds 512 MiB.

## Update or uninstall

Configured releases check for updates; change automatic checks in **Settings › General**. Local development builds have no updater.

The repository's `uninstall.sh` removes the app and capture helpers. Removing saved data or the optional speech server is a separate choice. Disable Open at Login in Dictator or review it in System Settings.

Next: [Commands](commands.md) · [Workspaces](workspaces.md) · [Multiple Macs](multiple-macs.md)
