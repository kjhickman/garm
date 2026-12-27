This is a Blood package. Run `blood guide` before writing any Blood.

After edits, run `blood check`, `blood lint` and `blood test`. CI runs all three.

`./garm` uses the real API key and reads real health data, and `garm logout` deletes the saved login. Unless asked to use the real account, try changes in tests, against the fake Garmin in `fake_garmin_tests.blood`.

## Commits

Use Conventional Commits, such as `feat: add hydration command`. Write only the subject line, with no body. Aim for 50 characters and never go over 72.
