<p align="center">
  <img src="assets/banner.svg" alt="SOVEREIGN — Government Simulation Engine, Desktop Edition" width="100%">
</p>

<p align="center">
  <a href="https://github.com/chimpzig/SOVEREIGN-releases/releases"><img alt="Latest build" src="https://img.shields.io/github/v/release/chimpzig/SOVEREIGN-releases?include_prereleases&label=latest%20build&style=flat-square&color=7C96B5&labelColor=15171A"></a>
  <a href="https://github.com/chimpzig/SOVEREIGN-releases/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/chimpzig/SOVEREIGN-releases/total?label=downloads&style=flat-square&color=7C96B5&labelColor=15171A"></a>
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2010%20%2F%2011-7C96B5?style=flat-square&labelColor=15171A">
  <img alt="Stage" src="https://img.shields.io/badge/stage-development%20build-C9A227?style=flat-square&labelColor=15171A">
</p>

<p align="center">
  <b>Run a whole government inside your Discord server.</b><br>
  Constitution, elections, laws, courts, a treasury, a military, a map — hosted from your own PC.
</p>

<p align="center">
  <a href="#-download"><b>Download</b></a> ·
  <a href="#-set-it-up-in-ten-minutes"><b>Setup</b></a> ·
  <a href="#-what-your-players-can-do"><b>Commands</b></a> ·
  <a href="#-read-this-before-you-rely-on-it"><b>Good to know</b></a> ·
  <a href="#-when-something-goes-wrong"><b>Help</b></a>
</p>

---

## ▍ What this is

**SOVEREIGN** is a Windows application that turns a Discord server into a working nation.
You run the app; it runs a Discord bot for you; your members become citizens who vote, pass
laws, sue each other, get paid and get promoted.

Everything lives on your computer. There is no SOVEREIGN server, no account, and nothing is
sent anywhere except to Discord and (for update checks) GitHub.

