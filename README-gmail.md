# Gmail Steps

Start in [README.md](README.md). This file covers only the Gmail-specific parts: Steps 4, 5, and 8.

Tool repo: https://github.com/gary23w/f-ck_data_brokers

## Prerequisites

- [ ] SimpleLogin Premium, your own or a family member's account with your Gmail added as a verified mailbox. Free caps at 10 aliases.
- [ ] Gmail with 2-Step Verification on

## Gmail app password

The tool cannot use your normal Google password. It needs an app password.

1. Go to myaccount.google.com → Security.
2. Turn on 2-Step Verification if it is off.
3. Security → App passwords → create one named e.g. `data-broker-tool`.
4. Copy the 16-character password. It goes in the private env file only, never chat or email.

## Mail setup prompts

```bash
cd ~/fdb-tool
python3 fuck_data_brokers.py setup --mail smtp
```

Answer each prompt:

- SMTP server: `smtp.gmail.com:587`
- SMTP security: `starttls`
- SMTP username: your full Gmail address
- IMAP server: `imap.gmail.com:993`
- IMAP security: `ssl`
- IMAP username: same Gmail address
- Certificate file: Enter for system trust

## Env file additions

Add these lines to the env file from README Step 5:

```
FDB_SMTP_PASS=gmail-app-password
FDB_IMAP_PASS=gmail-app-password
```

## Automation wrapper [Remote]

`~/fdb-tool/run-auto.sh`:

```bash
#!/usr/bin/env bash
set -u
cd "$HOME/fdb-tool"
set -a; . "$HOME/.fuck_data_brokers/env"; set +a
export LOG="$HOME/.fuck_data_brokers/auto-$(date +%F-%H%M).log"
python3 fuck_data_brokers.py auto --send --inbox --limit 20 > "$LOG" 2>&1
python3 fuck_data_brokers.py status >> "$LOG" 2>&1
```

Windows local: use Task Scheduler, or just run send and inbox by hand. See README Step 8.

Status and daily report email: send through smtp.gmail.com:587 STARTTLS with the app password, To your own Gmail.

Reply tagging: Gmail labels are IMAP folders. Create `DataBrokers-Complete` and `DataBrokers-Attention` labels in Gmail or over IMAP. Archive means remove from INBOX while keeping the label. Rules are in README Step 9.

Gmail sending limits apply. The every-6-hours cadence stays well under them.
