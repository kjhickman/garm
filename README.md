# garmin

`garmin` reads your own data from Garmin's Personal API and prints the JSON, so you can use it in a terminal or a script. It's written in [Blood](https://github.com/anomalyco/blood).

## Build it

You need Blood 0.0.23, Clang 16 or later, and `curl`.

```sh
blood build
```

This writes the binary to `./garmin`. Blood breaks compatibility between releases, so `package.blood` pins the version.

## Set up your key

1. Create a key on [Garmin's Personal API token page](https://connect.garmin.com/app/settings/personalApiToken).
2. Set `GARMIN_API_KEY` in your environment, or put it in a file named `.env` in the directory you run `garmin` from:

```sh
GARMIN_API_KEY=your-key
```

The environment wins if both are set. This repository's `.gitignore` covers `.env`.

## Use it

```sh
garmin sleep                                      # today
garmin sleep --date 2026-03-01
garmin steps                                      # the last 7 days
garmin steps --from 2026-02-01 --to 2026-02-28    # both days included
garmin steps --date 2026-02-14                    # just that day
garmin activities --limit 5 --type running
garmin activity-download 1234567890 -o run.zip
garmin get '/usersummary-service/usersummary/daily?calendarDate=2026-03-01'
```

`garmin` on its own lists every command, and `garmin COMMAND --help` lists its options. `garmin get` reads any other GET endpoint.

To print the name and ID of your latest activities:

```sh
garmin activities --limit 5 | jq -r '.[] | "\(.activityId) \(.activityName)"'
```

JSON goes to stdout exactly as Garmin sent it, plus a newline. Messages go to stderr. If Garmin has nothing for a day, some endpoints send an empty answer, and `garmin` prints nothing.

| Exit code | Meaning |
|---|---|
| 0 | It worked |
| 1 | Garmin, the network, or a file got in the way |
| 2 | The command line was wrong |

## How the token cache works

Garmin trades your key for a token that lasts 24 hours. `garmin` saves the token in `$XDG_CACHE_HOME/garmin/token.json`, or in `~/.cache/garmin/token.json` if that variable isn't set. Only your user can read the file. It holds the token, its expiry time, and a SHA-256 hash of the key, but not the key.

`garmin` asks for a new token when the saved one has 5 minutes or less left, belongs to another key, or can't be read. If Garmin turns down a saved token, `garmin` replaces it and tries once more. It never retries anything else. You can delete the file at any time.

## Why it runs curl

Blood has its own TLS, but its authors describe it as unaudited and not for production. These requests carry a credential for your health data, so `garmin` runs the system's `curl` instead. It passes the key and the token to `curl` on stdin, so they don't appear in `ps`.

## Add an endpoint

Add a row to `endpoints()` in `endpoints.blood`:

```blood
Endpoint { name: "hrv", help: "Heart rate variability for a day", params: .Day, path: "/hrv-service/hrv/{date}" },
```

`params` picks the arguments the command takes and the placeholders it fills in `path`. `Params`, in the same file, lists them. If the endpoint sends a ZIP, add `reply: .Zip` and the command saves a file instead of printing. Then run `blood test`.
