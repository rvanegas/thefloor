# The Floor

**Group voice on your own time**
TypeScript · Expo / React Native (iOS, web) · Fastify · SQLite · LiveKit · AssemblyAI · Anthropic API

[thefloor.twohands.co](https://thefloor.twohands.co) · [App Store](https://apps.apple.com/app/id6799628190) (listed as *The Floor Uninterrupted*)

---

## What it is

The Floor is voice chat for people who already know each other, built around
places instead of calls. A channel is a room you drop into when it suits you,
and whoever is there is there. Nothing rings. When somebody wants you, a
*ping* waits with your other notifications, and the answer keeps until you
have a moment for it.

A channel can keep what is said in it, as audio, as a live transcript, or
both. What it keeps is filed in the channel's own library in
[noesis](https://github.com/rvanegas/noesis), and anyone in the channel can
*Ask Claude* about the conversation and that library. Claude's reply is read
aloud into the room. The talk a group has had becomes something it can think
with.

---

## Why it exists

Telephony took a summons meant for emergencies and made it the default for
every call. The ring demands attention within seconds whatever the call is
about, and a century of busy signals, silent switches and Do Not Disturb modes
are patches on that one mistake. Texting won largely because it doesn't seize
the person on the other end. The Floor's premise (`planning/PROPOSITION.md`)
is that starting a voice conversation should be like walking into a room and
speaking to whoever is there, not like setting off an alarm.

On the [Two Hands Project](https://twohands.co), The Floor is public
conversation: where reasoning starts, and where most of it stays.

---

## Architecture

Three packages, and the split carries weight:

- **`core/`** holds the rules: pure functions over a `ChannelState`, with no
  I/O, no clock and no imports from outside itself. A test enforces that
  purity. The server and the app both import it, so the two ends cannot
  disagree about what a claim, a recording or a guest means.
- **`server/`** is Fastify on Node 22, with the built-in `node:sqlite`. It
  owns *when* the reducer runs and *who* may act, never what the rules are.
  A channel's live state lives in memory and is written to SQLite as it
  changes.
- **`app/`** is Expo (SDK 55) React Native, for iPhone, iPad and the web. It
  renders server snapshots and computes no channel state of its own. The
  guards in `core/` decide which controls are enabled, so a greyed-out button
  and a refused action cannot disagree.

**Media**: LiveKit runs on the same box as the server, with no media vendor in
between. LiveKit Egress records each participant as a separate stem in S3, so
a transcript knows who said what without guessing from a mix. Published
recordings are re-encoded as M4A for podcast clients.

**The floor itself**: claiming the floor silences every other microphone for
up to a minute so one person can speak uninterrupted. The server enforces this
on the media plane, not in the interface, so a silenced person's audio reaches
nobody whatever their app is doing.

**Speech and Claude**: AssemblyAI provides live streaming transcription and
batch transcripts of recordings, and can tell several voices on one microphone
apart. *Ask Claude* reads the last two hours of the channel's record, consults
its noesis library through noesis's MCP connector, and its reply is read
aloud. A *Standard* reply is read by each iPhone's own voice. A *Pro* reply is
read by an AssemblyAI voice, published into the room as a participant of its
own, so everyone hears it once and the people-counting code never sees it.

**iOS integration**: CallKit, so a channel coexists with phone calls ("On
another call"); a Live Activity on the lock screen while you are in a channel;
APNs pushes. Native modules in `app/modules/` handle audio routing, the call
service and reading aloud. The iOS audio session is the most delicate part of
the app (`planning/POSTMORTEM-echo.md`).

**Guests and the web**: a guest link opens a channel in any browser, with or
without an account, through a page the server builds separately from the app
(`server/web/`). Public channels are podcasts: a public page, a directory, and
an RSS feed. A recording is published only when everyone whose voice is in it
has agreed, and any one of them can withdraw at any time.

**Watch party**: shared film playback in a channel. The server holds the
timing authority, and each screen follows it on a shared clock
(`planning/WATCH-SYNC.md`).

**Identity and the projects around it**: sign-in, accounts and display names
are [dianoia-auth](https://github.com/rvanegas/dianoia-auth)'s, shared with
noesis and Roxana. The Floor holds its own client there, files each channel's
transcripts in that channel's library at noesis, and answers noesis when it
asks who belongs to a channel.

**Hosting**: one Lightsail box ($12 a month) runs Caddy, the Node server,
LiveKit, Egress and Redis. Only LiveKit's media ports are exposed besides
Caddy. `ts deploy` runs the suite, syncs the tree, restarts and checks the
commit answering at `/healthz` (`planning/INFRASTRUCTURE.md`).

**Installed clients**: a build that is out in people's hands cannot be
recalled, so every wire change ships in two steps. The server keeps a shim for
older builds (`planning/SHIMS.md`) until `MIN_SUPPORTED_BUILD`, the
compatibility floor the client enforces, moves past them.

---

## What it demonstrates

- A product thesis carried down into the protocol: presence instead of ringing,
  with the interruption rules enforced by the server and not left to etiquette
- One pure rules package shared by server and client, so the UI and the
  server's authority cannot drift apart
- Self-hosted real-time media, with per-speaker recording stems, on a single
  inexpensive box
- Voice, transcription and a model working together: Claude reads what a
  group said and answers into the room
- Consent built into the data model: publishing needs every speaker's
  agreement and stops when any one withdraws
- Shipping native clients responsibly: two-step wire changes, a compatibility
  floor, and shims tracked until they retire
- A vocabulary kept as a source of truth (`planning/GLOSSARY.md`), with the
  states and the layers that name them reconciled in `planning/STATES.md`

---

## Related projects

- [noesis](https://github.com/rvanegas/noesis): the libraries a channel keeps and Claude consults
- [dianoia-auth](https://github.com/rvanegas/dianoia-auth): the one sign-in
- [Roxana](https://github.com/rvanegas/roxana): public dialectic, where an argument from a conversation can go next
- [Dianoia](https://github.com/rvanegas/dianoia): argument formalization and validation
