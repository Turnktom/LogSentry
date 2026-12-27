# LogSentry

A C++ command-line tool that reads Linux SSH logs and warns about
addresses that look like they are guessing passwords.

I'm a Computer Science student with a minor in cybersecurity, and I want
to understand how attacks show up in real logs.

## How it will work

1. Read a log file line by line
2. Pick out failed logins: time, username and IP address
3. Count recent failures for each address
4. Print an alert when there are too many in a short time

## Plan

- [ ] Log parser
- [ ] Brute-force detection
- [ ] Text and JSON output
- [ ] Fake log generator for testing
- [ ] Detect one address trying many usernames

## Status

Planning. Nothing runs yet.

Only use it on logs from machines you own or have permission to check.