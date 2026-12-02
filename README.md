<p align="center">
  <img src="assets/banner.svg" alt="SOVEREIGN — Milsim Unit Console, Desktop Edition" width="100%">
</p>

<p align="center">
  <a href="https://github.com/chimpzig/SOVEREIGN-releases/releases"><img alt="Latest build" src="https://img.shields.io/github/v/release/chimpzig/SOVEREIGN-releases?include_prereleases&label=latest%20build&style=flat-square&color=7C96B5&labelColor=15171A"></a>
  <a href="https://github.com/chimpzig/SOVEREIGN-releases/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/chimpzig/SOVEREIGN-releases/total?label=downloads&style=flat-square&color=7C96B5&labelColor=15171A"></a>
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2010%20%2F%2011-7C96B5?style=flat-square&labelColor=15171A">
  <img alt="Stage" src="https://img.shields.io/badge/stage-development%20build-C9A227?style=flat-square&labelColor=15171A">
</p>

<p align="center">
  <b>Run your VRChat milsim unit's Discord from your own PC.</b><br>
  Verify recruits, keep ranks and nicknames straight, build the server.
</p>

<p align="center">
  <a href="#-download"><b>Download</b></a> ·
  <a href="#-set-it-up-in-ten-minutes"><b>Setup</b></a> ·
  <a href="#-how-verification-works"><b>Verification</b></a> ·
  <a href="#-commands"><b>Commands</b></a> ·
  <a href="#-read-this-before-you-rely-on-it"><b>Good to know</b></a> ·
  <a href="#-when-something-goes-wrong"><b>Help</b></a>
</p>

---

> [!IMPORTANT]
> **SOVEREIGN changed in 1.0.0.** Through 0.14.0 it was a government simulator. It is now a
> console for VRChat milsim units, and the simulator is gone. Updating from an older build starts
> you clean: your old nation is left on disk but no longer used.

## ▍ What this is

A desktop app that runs a Discord bot for one milsim unit. The bot and its database live on
**your** computer. Members never install anything; they use buttons and commands in Discord.
SOVEREIGN never logs in to VRChat.

All four stages of the rebuild are in. What it does:

| | | |
|---|---|---|
| 🪪 | **Verification** | A Verify button, a form, and a recruiter who approves it |
| 🎖️ | **Ranks** | Your own ladder, in groups (Enlisted, Officer, or whatever you call them) |
| 🏷️ | **Nicknames** | Set automatically: `VRChat name | E-1`, in a format you choose |
| 🛡️ | **Powers** | You decide which roles may approve recruits |
| 📡 | **Instances** | `/open rosebay` posts “Rosebay is up! Come join”, with your motto, ping and a Join button |
| 🗓️ | **Operations** | Announce an event with a time and Sign up / Withdraw buttons |
| ⬆️ | **Promotion** | `/promote` and `/demote`: roles, nickname and an announcement in one action |
| 🧬 | **Sub-units and trainings** | Optional roles for squads and qualifications |
| ⚖️ | **Strikes** | Permanent or temporary, each with a reason |
| 📋 | **Promotion board** | `/recommend` a member; whoever can promote them approves with a button |
| 🏅 | **Awards** | Your own medals, as roles, announced with a citation |
| 🛫 | **Leave** | `/loa 2w` marks someone away; it ends on its own |
| ⏰ | **Reminders** | Everyone signed up is pinged 15 minutes before an operation |
| 🧩 | **Modules** | Switch off any part you do not use |
| 🏗️ | **Server builder** | Makes the roles and channels, and posts your rules |
| 🧾 | **Audit log** | Every action, and who took it |

<p align="center">
  <img src="assets/console.png" alt="The SOVEREIGN command console: a rotating wireframe of the unit, its structure as a network, the bot's status and the activity stream, in black and white" width="100%">
</p>

The interface is a strictly black-and-white command console. Nothing on it is decoration posing
as data: every number, point and line is read live from your unit.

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


### 4 · Set up your unit

Type the unit's name, an optional motto, pick the colour of its Discord notices, and choose a
**rank ladder template**: Standard, US Army, US Marine Corps, British Army, Fleet or Small unit.
You also start with a **Recruiter** role that approves recruits, and a set of
default server rules. Change any of it later under **Ranks**, **Powers** and **Unit Settings**.

### 5 · Connect Discord

| Step | Do this |
|---|---|
| 1 | Open the **Discord Bot** page. Follow the link to the Discord Developer Portal and create a **New Application** |
| 2 | On the application's **Bot** page press **Reset Token** and copy it |
| 3 | Paste the token into SOVEREIGN and press **Save token** |
| 4 | Press **Start**, then **Invite to server** and add the bot to your server |
| 5 | Press **Refresh**, then **Authorise** next to your server |
| 6 | Press **Build server** |

> [!NOTE]
> The bot needs **Manage Roles**, **Manage Channels** and **Manage Nicknames**; the invite link
> asks for them. **If you invited the bot with an older build, invite it again** so it gets
> Manage Nicknames. Drag the bot's own role **above every rank role** in Server Settings → Roles,
> or it cannot hand them out. Discord never lets a bot rename the **server owner**: set your own
> nickname by hand.

**Build server never changes or deletes anything that already exists.** It creates:

