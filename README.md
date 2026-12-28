# garm

`garm` reads your own data from Garmin's Personal API, as one screen about your day or as JSON for scripts. It's written in [Blood](https://github.com/anomalyco/blood).

```console
$ garm today
Saturday, December 26, 2026

Sleep         7h 32m, score 82
              deep 1h 10m, light 4h 2m, REM 1h 40m, awake 20m
HRV           62 ms, balanced, 7-day average 60
Resting HR    52, 7-day average 53
Body Battery  64 latest, high 91, low 40
Stress        28 average
Steps         8214 of 9000, 3.91 mi

Start                      ID  Type     Distance (mi)  Time  Avg HR  Name
2026-12-26 07:02  12345678901  running           3.11   28m     151  Morning Run
```

## Install

On a Mac with Apple silicon and macOS 15 or later:

```sh
mkdir -p ~/.local/bin
curl -fsSL https://github.com/kjhickman/garm/releases/download/v0.1.0/garm-0.1.0-macos-arm64.tar.gz | tar -xz -C ~/.local/bin
```

On x86-64 Linux with glibc 2.34 or later:

```sh
mkdir -p ~/.local/bin
curl -fsSL https://github.com/kjhickman/garm/releases/download/v0.1.0/garm-0.1.0-linux-x86_64.tar.gz | tar -xz -C ~/.local/bin
```

If your shell can't find `garm`, add `~/.local/bin` to your `PATH`.

If you download the Mac build with a browser instead, macOS blocks it. To unblock it, run `xattr -d com.apple.quarantine garm`.

### Build from source

You need Blood 0.0.24 and Clang 16 or later. Build the binary, then copy it to a directory on your `PATH`:

```sh
blood build
mkdir -p ~/.local/bin
install garm ~/.local/bin/
```

Don't use `blood run`. It makes an unoptimized build by default, and Blood's authors say never to use real secrets in one.

## Log in

1. Create a key on [Garmin's Personal API token page](https://connect.garmin.com/app/settings/personalApiToken).
2. Run `garm login` and paste the key. The terminal doesn't show it.

The key is saved unencrypted in `~/.config/garmin/connect-personal-api-key`, which only your user can read. Garmin's own Python client uses the same file, so `garm logout` logs that out too. The key still works at Garmin until you delete it on the token page.

In a script, you can set `GARMIN_API_KEY` instead.

## Use

```sh
garm today --date yesterday
garm sleep --date 2026-03-01                    # one day, as JSON
garm steps --from 2026-02-01 --to 2026-02-28    # both days included
garm steps --table                              # the last 7 days, as a table
garm activities --type running --min-distance 10km --sort distance
garm get '/usersummary-service/usersummary/daily?calendarDate=2026-03-01'
```
