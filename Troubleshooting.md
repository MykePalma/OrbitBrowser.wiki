# Troubleshooting

## Orbit won't start, or flashes and closes
A copy of Orbit may still be running in the background and holding the browser cache. Open **Task Manager** (`Ctrl+Shift+Esc`), end every **Orbit** process, then start it again.

## "Windows protected your PC"
Orbit isn't code-signed. Choose **More info → Run anyway**. See [Installing](Installing).

## Video does not play
Orbit uses the stock Chromium Embedded Framework, which leaves out the proprietary H.264 and AAC codecs for licensing reasons. Sites that also offer VP9, AV1 or Opus (such as YouTube) work fine; sites that offer only H.264/AAC won't play video. This can't be fixed without a custom Chromium build.

## A site looks broken
Turn off **Block ads and trackers** in Settings and reload. Some sites depend on scripts from blocked domains.

## A site asks for the camera, microphone or location
Orbit shows a Yes/No prompt each time. Nothing is allowed without your answer.

## Where did my tabs go?
Orbit restores the tabs from the last time you closed a window. Turn that off in Settings → Restore tabs. Tabs from private windows are never restored.

## Reset everything
Close Orbit and delete `%APPDATA%\Orbit` (see [Settings and Data](Settings-and-Data)).

## Still stuck?
[Open an issue](https://github.com/MykePalma/OrbitBrowser/issues/new) and tell us what you did, what you expected and what happened. Include your Windows version and the Orbit version (menu ⋮ → **About Orbit**).