This repository holds the **downloads only**. Each build is published under
[**Releases**](https://github.com/chimpzig/SOVEREIGN-releases/releases).

> [!NOTE]
> GitHub's sidebar says "2 tags" and shows no release because every build so far is marked
> *pre-release*. They are all on the [Releases page](https://github.com/chimpzig/SOVEREIGN-releases/releases).

## ▍ What is in it

| | Section | What it does |
|---|---|---|
| 🏛 | **Government** | Build institutions and offices from nine starting structures: presidential, parliamentary, constitutional or absolute monarchy, direct democracy, federal, military government, milsim high command, or blank |
| 📜 | **Constitution** | Articles with rules that decide which office may do what. Draft, amend, adopt, roll back |
| 🗳 | **Elections** | First past the post, ranked choice, proportional, referendums. Ballots are secret, including from the host |
| ⚖ | **Legislation** | Bills, votes by name, quorum, assent and veto. Laws can change seats, call elections, set taxes, ratify treaties |
| 🪙 | **Economy & Treasury** | Your own currency, a ledger that always balances, weekly salaries, income and transfer tax, budgets |
| 🧑‍⚖ | **Judiciary** | Players file cases, judges rule, and the ruling is enforced: fines, compensation, removal from office |
| 🎖 | **Military** | Ranks, units, service records, promotions, equipment lists. Organisation only; nothing fights |
| 🗺 | **Territories** | Draw your own map cell by cell, divide it into regions, place cities |
| 🤝 | **Diplomacy** | Record other nations, set relations, sign and ratify treaties |
| 🧾 | **Audit log** | Every action is recorded, including every time the host overrides the rules |

## ▍ Download

**Requires:** Windows 10 or 11, 64-bit.

1. Open the [**Releases page**](https://github.com/chimpzig/SOVEREIGN-releases/releases).
2. Take the newest build at the top.
3. Under **Assets**, pick one:

| File | Use it when |
|---|---|
| `SOVEREIGN-Setup-x.y.z.exe` | **Recommended.** Installs normally and **updates itself** |
| `SOVEREIGN-Portable-x.y.z.exe` | You want a single file with no installation. Does not update itself |

The other files (`latest.yml`, `.blockmap`) are for the updater. Ignore them.

## ▍ Set it up in ten minutes

### 1 · Install

Run `SOVEREIGN-Setup-….exe`.

> [!WARNING]
> Windows will show **"Windows protected your PC"**. The installer is not code-signed yet.
> Choose **More info → Run anyway**. Only ever download it from this page.

### 2 · Activate

The app opens on an activation screen.

- Paste your **promotional code** (it starts with `SVRN1.`) and press **Redeem**.
- Testers get a personal code from the developer.
- **Purchasing is not open yet.** The Purchase button is disabled and no payment can be taken.

### 3 · Preferences

Choose time format, backups, updates and whether closing the window hides to the tray.
All of it can be changed later under **Settings**.

### 4 · Found your nation

On the **Select a nation** screen press **Found a nation**. The wizard asks for a name, an accent
colour, your own name as host, and a starting government. You can keep up to three nations and pick which one is live each
time you launch.

You are now inside. The left side is the whole state; the bar along the bottom shows the health
of the database, the bot and updates.

### 5 · Connect Discord

Open **Discord Bot** in the sidebar. You are creating **your own bot**, so its token never
leaves your PC.

| # | Do this |
|---|---|
| 1 | Press **Open Developer Portal**, then **New Application**. Name it after your nation |
| 2 | On the application's **Bot** page press **Reset Token** and copy it. Discord shows it once |
| 3 | Back in SOVEREIGN, paste the token and press **Save token**. It is encrypted on your computer and never shown again |
| 4 | Press **Start**. The status turns to *online* |
| 5 | Press **Invite to server**, choose your server in the browser, and approve |
| 6 | In SOVEREIGN's **Servers** list, press **Authorise** next to that server |
| 7 | In the **Server** panel, press **Build server** |

Step 7 builds the whole server for you. The panel shows exactly what it will make before you
confirm:

| Category | Channels | Who sees it |
|---|---|---|
| **WELCOME** | `#welcome` `#laws` `#constitution` `#apply` | Everyone |
| **GOVERNMENT** | `#gazette` `#legislature` `#elections` `#courts` `#treasury` `#citizenship` `#audit-log` | Citizens |
| **COMMUNITY** | `#general` `#media` `#off-topic` `#bot-commands` | Citizens |
| **PUBLIC LIFE** | `#debate` `#campaigns` `#petitions` `#courtroom` `#press` | Citizens |
| **OFFICES OF STATE** | `#cabinet` `#chamber-floor` `#judges-chambers` `#command` … one per branch | Whoever holds office in that branch |
| **VOICE** | Public Square · Assembly Hall · Courtroom | Citizens |

It also creates a **Citizen** role and **one role for every office** in your government
(President, Senator, Chief Justice …), handed out and taken back automatically as people gain
and lose office.

Every channel opens with a **guide from the bot**: what the channel is for, who may do what in
it, and which commands to use. If your channels existed before the build, press **Post channel
guides** to send the guides to them.

**Citizenship is the verification system.** A new member sees only WELCOME. They apply with
`/citizen apply`; when approved they get the Citizen role and the rest of the server opens.
Suspend or revoke their citizenship and it closes again.

> [!TIP]
> **Build server never changes or deletes anything that already exists.** A role or channel with
> the same name is adopted as it is. Channels you made yourself stay visible to whoever sees
> them now. Press the button again after adding offices to create their roles.

> [!NOTE]
> The bot needs no privileged intents, so nothing has to be switched on in the Developer
> Portal. In your server it needs **Manage Channels** and **Manage Roles**; the invite link asks
> for both. Keep the bot's own role **near the top** of the role list so it can hand roles out.
> **The rules write themselves.** SOVEREIGN posts the **basic law** in `#laws` (zero tolerance for
> racism, slurs, hate speech and Nazi or other extremist ideology and imagery; respect; safe
> content; no spam, raids or scams; Discord's rules; enforcement) and the **constitution**, article
> by article, in `#constitution`. Change the basic law on the **Legislation** page: only you can.
> No bill or court in the game can touch it. The bot publishes the rules; enforcing them is still
> the job of you and your moderators.

### 6 · Try it alone first

A government needs people: a vote needs voters and a case needs two sides. Until your members
arrive you can play every part yourself. Open **Citizenship → Testing alone**.

| # | Do this |
|---|---|
| 1 | Press **Link my Discord account**. Type `/host link` in your server and enter the six-digit code. The bot now knows which member is the host |
| 2 | Press **Add 5 test citizens**. They appear on the register marked `TEST` |
| 3 | On **Government**, appoint test citizens to offices: a few to the legislature, one as a judge |
| 4 | In Discord, type `/host as` and a name, for example `Avery`. Your commands are now Avery's |
| 5 | Try it: `/bill propose`, `/bill openvote`, `/bill vote`. Switch with `/host as Blake` and vote again |
| 6 | `/host stop` makes you yourself again. `/host status` shows who you are acting for |

Only test citizens can be acted for, never a real member, and everything they do is recorded
under their names. What they do is real inside that nation, so for experiments use a **second
nation**: you can keep three.

### 7 · Bring in citizens

- Members type **`/citizen apply`** in Discord.
- You approve them under **Citizenship**, or an office your constitution empowers approves
  them with `/citizen decide`.
- Appoint people to offices under **Government**, or call an election under **Elections**.

### 8 · Optional, when you want them

| Want | Go to |
|---|---|
| Money | **Economy** → establish a currency, then **Treasury** → issue some |
| Courts | **Government** → appoint a judge to a judicial institution |
| A map | **Territories** → create a blank map and start painting |
| Your own roles for offices | **Government** → map an office to a role you already have; the build then leaves that office alone |

## ▍ What your players can do

Everything players do happens in Discord. Type `/` and pick a command.

| Command | What it is for |
|---|---|
| `/nation` | The nation at a glance |
| `/citizen` | Apply for citizenship, see a profile |
| `/office` | Who holds what; appoint, dismiss, resign |
| `/election` | See elections, stand as a candidate, vote in secret |
| `/party` | Found, join or leave a political party |
| `/bill` | Read, propose and vote on bills; assent or veto |
| `/case` | File a case, submit evidence, set hearings, give rulings, appeal |
| `/order` | Official orders of ministries and departments |
| `/military` | Roster, service records, enlist, promote, assign, discharge |
| `/host` | For the host only: link your account, act for test citizens |
| `/rules` | The basic law: the rules of the server |
| `/balance` · `/pay` | Your money; pay another citizen |
| `/treasury` | Public finances; pay from public funds; issue currency |
| `/territory` | Regions, area, population, who governs them |
| `/diplomacy` | Foreign nations, relations, treaties |

**Who may use what is decided by your constitution, not by Discord permissions.** A Chief
Justice can rule on a case because the constitution says so, not because of a role colour.
The bot never moderates your server.

## ▍ Updates

The installed version checks this repository for a newer build and offers to install it.
You can check by hand under **Software Updates**, and turn automatic checks off in
**Settings**. Your nations and settings are kept across updates. The portable version does
not update; download the new file instead.

## ▍ Read this before you rely on it

> [!IMPORTANT]
> **This is a development build that has not been field-tested.** It passes a large automated
> test suite, but the bot has so far only been run against a simulated Discord, and no
> community has played with it yet. Expect rough edges and please report them.

- **The bot is online only while the app is running** on your PC. Close-to-tray keeps it
  running; shutting down the computer takes the government offline. Elections and pay periods
  that fall due while it is off are caught up when you start it again, within limits.
- **The host can do anything.** You can override any rule from the app. Every override is
  written to the audit log, but nothing stops someone who owns the computer from editing the
  database. Pick a host your community trusts.
- **Your data is in one place: your PC.** Use **Settings → Backups**. If the disk dies without
  a backup, the nation is gone.
- **Laws and rulings only do what their attached effects say.** The written text of a law is
  for people; the bot does not interpret it.
- **Activation is not tied to one computer.** Use your code on all of your own machines.

## ▍ When something goes wrong

| Problem | Try |
|---|---|
| "Windows protected your PC" | **More info → Run anyway**. Expected until the installer is signed |
| Code refused | Copy the whole code, including `SVRN1.` and both dots. `SOVEREIGN-DEV` does not work in published builds |
| Bot will not start | The token was copied incompletely or has been reset. Reset it again in the Developer Portal and paste the new one |
| Slash commands do not appear | Make sure the server shows **Authorised** in the app, then wait a minute and restart Discord |
| **Build server** fails | Give the bot's role **Manage Channels** and **Manage Roles** |
| The bot cannot give a role | Move the bot's role above that role in Server Settings → Roles |
| A new member can see everything | They are looking at channels you made yourself. Move those into a SOVEREIGN category and sync permissions |
| An approved citizen still sees only WELCOME | The bot was offline when they were approved. Press **Build server** again; it gives the role to every citizen |
| A player is told no rule allows it | Their office has no power for that action. Amend the constitution, or do it yourself from the app |
| "Updates: check failed" on 0.10 or 0.11.0 | Open **Software Updates**, set **Release channel** to **Development**, then **Check for updates**. Fixed from 0.11.1 |
| Anything else | **System Logs** in the sidebar shows what happened. Tokens are removed from logs, so they are safe to share |

## ▍ Status

| | |
|---|---|
| Current build | [`v0.14.0-dev.1`](https://github.com/chimpzig/SOVEREIGN-releases/releases/tag/v0.14.0-dev.1) |
| Built | Government, constitution, elections, parties, legislation, economy, courts, departments, military, territories, diplomacy |
| Not built | Businesses, loans and trade · coalitions and committees · an always-online hosted edition |
| Not open | Purchasing. Licences will be a one-time US$5 when it opens |

<p align="center">
  <img src="assets/icon.png" alt="" width="56"><br>
  <sub>SOVEREIGN · Government Simulation Engine · Desktop Edition</sub>
</p>