| Category | Channels | Who sees it |
|---|---|---|
| **WELCOME** | `#welcome` `#rules` `#verify` | Everyone |
| **UNIT** | `#announcements` `#general` `#media` `#off-topic` | Members |
| **STAFF** | `#recruiters` `#staff` | Whoever may approve recruits, and command |
| **COMMAND** | `#command` | Your top rank group |
| **VOICE** | Briefing Room, Squad 1, Squad 2 | Members |

and a role for every rank, plus **Member** and **Recruiter**. Give the Recruiter role to the
people who should approve recruits.

### 6 · Try it alone first

On the **Applications** page press **File a test form**. Enter a Discord user ID (yours or a
friend's) and a VRChat name, then approve it. If the bot is online in a built server, that account
gets its roles and nickname. If something could not be done, the app says exactly what.

## ▍ How verification works

1. A new arrival sees only **WELCOME**. In `#verify` they press **Verify**.
2. They pick the rank they were given in VRChat and type their VRChat name.
3. The form appears in `#recruiters` with **Approve** and **Deny**, and on the Applications page.
   The approver can correct the rank first. Denying needs a reason.
4. On approval they get the **Member** role, their **rank role**, and their nickname.

> [!IMPORTANT]
> **Nothing is ever given back automatically.** Someone who was discharged, or who left the
> server and came back, verifies again like anyone else. The approver is shown their earlier
> record (old rank, why they were discharged) and decides.

## ▍ Commands

Each command needs the matching **power**, which you grant on the Powers page. As owner of the
server you always hold all of them.

| Command | What it does | Default holders |
|---|---|---|
| `/open name link? ping?` | Announces that an instance is up. `name` is a saved location or anything else | Top rank group |
| `/close name` | Edits that announcement to closed | Top rank group |
| `/op title when description? ping?` | Announces an event. `when` reads `in 2h`, `20:30` or `2026-12-24 20:30` | Top rank group |
| `/opcancel number` | Cancels it | Top rank group |
| `/promote member rank?` · `/demote` | One step, or to a named rank. Once per member per day by default | Top group, over the groups below it |
| `/recommend member reason rank?` | Files a promotion request to `#promotion-board` | Anyone with a rank |
| `/award member award citation?` | Gives an award, as a role | Top rank group |
| `/loa length reason?` · `/loaend` | Go on leave (at most 26 weeks); return early | Any member, for themselves |
| `/train member training` | Records a pass | Instructor role, top group |
| `/strike member reason length?` | `length` such as `7d`; leave out for permanent | Disciplinary Officer role, top group |
| `/pardon strike reason` | Removes a strike | Disciplinary Officer role, top group |
| `/discharge member reason` | Removes a member from the unit | Nobody but you, until you grant it |
| `/record member?` | Your own record; staff may read anyone's | Everyone |

Only **vrchat.com** and **vrch.at** links are accepted for the Join button. Only you can promote
your top rank group unless you grant that power to a role (a President, a Marshal).

## ▍ Updates

The installed version checks this repository for a newer build and offers to install it.
You can check by hand under **Software Updates**, and turn automatic checks off in
**Settings**. Your unit and settings are kept across updates. The portable version does
not update; download the new file instead.

## ▍ Read this before you rely on it

- **Development build.** It passes its automated tests, but the buttons, forms, announcements
  and nickname changes have **not yet been run in a real Discord server**. Expect rough edges and
  tell the developer what breaks.
- **The bot is online only while the app is running** on your computer. Operation reminders
  and the end of a leave also happen only while it runs.
- **Leaving is not noticed.** If a member leaves the server they stay on the roster until you
  discharge them. If they return, they must verify again.
- **Not code-signed.** Windows warns on install.
- **Back up.** Settings → Backups. Backups are taken automatically before updates.

## ▍ When something goes wrong

| Problem | Fix |
|---|---|
| **Build server** fails | Give the bot's role **Manage Channels** and **Manage Roles** |
| A recruit was approved but got no rank role | Drag the bot's role above the rank roles, then press **Sync** on the Roster |
| The nickname was not set | Give the bot **Manage Nicknames** (invite it again). The server owner can never be renamed by a bot |
| Buttons say "This server is not authorised" | On the Discord Bot page, press **Authorise** next to your server |
| No Verify button in `#verify` | Discord Bot page → **Post rules and Verify button** |
| `/open` says you lack the authority | Powers page → **Announce and ping** → grant it to that person's rank group or role |
| A new rank, sub-unit or training has no role | Press **Verify and complete server** again; it adds what is missing |
| The update does not arrive | Software Updates → Release channel → **Development**, then **Check for updates** |
| Old channels from the government simulator remain | They are yours to delete; SOVEREIGN never deletes channels |

## ▍ Status

| | |
|---|---|
| Current build | [`v1.3.0-dev.1`](https://github.com/chimpzig/SOVEREIGN-releases/releases/tag/v1.3.0-dev.1) |
| Built | Verification, ranks, powers, modules, server build · instances, operations · promotion, sub-units, trainings, strikes · the console interface · templates, promotion board, leave, awards, reminders |
| Not built | A rank that requires trainings · editing the words shown to members · noticing when someone leaves |
| Not open | Purchasing. Licences will be a one-time US$5 when it opens |

<p align="center">
  <img src="assets/icon.png" alt="" width="56"><br>
  <sub>SOVEREIGN · Milsim Unit Console · Desktop Edition</sub>
</p>
