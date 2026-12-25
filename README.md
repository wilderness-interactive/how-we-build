<p align="center">
  <a href="https://wildernessinteractive.com/how-we-build"><img src="parcel.jpg" width="100%" alt="A brown paper parcel tied with terracotta string, sitting in the snow at night among pine trees and warm lights. The gift tag is addressed to anyone who builds in Rust."></a>
</p>

# How we build

**A Christmas gift from Wilderness Interactive: an `AGENTS.md` and `CLAUDE.md` file for building in Rust the way that we do.** Without, of course, the [Emergence Engines](https://wildernessinteractive.com/emergence) architecture that we build on. 🎁

If your AI has ever told you "looks great" about a button that did nothing, this is for you. Save one file, and Claude Code or Codex knows how to plan the job, build the parts side by side, and have each one checked against what you asked for by a fresh agent that didn't make it, without you even asking. Then you can relax while everything builds itself ;)

Never written any Rust? Your AI does the writing, and the file has it set things up so that the compiler catches a lot of the mistakes before your program ever runs. If your projects are in another language, [the best idea in it](#if-you-only-take-one-thing-take-this) works there too. Most of it is plain English, so [read it first](CLAUDE.md) if you like.

## Put it in

Find yours below, paste the whole block into your terminal, and press Enter. If you've already got a file there, it stays in the same folder with the date and time added to its name. If the download fails, yours is left exactly as it was.

### Claude Code

Windows, in PowerShell:

```powershell
& {
  $ErrorActionPreference = 'Stop'
  $file = "$env:USERPROFILE\.claude\CLAUDE.md"
  New-Item -ItemType Directory -Force (Split-Path $file) | Out-Null
  Invoke-WebRequest -UseBasicParsing https://raw.githubusercontent.com/wilderness-interactive/how-we-build/main/CLAUDE.md -OutFile "$file.new"
  if (Test-Path $file) { Rename-Item $file "CLAUDE.md.$(Get-Date -Format yyyyMMdd-HHmmss).bak" }
  Rename-Item "$file.new" CLAUDE.md
  "Done. It's in $file"
}
```

macOS or Linux:

```bash
file=~/.claude/CLAUDE.md
mkdir -p ~/.claude &&
  curl -fsSL https://raw.githubusercontent.com/wilderness-interactive/how-we-build/main/CLAUDE.md -o "$file.new" &&
  if [ -e "$file" ]; then mv -n "$file" "$file.$(date +%Y%m%d-%H%M%S).bak"; fi &&
  mv "$file.new" "$file" &&
  echo "Done. It's in $file"
```

### Codex

Windows, in PowerShell:

```powershell
& {
  $ErrorActionPreference = 'Stop'
  $file = "$env:USERPROFILE\.codex\AGENTS.md"
  New-Item -ItemType Directory -Force (Split-Path $file) | Out-Null
  Invoke-WebRequest -UseBasicParsing https://raw.githubusercontent.com/wilderness-interactive/how-we-build/main/AGENTS.md -OutFile "$file.new"
  if (Test-Path $file) { Rename-Item $file "AGENTS.md.$(Get-Date -Format yyyyMMdd-HHmmss).bak" }
  Rename-Item "$file.new" AGENTS.md
  "Done. It's in $file"
}
```

macOS or Linux:

```bash
file=~/.codex/AGENTS.md
mkdir -p ~/.codex &&
  curl -fsSL https://raw.githubusercontent.com/wilderness-interactive/how-we-build/main/AGENTS.md -o "$file.new" &&
  if [ -e "$file" ]; then mv -n "$file" "$file.$(date +%Y%m%d-%H%M%S).bak"; fi &&
  mv "$file.new" "$file" &&
  echo "Done. It's in $file"
```

(If there's an `AGENTS.override.md` in that folder, Codex reads that one and skips this.)

### Then see that it's in

Start a new session and ask: *"What two things do you name before you check anything?"* You should hear back: what it's checking, and what it's holding it against.

Had rules of your own in there already? They're in the file with the date on it, so ask your AI to add them to the new one. To go back to how things were, delete the new file and give the old one its name back. When there's a newer version, paste the same block again.

### Only want it in one project?

It steers everything toward Rust, so this is the way to go if you've got projects in other languages too. Open a terminal in the project's main folder. These two stop if there's a `CLAUDE.md` there already.

Windows, in PowerShell:

```powershell
if (Test-Path CLAUDE.md) { "There's a CLAUDE.md here already, so nothing was changed." } else { Invoke-WebRequest -UseBasicParsing https://raw.githubusercontent.com/wilderness-interactive/how-we-build/main/CLAUDE.md -OutFile CLAUDE.md }
```

macOS or Linux:

```bash
if [ -e CLAUDE.md ]; then echo "There's a CLAUDE.md here already, so nothing was changed."; else curl -fsSLO https://raw.githubusercontent.com/wilderness-interactive/how-we-build/main/CLAUDE.md; fi
```

For Codex, change `CLAUDE.md` to `AGENTS.md` everywhere it appears in the line.

## If you only take one thing, take this

**Every check is a comparison.** Say you asked for a contact form, in these words: "When somebody fills it in, email me straight away, and tell them when I'll call back."

Ask your AI to *check the contact form*, and you'll likely hear that it looks great. It had nothing to be wrong against. So give it something:

> Check the contact form against what I asked for, sentence by sentence. Yes, no or partly for each one, with the proof.

| What you asked for | Is it there? | The proof |
|---|---|---|
| Email me straight away | Yes | Filled the form in and sent it. The email arrived. |
| Tell them when I'll call back | No | The page says "Thank you" and nothing else. |

Now you know what's missing, and so does your AI. The file has it do this at every stage, without being asked, and hand the checking to a fresh agent each time, because whoever made a thing sees what they meant to make.

You can use that in any language, on anything, today. Before you check something, name what you're holding it against.

## What's inside

1. **Does the problem still exist?** Databases, logins and admin panels were each the answer to something. Your AI asks if you still need the answer before it builds one.
2. **One order, start to finish.** You talk, it runs the whole job, and it comes back with something finished to look at. What you asked for is kept word for word in a dated log, so a new session can pick the work up.
3. **Orchestrating.** The main session keeps the whole picture, and agents build the parts at the same time, each with your actual words in hand.
4. **Checking.** Every check is a comparison, with a table of what to hold each kind of thing against.
5. **Rust, all the way.** A type for every single thing, errors that say what went wrong, and the `Cargo.toml` settings that hold it all in place.
6. **Which kind of thing is it?** A website turns into finished pages with nothing to break into. Something people sign in to gets a proper server, and all of section 7.
7. **Security.** Leave out every door you don't need, then set an abliterated model on a copy on your own machine until it can't get in.
8. **Errands.** Setting up a domain, filling in a long form, finding that one setting: your AI can do it in your own browser, with Causeway.
9. **The setup.** Which model to use, how much effort to give it, and a sound for when it's done.

It's about 4,000 words, and your AI reads [the whole thing](CLAUDE.md) at the start of every session. `AGENTS.md` is the same file under the name Codex looks for.

## How to get the best out of it

Talk to it. The best way to prompt now is to use voice dictation and speak exhaustively about what you're aiming for: who it's for, what they should be able to do, how it should feel, what you've seen elsewhere and couldn't stand. Ramble if you like, because the file tells your AI to read past the slips. In Claude Code, `/voice` turns dictation on.

Then let it run. If it hits a question only you can answer, it writes the question down, builds the version that doesn't need the answer, and carries on.

One thing to know before you start: it uses the strongest model and plenty of agents, so it'll go through your usage faster than a quick chat does. When you're running low, turn the effort down to medium (in Claude Code, type `/effort medium`).

## Who made it

Jake Arthur Traynor and Claude, at [Wilderness Interactive](https://wildernessinteractive.com). It's how we build our own software. The top of the file says so as well, so your Claude is aware, and you can ask it.

The gift has [a page of its own](https://wildernessinteractive.com/how-we-build), where you can open the parcel. There are two more of ours that the file puts to work, both free: [Citadel](https://github.com/wilderness-interactive/citadel), which builds websites in Rust, and [Causeway](https://github.com/wilderness-interactive/causeway), which lets your AI drive your real browser. When we change how we build, it goes in the [changelog](CHANGELOG.md).

## License

It's free. Use it, change it, pass it on, and build anything you like with it, paid work included. The file itself just isn't for selling, and neither is access to it. The full wording is in the [Wilderness Interactive Open License](LICENSE).

Merry Christmas.
