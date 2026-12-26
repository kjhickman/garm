# garmin

`garmin` reads your own data from Garmin's Personal API. `garmin today` shows a day on one screen. The endpoint commands print JSON that you can use in a script, and some of them print a table if you ask for one. It's written in [Blood](https://github.com/anomalyco/blood).

## Install it

You need Blood 0.0.23, Clang 16 or later, and `curl`. Build the binary, then copy it to a directory on your `PATH`, such as `~/.local/bin`:

```sh
blood build
mkdir -p ~/.local/bin
install garmin ~/.local/bin/
```

Blood breaks compatibility between releases, so `package.blood` pins the version.

## Log in

1. Create a key on [Garmin's Personal API token page](https://connect.garmin.com/app/settings/personalApiToken).
2. Run `garmin login` and paste the key. The terminal doesn't show it.

`garmin` checks the key with Garmin and saves it, so you can run commands from any directory. You can also pipe the key in, for example with `pbpaste | garmin login`. Keys expire, and Garmin doesn't say when. When yours does, create a new one and run `garmin login` again.

`garmin status` checks your key with Garmin and says where the key is.

`garmin` saves the key in `$XDG_CONFIG_HOME/garmin/connect-personal-api-key`, or in `~/.config/garmin/connect-personal-api-key` if that variable isn't set. The file isn't encrypted, but only your user can read it. Garmin's own Python client keeps its key in the same file, so the two share a login.

`garmin logout` deletes the key and the saved token from your computer, which logs out the Python client too. The key still works at Garmin until you delete it on the token page.

In a script, you can set `GARMIN_API_KEY` instead. When it's set, `garmin` uses it and ignores the saved key.

## Use it

```sh
garmin today                                      # your day on one screen
garmin today --date yesterday
garmin sleep                                      # today, as JSON
garmin sleep --date 2026-03-01
garmin steps                                      # the last 7 days
garmin steps --from 2026-02-01 --to 2026-02-28    # both days included
garmin steps --date 2026-02-14                    # just that day
garmin activity-download 1234567890 -o run.zip
garmin get '/usersummary-service/usersummary/daily?calendarDate=2026-03-01'
```

A date is `YYYY-MM-DD`, `today` or `yesterday`. `garmin` on its own lists every command, and `garmin COMMAND --help` lists its options. `garmin get` reads any other GET endpoint.

### See your day

```console
$ garmin today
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

`garmin` leaves out values that Garmin doesn't have, and shows `-` for a line without any. The screen takes five requests. If one of them fails, you get an error and no screen.

### Find activities

```sh
garmin activities --search hill --table
garmin activities --type running --min-distance 10km --sort distance
garmin activities --from 2026-01-01 --min-duration 45m --max-duration 1h30m
```

You can combine every filter. A distance needs its unit, `km` or `mi`. A duration is in whole hours, minutes, or both. `--sort` takes `date`, `distance` or `duration`, and puts the newest, farthest or longest first. `--reverse` turns the order around. Activities without a distance come last when you sort by distance, in either order, and the distance filters leave them out.

To print the name and ID of your latest activities:

```sh
garmin activities --limit 5 | jq -r '.[] | "\(.activityId) \(.activityName)"'
```

### Read a long range

On some endpoints, Garmin refuses a long range without saying how many days it accepts. `garmin` then asks for half as many days until Garmin agrees, and reads the rest of the range in pieces of that length. You get one list, oldest first, the same as if Garmin had sent it all at once. A note on stderr says how many requests this takes. If any of them fails, `garmin` prints no data.

This applies to every command that takes `--from` and `--to`, except `activities`, which has `--limit` and `--start` instead. Only lists can be joined. If Garmin refuses a long range and its shorter answers aren't lists, `garmin` tells you to ask for fewer days.

### Rate limits

If you send too many requests, Garmin refuses the next one and can say how long to wait. If the wait is short, `garmin` waits that long and sends the request once more. A message on stderr says how long the wait is. `garmin` exits with 1 if the wait is long, if Garmin doesn't give one, or if it refuses the request again.

### Print a table

Some commands take `--table`, which prints a table instead of JSON:

```console
$ garmin steps --from 2026-02-01 --to 2026-02-03 --table
Date        Steps  Goal  Distance (mi)
2026-02-01   8214  9000           3.91
2026-02-02  11630  9000           5.52
2026-02-03   6048  9060           2.87
```

Units, here and in `garmin today`, follow the measurement system set in your Garmin account: kilometers and kilograms for metric, miles and pounds for statute (US or UK). To switch, change the setting in Garmin Connect. The next command uses the new units. `garmin` never converts the JSON.

These commands have tables: `activities`, `body-battery`, `daily-summaries`, `hrv-summaries`, `sleep-summaries`, `steps`, `stress` and `weight-measurements`. A `-` means Garmin has no value. In `daily-summaries`, `BB` is Body Battery. If there's nothing to show, `garmin` says so on stderr and exits with 0.

### Output and exit codes

`today`, `status` and `--table` print text to stdout. JSON goes there exactly as Garmin sent it, plus a newline. If a [long range](#read-a-long-range) took several requests, you get one list, and each item in it is exactly as Garmin sent it. Messages go to stderr. If Garmin has nothing for a day, some endpoints send an empty answer, and `garmin` prints nothing unless you asked for a table.

| Exit code | Meaning |
|---|---|
| 0 | It worked |
| 1 | You aren't logged in, or Garmin, the network or a file got in the way |
| 2 | The command line was wrong |

## How the token cache works

Garmin trades your key for a token that lasts 24 hours. `garmin` saves the token in `$XDG_CACHE_HOME/garmin/token.json`, or in `~/.cache/garmin/token.json` if that variable isn't set. Only your user can read the file. It holds the token, its expiry time, and a SHA-256 hash of the key, but not the key.

`garmin` asks for a new token when the saved one has 5 minutes or less left, belongs to another key, or can't be read. `garmin status` always asks for a new one, because that checks the key. If Garmin turns down a saved token, `garmin` replaces it and tries once more. The only other request it sends again is one that hit a [rate limit](#rate-limits). You can delete the file at any time, and `garmin logout` deletes it too.

## Why it runs curl

Blood has its own TLS, but its authors describe it as unaudited and not for production. These requests carry a credential for your health data, so `garmin` runs the system's `curl` instead. It passes the key and the token to `curl` on stdin, so they don't appear in `ps`.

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

The lines of `garmin today` are a list too, in `day_lines()` in `today.blood`.
