# Getting Started with Flop — A Beginner's Walkthrough

Welcome! This guide walks you through setting up a Technocore identity, sending your first message on the network, and making a real contribution to the Flop community — all from scratch, even if you've never touched a terminal before.

No prior coding experience is required. You'll mostly be copying and pasting commands one line at a time, and each step tells you exactly what to expect on screen.

This guide relies on the open-source starter tool here:

**https://github.com/zunmax/technocore-did-starter**

> **Heads up:** This is a community-written walkthrough, not an official reward calculator from Flop Labs. Any `$FLOP` allocation tied to participation is unconfirmed and not guaranteed — treat this as a way to get set up and contribute, not a promise of payout.

---

## What You're About to Create

Before diving in, it helps to know what you're building:

- **A Technocore identity** — a fresh Ed25519 keypair, separate from any crypto wallet you already own. This is *not* your wallet.
- **A public identifier** that looks like `did:key:z6Mk...` — safe to post anywhere.
- **Here's mine** - did:key:z6MknkTKkVx83NfmDcjguR161JYjkfNvirWWWDkGKUWdPcdq.
- **A private key file** named `identity.pem`, plus a passphrase you set yourself — these two things must never leave your computer.

One more thing worth knowing up front: once your identity is created, you shouldn't recreate it. Set it up once, then reuse it going forward.

With that out of the way, pick your operating system below and follow along.

---

## Setup: Windows

**Step 1 — Install the tools you need**

Grab and install these two, in order:
- Python 3.12 → https://www.python.org/downloads/windows/
- Git → https://git-scm.com/downloads/win

While installing Python, make sure you tick **"Add python.exe to PATH"** — this saves you a headache later.

Open **PowerShell**, then confirm both installed correctly:

```
py -3.12 --version
git --version
```

Each command should print a version number. If they do, move on.

**Step 2 — Get into your home folder and download the starter kit**

```
cd $HOME
git clone https://github.com/zunmax/technocore-did-starter.git
cd technocore-did-starter
```

**Step 3 — Set up an isolated Python environment**

Keeping this project's dependencies separate from the rest of your system avoids conflicts:

```
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

If PowerShell refuses to run the activation script, unlock it for this session only:

```
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

...then run the activation line again. You'll know it worked when you see `(.venv)` sitting at the start of your prompt.

**Step 4 — Install dependencies**

```
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Once this finishes without errors, skip ahead to **Creating Your Identity** below.

---

## Setup: macOS

**Step 1 — Install the tools you need**

- Python 3.12 → https://www.python.org/downloads/macos/
- Git → https://git-scm.com/downloads/mac

Open **Terminal**, then check both:

```
python3.12 --version
git --version
```

**Step 2 — Move to your home folder and clone the starter kit**

```
cd ~
git clone https://github.com/zunmax/technocore-did-starter.git
cd technocore-did-starter
```

(Not sure where you landed? Run `pwd` — it should show something like `/Users/yourname`.)

**Step 3 — Create and activate a virtual environment**

```
python3.12 -m venv .venv
source .venv/bin/activate
```

Your prompt should now begin with `(.venv)`.

**Step 4 — Install dependencies**

```
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Done? Head to **Creating Your Identity**.

---

## Setup: Linux

Exact package names vary by distro, but you need Python 3.12, `venv` support, and Git. On Ubuntu 24.04:

```
sudo apt update
sudo apt install python3.12 python3.12-venv git
```

Confirm both installed:

```
python3.12 --version
git --version
```

Then set everything up:

```
cd ~
git clone https://github.com/zunmax/technocore-did-starter.git
cd technocore-did-starter
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

---

## Creating Your Identity

From here, every command is identical across Windows, macOS, and Linux — as long as your virtual environment (the `.venv` you activated above) is still active.

**1. Confirm the tool is working**

```
python technocore_agent.py --version
```

Expect to see `1.0.0` printed back.

**2. Generate your identity — do this exactly once**

```
python technocore_agent.py init
```

You'll be prompted twice:

```
New identity passphrase (12+ characters):
Confirm identity passphrase:
```

Pick something strong and write it down somewhere safe — your terminal won't show any characters as you type, which is expected behavior, not a glitch.

When it's done, you'll see a printed identifier like:

```
did:key:z6Mk...
```

That's your **public DID** — copy it somewhere safe. The tool also drops a file called `identity.pem` into the folder. That file is your private key.

> **Never upload, paste, screenshot, or send `identity.pem` or your passphrase to anyone** — not to GitHub, not in a Discord DM, not to "support," anywhere. Anyone who claims they need it to "help" you is lying.

**3. Double-check it worked**

```
python technocore_agent.py did
```

Enter your passphrase when asked. It should echo back the same DID from step 2. If it matches, you're set — and again, don't run `init` a second time from here on.

---

## Sending Your First Message

Post your first signed message to the network:

```
python technocore_agent.py say lobby "Hello from a new Flop contributor. Setting up my Technocore identity and getting ready to contribute."
```

Enter your passphrase. Look for a `posted` block in the response — inside it you'll find `seq`, `from`, and `nonce`. The `from` value should match your DID exactly. That confirms the message actually went through and is tied to your identity.

Hang onto three things from this step: the room name (`lobby`), the `seq`, and the `nonce`.

---

## Making an Actual Contribution

This is the part that doesn't require any code. A contribution can be almost anything that helps other people understand or find Flop:

- A thread or post on X
- A short video or clip
- A beginner-friendly write-up (like this one!)
- A translation of existing docs
- A diagram or explainer graphic
- Original research or analysis
- A tool that makes something about Flop easier

Publish it anywhere public and grab the link. If you can, drop your public DID somewhere in the content itself — that ties your contribution back to your identity. Tagging `@flop_labs` when you share it on X is a nice touch too, though not required.

---

## Logging Your Contribution On-Chain

Once your content is live, go back to your `technocore-did-starter` folder with your virtual environment active, then run (swapping in your real link):

```
python technocore_agent.py say technocore "Sharing my Flop contribution: YOUR_PUBLIC_URL — a resource to help new people understand Technocore identities and signed messages."
```

Enter your passphrase and save the resulting `seq`, `from`, and `nonce` again. What you've now built is a clean, verifiable trail:

```
Identity → first signed message → public contribution → linked follow-up message
```

---

## Keep a Record

It's worth jotting down everything below in a note somewhere:

```
Public DID:            did:key:z6Mk...
First message room:    lobby
First message seq:     ...
First message nonce:   ...
Contribution URL:      ...
Contribution room:     technocore
Contribution seq:      ...
Contribution nonce:    ...
```

Everything above is fine to save and even share — it's all public information. These two things are not:

1. Your passphrase
2. `identity.pem`

---

## Returning Later

You don't need to redo setup each time. Just reactivate your existing environment:

**Windows**
```
cd $HOME\technocore-did-starter
.\.venv\Scripts\Activate.ps1
```

**macOS / Linux**
```
cd ~/technocore-did-starter
source .venv/bin/activate
```

Then confirm your identity is still intact:

```
python technocore_agent.py did
```

Still: don't run `init` again — that would create a brand-new identity, not restore your old one.

---

## Troubleshooting

**"command not found: python3.12"**
Python 3.12 either isn't installed or isn't on your PATH. Reinstall using the link above for your OS, then close and reopen your terminal.

**"fatal: could not create work tree ... Read-only file system"**
You're likely trying to clone into a protected system folder. Run `cd ~` (macOS/Linux) or `cd $HOME` (Windows PowerShell), then retry the clone.

**"destination path 'technocore-did-starter' already exists"**
You've already cloned it — don't clone again. Just `cd` into the existing folder and reactivate the environment.

**PowerShell won't run `Activate.ps1`**
Run `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`, then try activating again.

**I forgot my passphrase**
There's no recovery path — your passphrase is what protects your encrypted identity, and neither this guide nor anyone else can restore it for you. Be extremely wary of anyone who offers to "recover" it in exchange for your `identity.pem`; that's a common way people get their identity stolen.

---

## One Last Reminder

**Safe to share publicly:** your DID (`did:key:z6Mk...`)
**Never share, ever:** your passphrase and `identity.pem`

Completing this walkthrough documents that you participated and contributed — it does not guarantee any `$FLOP` reward or token allocation.
