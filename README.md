# gofapup

gofapup is an SMTP test server in Python; a config file sets how it behaves.

## Overview

Sending mail from a half-built app is risky. One wrong loop and real customers get fifty copies of a welcome note. gofapup removes that risk. Your app talks to it as if it were a real mail host, and it keeps every message on your machine, where you can read the sender, the recipients and the subject.

It is handy in three places: while you write a new notice, while you chase a bug in an old one, and in automated checks that need to know a message was actually produced.

## Installation

There is just the one file, `gofapup`. Copy it somewhere on your path and allow it to execute. You can also build it from source and use that single binary. Nothing else needs to be set up, and removing it later means deleting one file.

## Usage

Run it in a spare terminal and leave it open:

```bash
gofapup
```

In a script, let it quit after a set number of messages so the job can finish on its own:

```bash
gofapup --expect 3 --timeout 60
```

Then point your app at `localhost`, port 29498, and trigger the action you want to see.

## Options

Put shared choices in `.gofapuprc` next to your project. Anything typed on the command line wins.

- `--expect N` waits for N messages and then exits.
- `--save DIR` writes each message out as a file you can open.
- `--batch-size N` sets how many messages one summary covers. The limit is 200 items.
- `--timeout N` closes quiet connections after N seconds, 60 unless changed.
- `--port N` moves the listener off 29498.
- `--config PATH` reads another settings file.

## Exit codes

| Code | What happened |
|---|---|
| 0 | all ok |
| 1 | problems found, for example fewer messages than expected |
| 4 | bad input, such as a port that is already taken |

## Example output

```
ready: localhost:29498
[10:14:02] welcome -> kai@example.test (text + html)
[10:14:03] welcome -> kai@example.test (second copy)
! duplicate of previous message
done: 2 of 3 expected
```

This run caught two things at once. The welcome note went out twice, and the third message, probably the admin notice, never arrived. Both are far cheaper to fix now than after launch.

## Limitations

gofapup never delivers anything onward. It is a dead end by design. It does not check logins and it does not offer encrypted connections, so switch those off in your development settings and be sure they stay on in production.

It also cannot tell you how a message will look in a particular mail reader, or whether a real provider would file it as junk. For layout, open the saved file and check by eye. For delivery, you need a real test with a real mailbox that you own.

Keep it local. Anyone who can reach the port can post to it. Saved messages often hold names and reset links, so clear the folder once you are done, and keep it out of version control. Heavy bursts are summarised in several groups, which is normal.

Organisations handling customer correspondence frequently institute verification procedures preceding publication, particularly where automated notifications incorporate personalised information. Incorporating interception into continuous integration establishes repeatable evidence regarding recipients, subjects and quantities, considerably simplifying investigation whenever colleagues report unexpected communications. Archiving representative captures additionally provides historical comparison following template redesigns, provider migrations or authentication reorganisations, although retention obligations concerning personal information deserve consideration beforehand, especially where development databases originate from production extracts.
