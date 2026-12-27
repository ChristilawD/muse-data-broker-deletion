# Data Broker Deletion

## Choose the route

- Use the open-source tool at https://github.com/gary23w/f-ck_data_brokers. It generates legal deletion and opt-out letters to 750+ registered brokers, sends from the user's own mailbox, and tracks replies and follow-ups.

- Audit before installing. Check for eval, exec, and unexpected network calls. Verified Dec 2026: no eval or exec, network use is broker registries, configured SMTP, and credential storage.

- Explain the limits plainly. State privacy laws bind large brokers only, deletion covers data the user provided plus a policy request for the rest, and each letter gives the broker the user's name and email, so a broker without a record may gain one.

- Recommend per-broker SimpleLogin aliases over a single alias. One random alias per broker isolates replies and lets the user delete an alias after completion. Free SimpleLogin caps at 10 aliases, so Premium is required. Proton Unlimited includes SimpleLogin Premium once linked.

- Run the tool on an always-on host the user controls, ideally where their mail bridge already runs. State lives in `~/.fuck_data_brokers/state.json` or `FDB_HOME` for a second person.

## Collect the profile

- Ask for full legal name plus every name variant brokers may hold, such as maiden and previous married names. Current legal name stays primary.

- Ask for primary mailbox, other email addresses brokers may hold, and current city and state. Current residence sets the legal jurisdiction. Past states and rough years help matching.

- Never collect or send street address, phone, date of birth, or government ID numbers. Letters carry name, emails, and city and state only.

- Get explicit consent before sending for another person. Letters state the request is the person's own.

- Set the profile primary email to the mailbox aliases forward to, marked reply-only if the user wants it left out of letters. A mismatch fails SimpleLogin validation with a forwarding-only error.

## Set up mail

- Follow the Proton workflow in README-proton.md beside this skill when the user uses Proton Mail Bridge.

- Follow the Gmail workflow in README-gmail.md beside this skill when the user uses Gmail.

- Keep secrets out of chat. The user types passwords and API keys into the tool prompt or a chmod 600 env file on the host. Read a Bridge password from container logs at runtime only when the user approves that pattern, and never store or print it.

- Draft the first 20 letters with `letters` and show the user one full draft before any send. Confirm From address, legal citation, and details block.

- Expect SimpleLogin rate limits. Alias creation throttles at about 5 per burst with HTTP 429. Send is resumable and queued letters drain on later runs without duplicates.

## Automate and report

- Wrap `auto --send --inbox --limit 20` in a script that loads the env file, sets `FDB_SIMPLELOGIN_API_KEY`, `FDB_SMTP_PASS`, and `FDB_IMAP_PASS`, logs each run, and emails a status report after each trigger.

- Schedule every 6 hours to drain the queue as fast as rate limits allow. Add a daily progress report at the user's chosen time. Confirm the schedule and the no-approval scope in writing before enabling.

- Tag replies over IMAP. Complete replies get a Complete label, marked read, and archived. Replies needing action get an Attention label and stay unread. A read confirmation email means the user handled it, so treat read plus confirm as complete.

- Decode full MIME and strip HTML before keyword matching. Broker platforms such as OneTrust and Superset send HTML confirmation mail that plain text peeks miss.

- Export an alias map CSV each run with broker, alias, alias ID, request reference, state, and sent date. Delete an alias 7 days after the broker is marked done, and log deletions in the status report.

- Report honestly. A sent letter is not a deletion, and a broker saying done is a claim, not proof. Verification emails need the user to click confirm, and never click a did-not-request link.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers) for the tool, broker registry, and letter templates. Verify recent commits and read the code before installing.

- [SimpleLogin](https://app.simplelogin.io) for Premium plan, mailboxes, and API keys. Verify plan shows Premium managed by Proton when linked, default mailbox is verified, and API Keys sits in the account menu behind re-authentication.
