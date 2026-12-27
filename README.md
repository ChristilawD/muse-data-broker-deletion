# Data Broker Deletion — A Muse Skill

Made for Muse. Your Muse agent installs, runs, and manages this workflow with you. Manual steps are included so you can follow along or run it yourself.

Data brokers collect and sell your personal information: name, emails, address history, shopping habits, and more. This guide sets up a free tool that emails 750+ registered brokers and legally asks each one to delete your data and stop selling it.

You do not need to be technical. Follow the steps in order, tick each box, and stop whenever you like. Nothing sends until you approve it.

Tool repo: https://github.com/gary23w/f-ck_data_brokers (free, open source, Python)
Alias service: https://app.simplelogin.io

## Using your Muse AI agent to manage this

If you use Muse, your agent can do most of this with you. Install the skill, then talk to it in plain words.

### Install the skill

1. Download this package and unzip it.
2. Copy the folder to `~/workspace/custom-skills/data_broker_deletion/` in your Muse workspace, keeping `SKILL.md`, `skill.yaml`, and the README files together.
3. Start a new chat and say: "Use the data broker deletion skill to set me up."

### What to ask your agent

- "Review the tool repo before we install anything." Your agent should audit the code and explain limits in plain words.
- "Walk me through setup one prompt at a time." Paste each terminal prompt into chat and follow its answer. Never paste passwords or API keys.
- "Check my SimpleLogin setup in the browser." With browser control, your agent can verify Premium, default mailbox, and API key location. It should not create keys or change settings without your say-so.
- "Draft the first letters and show me one before sending." Read the draft yourself and approve the first batch.
- "Automate it on my remote box, no approval per run, status email after each trigger, daily report at 7am." Your agent builds the wrapper, schedule, reply tagging, alias map, and 7-day alias cleanup, then verifies with a test run.
- "Check my email for broker replies." Your agent classifies replies, tags Complete versus Attention, and tells you which confirmation links need your click.
- "Set this up for my spouse too." Separate state folder, their consent, their details, aliases under your Premium if they have no Proton account.

### Guardrails to give your agent

- Secrets never in chat. You type passwords and API keys into terminal prompts or a private env file yourself.
- First batch needs your explicit approval after reading a draft. Later automation scope is your written choice.
- Complete replies get labeled, marked read, and archived. Attention replies stay unread.
- A read confirmation email means you handled it.
- Status report after every automated run, daily progress report at your chosen time.
- Alias map kept current, aliases deleted 7 days after a broker is marked done.
- Honest reporting: sent is not deleted, broker done is a claim, rate limits are normal.

### Example first message

"Use the data broker deletion skill. I use Proton Mail with Bridge on my home server. Walk me through setup, draft first, nothing sends without my approval."

## How it works, in plain words

1. The tool writes a legal deletion letter for each broker, using your state's privacy law.
2. Each letter sends from a unique throwaway email alias, so brokers never learn your real address from the From line and replies stay separated.
3. Replies land in your normal inbox. The tool reads them and tracks who said done, who needs attention, and who is overdue.
4. It runs on a schedule, a few letters at a time, because the alias service limits how fast new aliases can be created.

Honest limits: state laws bind large brokers only, letters also ask deletion under each broker's own policy, a broker saying done is a claim not proof, and full coverage takes weeks. Some brokers reply with a confirmation link you click. Some only accept web forms; the tool lists those for manual handling.

## Pick your setup

**Option A — Local.** Runs on your own computer when you run it. Simplest. Good for trying it out. Letters only send while your computer is on and you run the command.

**Option B — Remote box.** Runs on an always-on computer you control: a home server, old laptop, Raspberry Pi, or small cloud server. Sends and checks replies every 6 hours by itself and emails you reports. This is the set-and-forget option.

Both options use the same steps below. Remote-only steps are marked **[Remote]**.

## Pick your email

- Proton Mail: follow [README-proton.md](README-proton.md) for the mail-specific steps.
- Gmail: follow [README-gmail.md](README-gmail.md) for the mail-specific steps.

Everything else is in this file.

## Step 1 — Gather your details

- [ ] Full legal name, plus every name variant brokers may hold: maiden name, previous married name, common misspellings. Current legal name first.
- [ ] Primary email address (Proton or Gmail). Replies land here.
- [ ] Other email addresses brokers may hold: old Gmail, Outlook, work, school.
- [ ] City and state you live in now. This sets which state law your letters cite.
- [ ] Past states and rough years, optional. Helps brokers match old records.

Never give brokers your street address, phone number, date of birth, or ID numbers. Letters carry name, emails, and city/state only.

Doing this for someone else? Get their clear consent first, and use their details. Letters state the request is their own. Use a separate state folder per person, see Step 7.

## Step 2 — SimpleLogin aliases

SimpleLogin creates the throwaway alias for each broker.

- [ ] Go to https://app.simplelogin.io and sign in.
- [ ] Confirm Premium. Free accounts cap at 10 aliases and this needs one per broker. Proton Unlimited includes SimpleLogin Premium once linked. A family member with Premium can add your email as a verified mailbox under their account instead; it does not need to be their default.
- [ ] Mailboxes: your primary email is listed and verified. New Mailbox → enter email → Create → click the verification link sent to that inbox.
- [ ] Account menu (top right) → API Keys → re-authenticate → create a key. Copy it once. You will paste it into a private file on the computer in Step 5. Never paste it into chat, email, or screenshots.

## Step 3 — Install Python and the tool

