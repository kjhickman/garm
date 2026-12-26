# garm

`garm` reads your own data from Garmin's Personal API. `garm today` shows a day on one screen. The endpoint commands print JSON that you can use in a script, and some of them print a table if you ask for one. It's written in [Blood](https://github.com/anomalyco/blood).

## Install it

You need Blood 0.0.24 and Clang 16 or later. Build the binary, then copy it to a directory on your `PATH`, such as `~/.local/bin`:

```sh
blood build
mkdir -p ~/.local/bin
install garm ~/.local/bin/
```

Blood breaks compatibility between releases, so `package.blood` pins the version.

`blood build` makes an optimized build. `blood run` makes an unoptimized one unless you pass `--release`. Use the optimized build with your real key, because it's the only one that the checks in [How it connects to Garmin](#how-it-connects-to-garmin) were made on.

## Log in

1. Create a key on [Garmin's Personal API token page](https://connect.garmin.com/app/settings/personalApiToken).
2. Run `garm login` and paste the key. The terminal doesn't show it.

`garm` checks the key with Garmin and saves it, so you can run commands from any directory. You can also pipe the key in, for example with `pbpaste | garm login`. Keys expire, and Garmin doesn't say when. When yours does, create a new one and run `garm login` again.

`garm status` checks your key with Garmin and says where the key is.

`garm` saves the key in `$XDG_CONFIG_HOME/garmin/connect-personal-api-key`, or in `~/.config/garmin/connect-personal-api-key` if that variable isn't set. The file isn't encrypted, but only your user can read it. Garmin's own Python client keeps its key in the same file, so the two share a login.

`garm logout` deletes the key and the saved token from your computer, which logs out the Python client too. The key still works at Garmin until you delete it on the token page.

In a script, you can set `GARMIN_API_KEY` instead. When it's set, `garm` uses it and ignores the saved key.

## Use it

```sh
garm today                                      # your day on one screen
garm today --date yesterday
garm sleep                                      # today, as JSON
garm sleep --date 2026-03-01
garm steps                                      # the last 7 days
garm steps --from 2026-02-01 --to 2026-02-28    # both days included
garm steps --date 2026-02-14                    # just that day
garm activity-download 1234567890 -o run.zip
garm get '/usersummary-service/usersummary/daily?calendarDate=2026-03-01'
```

A date is `YYYY-MM-DD`, `today` or `yesterday`. `garm` on its own lists every command, and `garm COMMAND --help` lists its options. `garm get` reads any other GET endpoint.

### See your day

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

`garm` leaves out values that Garmin doesn't have, and shows `-` for a line without any. The screen takes five requests, which `garm` sends together. If one of them fails, you get an error and no screen.

### Find activities

```sh
garm activities --search hill --table
garm activities --type running --min-distance 10km --sort distance
garm activities --from 2026-01-01 --min-duration 45m --max-duration 1h30m
```

You can combine every filter. A distance needs its unit, `km` or `mi`. A duration is in whole hours, minutes, or both. `--sort` takes `date`, `distance` or `duration`, and puts the newest, farthest or longest first. `--reverse` turns the order around. Activities without a distance come last when you sort by distance, in either order, and the distance filters leave them out.

To print the name and ID of your latest activities:

```sh
garm activities --limit 5 | jq -r '.[] | "\(.activityId) \(.activityName)"'
```

### Read a long range

On some endpoints, Garmin refuses a long range without saying how many days it accepts. `garm` then asks for half as many days until Garmin agrees, and reads the rest of the range in pieces of that length, eight pieces at a time. You get one list, oldest first, the same as if Garmin had sent it all at once. A note on stderr says how many requests this takes. If any of them fails, `garm` prints no data.

This applies to every command that takes `--from` and `--to`, except `activities`, which has `--limit` and `--start` instead. Only lists can be joined. If Garmin refuses a long range and its shorter answers aren't lists, `garm` tells you to ask for fewer days.

### Rate limits

If you send too many requests, Garmin refuses the next ones and can say how long to wait. If the wait is short, `garm` waits that long and sends the refused request once more. When Garmin refuses several requests that `garm` sent together, `garm` waits once, for the longest of their waits, and sends only those requests again. A message on stderr says how long the wait is. `garm` exits with 1 if a wait is long, if Garmin doesn't give one, or if it refuses a request again.

### Print a table

Some commands take `--table`, which prints a table instead of JSON:

```console
$ garm steps --from 2026-02-01 --to 2026-02-03 --table
Date        Steps  Goal  Distance (mi)
2026-02-01   8214  9000           3.91
2026-02-02  11630  9000           5.52
2026-02-03   6048  9060           2.87
```

Units, here and in `garm today`, follow the measurement system set in your Garmin account: kilometers and kilograms for metric, miles and pounds for statute (US or UK). To switch, change the setting in Garmin Connect. The next command uses the new units. `garm` never converts the JSON.

These commands have tables: `activities`, `body-battery`, `daily-summaries`, `hrv-summaries`, `sleep-summaries`, `steps`, `stress` and `weight-measurements`. A `-` means Garmin has no value. In `daily-summaries`, `BB` is Body Battery. If there's nothing to show, `garm` says so on stderr and exits with 0.

### Output and exit codes

`today`, `status` and `--table` print text to stdout. JSON goes there exactly as Garmin sent it, plus a newline. If a [long range](#read-a-long-range) took several requests, you get one list, and each item in it is exactly as Garmin sent it. Messages go to stderr. If Garmin has nothing for a day, some endpoints send an empty answer, and `garm` prints nothing unless you asked for a table.

| Exit code | Meaning |
|---|---|
| 0 | It worked |
| 1 | You aren't logged in, or Garmin, the network or a file got in the way |
| 2 | The command line was wrong |

## How the token cache works

Garmin trades your key for a token that lasts 24 hours. `garm` saves the token in `$XDG_CACHE_HOME/garmin/token.json`, or in `~/.cache/garmin/token.json` if that variable isn't set. Only your user can read the file. It holds the token, its expiry time, and a SHA-256 hash of the key, but not the key.

`garm` asks for a new token when the saved one has 5 minutes or less left, belongs to another key, or can't be read. `garm status` always asks for a new one, because that checks the key. If Garmin turns down a saved token, `garm` replaces it and sends the requests that Garmin turned down once more. The only other requests that `garm` sends again are ones that hit a [rate limit](#rate-limits). Blood's HTTP client can repeat a request too, in [one case](#the-request-that-bloods-client-repeats). You can delete the file at any time, and `garm logout` deletes it too.

## How it connects to Garmin

`garm` sends its requests with Blood's own HTTP client, over Blood's own TLS. Earlier versions ran the system's `curl` once for every request, and each `curl` opened a new connection. Now `garm` sends requests together and keeps its connections open between them. On one Mac, `garm today` took 0.9 seconds with `curl` and takes 0.2 seconds now. A year of steps took 2.2 seconds and takes 0.7 seconds.

### The TLS isn't audited

Blood's authors call its TLS and cryptography "early pre-alpha and unaudited", and they say not to use them in production. `garm` uses them to carry your key, your token, and your health data. A flaw in them could let someone on the network between you and Garmin read all three, or answer in Garmin's place. The TLS library that `curl` uses has had many years of attacks and fixes. Blood's has had no audit.

These facts limit what a flaw can cost you:

- The key is for Garmin's Personal API, which Garmin describes as a way to retrieve your own data. The key isn't your Garmin password, and `garm` never asks for that.
- You can delete the key on [Garmin's Personal API token page](https://connect.garmin.com/app/settings/personalApiToken) at any time, and its tokens stop working with it. Delete it if you think someone else has it.
- `garm` sends the key only when it trades the key for a token. Every other request carries the token, which lasts 24 hours.
- `garm` connects to `personal.connectapi.garmin.com` and to no other host, and only over HTTPS. It doesn't follow redirects. It refuses to connect if that name leads to a private address.

With Blood 0.0.24, a test build of `garm` refused each of these: another site's server in Garmin's place, a server with a certificate that it signed itself, and Garmin's own server after the test set the clock 30 years ahead. Those checks catch the plain mistakes. They don't replace an audit.

If you don't want this risk, use commit `2c664b7`, the last one that ran `curl`.

### The certificates it trusts

`garm` trusts the certificate authorities in `/etc/ssl/cert.pem`, the file that the system's `curl` reads on macOS. If that file is missing or empty, `garm` uses the authorities that Blood finds for your operating system. On macOS those come from the Keychain, and asking the Keychain adds 0.2 seconds to every run that connects.

`garm` reads the file and not the Keychain, so on macOS it doesn't see what you changed in the Keychain. It doesn't trust an authority that you added there. It still trusts an authority that you marked as untrusted there, if the file lists it.

### Proxies

`garm` connects to Garmin directly. It ignores `HTTPS_PROXY`, `ALL_PROXY`, and `NO_PROXY`, which earlier versions obeyed because `curl` does. If your network reaches the internet only through a proxy, `garm` can't connect. If a proxy on your network decrypts TLS and signs with its own certificate authority, `garm` refuses its certificates unless `/etc/ssl/cert.pem` lists that authority.

### The request that Blood's client repeats

`garm` repeats a request only after Garmin turns down a saved token or sets a rate limit. Blood's client adds one case of its own. If Garmin closes a connection that `garm` kept open, and a GET on that connection gets no part of an answer, the client sends that GET once more on a new connection. The client never repeats the request that carries the key.

## Add an endpoint

Add a row to `endpoints()` in `endpoints.blood`:

```blood
Endpoint { name: "hrv", help: "Heart rate variability for a day", params: .Day, path: "/hrv-service/hrv/{date}" },
```

`params` picks the arguments the command takes and the placeholders it fills in `path`. `Params`, in the same file, lists them. If the endpoint sends a ZIP, add `reply: .Zip` and the command saves a file instead of printing. Then run `blood test`.

To give a command `--table`, add its columns to the row:

```blood
Endpoint { name: "body-battery", help: "Daily Body Battery", params: .Range, path: "/wellness-service/...", table: .Some(Table {
    columns: [
        Column { heading: "Date", field: "date", kind: .Text },
        Column { heading: "Charged", field: "charged", kind: .Whole },
    ]
}) },
```

`field` is where each row of the answer keeps the value, with dots between nested keys. `kind` says what the value is and the unit Garmin sends it in. `Kind`, in `tables.blood`, lists them. A distance or weight column converts itself and adds its unit to the heading. If the list of rows is under a key instead of at the top of the answer, name the key with `rows: "data"`. Add a sample answer and its table to `samples()` in `tables_tests.blood`, because the tests fail without one.

The lines of `garm today` are a list too, in `day_lines()` in `today.blood`.