Windows:
- [ ] Install Python from https://www.python.org/downloads/ and tick "Add python.exe to PATH".
- [ ] Install Git from https://git-scm.com/download/win.
- [ ] Open PowerShell.

Mac:
- [ ] Open Terminal. Run `python3 --version`. If missing, install from https://www.python.org/downloads/.
- [ ] Run `git --version`. If prompted, install the developer tools.

Linux:
- [ ] `sudo apt install python3 git` on Debian/Ubuntu, or your distro equivalent.

All systems:

```bash
git clone https://github.com/gary23w/f-ck_data_brokers.git ~/fdb-tool
cd ~/fdb-tool
python3 fuck_data_brokers.py --help
```

Windows note: if `python3` is not found, use `python` instead in every command.

## Step 4 — Mail setup

Follow your email guide now, then come back:

- Proton: [README-proton.md](README-proton.md)
- Gmail: [README-gmail.md](README-gmail.md)

## Step 5 — Private settings file

Create a folder and a private file holding your keys. Replace the placeholder values.

Mac/Linux:

```bash
mkdir -p ~/.fuck_data_brokers
nano ~/.fuck_data_brokers/env
chmod 600 ~/.fuck_data_brokers/env
```

Windows PowerShell:

```powershell
mkdir $HOME\.fuck_data_brokers
notepad $HOME\.fuck_data_brokers\env
```

File contents, one per line, no quotes, no spaces around `=`:

```
FDB_SIMPLELOGIN_API_KEY=paste-key-here
```

Gmail users add two more lines from the Gmail guide. Proton users add lines only if Bridge is not in Docker, see the Proton guide.

## Step 6 — Profile, brokers, first letters

```bash
cd ~/fdb-tool
python3 fuck_data_brokers.py setup
```

Answer with your name, primary email (choose reply-only if you want it left out of letters), other emails, city, and state. Primary email must be the mailbox your aliases forward to, or validation fails later.

Then:

```bash
python3 fuck_data_brokers.py setup --simplelogin auto
python3 fuck_data_brokers.py brokers
python3 fuck_data_brokers.py letters
```

- [ ] `brokers` downloads the registry, about 1,000 brokers.
- [ ] `letters` drafts the first 20. Open one draft and read it fully. Check the From alias, the law cited for your state, and your details. Nothing has sent yet.

## Step 7 — First send

Mac/Linux:

```bash
set -a; . ~/.fuck_data_brokers/env; set +a
python3 fuck_data_brokers.py send
python3 fuck_data_brokers.py status
```

Windows PowerShell: set each line from the env file first, for example `$env:FDB_SIMPLELOGIN_API_KEY="paste-key-here"`, then run send and status.

- [ ] Type your mail password at the prompt if asked. It is not saved unless you chose remember.
- [ ] Expect about 5 sent, then a rate-limit message (HTTP 429). That is SimpleLogin limiting new aliases. Normal.
- [ ] Run `send` again later to drain the queue. It resumes safely with no duplicates.
- [ ] Replies arrive within hours. Confirmation emails: click confirm. Never click "I didn't make this request".

Second person on the same computer: set `FDB_HOME` to a separate folder before every command, for example `export FDB_HOME=$HOME/.fuck_data_brokers-wendy`, and repeat Steps 5 to 7 with their details and keys.

## Step 8 — Automation [Remote]

Local users can stop here and run `send` plus `inbox` whenever they like:

```bash
python3 fuck_data_brokers.py inbox
python3 fuck_data_brokers.py status
```

Remote box users, schedule it:

1. Create wrapper `~/fdb-tool/run-auto.sh` from your email guide.
2. Make it executable: `chmod 700 ~/fdb-tool/run-auto.sh`
3. Test it once by hand and read the log.
4. Schedule every 6 hours, plus a daily report at a time you choose.

Linux/Mac cron (`crontab -e`):

```cron
0 */6 * * * /home/YOU/fdb-tool/run-auto.sh
0 7 * * * /home/YOU/fdb-tool/daily-report.sh
```

Windows: Task Scheduler → Create Task → trigger every 6 hours → action runs your wrapper script. A Windows box that sleeps will miss runs and catch up next time.

## Step 9 — Reply housekeeping

- Complete replies: label Complete, mark read, archive out of the inbox.
- Needs attention: label Attention, leave unread. These are confirmations, declines, and requests for more information.
- A confirmation email you already read means you handled it. Treat read plus confirm as complete.
- Decode full message and strip HTML before keyword matching in any tagging script. OneTrust and Superset send HTML mail.
- Export an alias map CSV each run: broker, alias, alias ID, request reference, state, sent date. Delete an alias 7 days after the broker is marked done.

## Troubleshooting

- "Forwarding only to your configured mailbox": profile primary email does not match the mailbox aliases forward to. Fix profile, rerun `setup --simplelogin auto`.
- "Saved mail settings belong to another address": run `setup --mail clear`, redo mail setup.
- "Provider refused that password": mail password is wrong type. Proton needs the Bridge password, Gmail needs an app password. See your email guide.
- HTTP 429: alias rate limit. Wait, rerun. Queue resumes.
- HTTP 401 from SimpleLogin: API key wrong or truncated. Regenerate and update the env file.
- Certificate verification failed (Proton): connect to Bridge on 127.0.0.1 and set the certificate file. See the Proton guide.

## Expectations

- About 900 brokers accept email. At rate limits, full drain takes weeks.
- Form-only brokers need manual web forms. The tool writes form sheets for those.
- Overdue requests get chased by the tool on later runs.
- Keep the env file private. Anyone with the API key and mail password can send as your aliases.