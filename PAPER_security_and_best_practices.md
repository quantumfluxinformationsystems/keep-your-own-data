# Security and Best Practices for People Who Want to Keep Their Own Data

**Author:** Quantum Flux Information Systems LLC (Chase Michael LeBaron, Member-Manager)
**Series:** 2/7. Released on 2026-12-18 at 00:00 UTC.
**Purpose:** to give anyone with a device the practices that keep their data, their ideas and their decisions under their
own control. It comes early in the series because protecting yourself comes first.

Your data is a record of your life: what you think, make, buy, fear and plan. Much of it now sits on machines you do not
own, under terms you never had a fair chance to read. This paper does not ask you to trust anyone, its author included.
Every practice in it can be checked by you, and every one of them works without anyone's permission.

## 1. In the author's own words

Quoted exactly as written.

> "we dont form automated weapons, we dont produce look then kill ai, we dont produce models which never say no or that cant say no. we do not produce technology which seeks to invade the minds of its users or the lives of them via surveillance."  (2026-12-15)

> "what i want to prove for the papers is that these corporations dont need and never needed access to customer data to render services to customrs that are purported now and previously to be the optimally secure."  (2026-12-16)

> "that is how security should be layered, 3 or 9 steps for implied information theoretic structural security."  (2026-12-16)

> "please show me or prove to me when you give me scripts with an actual information shape instead of implying that i should trust you and just run it."  (2026-12-17)

## 2. Principles

1. **Your content stays on your device.** Process it locally first. Send out only what a task needs, and only to places
   you choose.
2. **Nothing leaves silently.** Every outbound connection is visible, named and approved: deny by default, allow by name.
3. **Nothing fails silently.** An error or a warning is a fact to fix, never one to hide. Keep a log you can read.
4. **You decide.** Tools propose; you choose. No tool holds a standing permission to act for you in ways you cannot see.
5. **Verify, don't trust.** Check what you install against its hash, scan it with tools its maker does not control, and
   run it contained first.

## 3. Verify anything you install

- Check every download against its published SHA-256 list (`sha256sum -c SHA256SUMS`). Then compare the hash of that
  list in two independent places: the release page, and an archived copy such as Software Heritage or the Internet
  Archive.
- Scan with independent tools before running anything: look the file's hash up first (rather than uploading the file),
  then run a local antivirus scan, static analysis (for example Semgrep, or Bandit for Python) and a dependency audit.
- Run new software with the network off the first time (`unshare -rn <program>`, `firejail --net=none <program>`, or a
  container started with `--network none`), and confirm that it opens no listening port (`ss -ltnup`, or
  `lsof -iTCP -sTCP:LISTEN`).
- Never pipe a download straight into a shell (`curl ... | sh`).

## 4. Keep it from being swapped or reverted

- Keep an offline copy of each release's hash list, and check your installed files against it on a schedule.
- Never let a tool update itself. Automatic updates give a vendor a standing ability to change your software, including
  the tools that guard you, without your review. Update only when you choose: read what changed, verify the new release
  the same way as the first, and run it contained before you accept it. If you stay on a version you have verified,
  follow its published security advisories and keep it off the network wherever you can.
- Make protected files read-only or immutable (`chattr +i` on Linux), and run a file-integrity monitor.

## 5. Control what leaves your machine

- Use an outbound firewall that asks before a program connects (OpenSnitch on Linux; LuLu or Little Snitch on macOS).
- Run AI tools and agents with the network off by default, and allow a single named host when a task needs one.
- Prefer local models for private work. Never paste keys, passwords or unpublished work into an online service.
- Read your firewall's log every week, and review each online service's data settings (training use and retention).

## 6. Encryption, honestly

| Layer | What it protects | Practice |
|---|---|---|
| Disk | a lost or stolen device | full-disk encryption with a PIN or passphrase at boot (LUKS2 with Argon2id; BitLocker with TPM and PIN) |
| Transport | data in transit | TLS 1.3 with a post-quantum hybrid key exchange where offered; the same for SSH |
| Messages | content, end to end | keys only on the users' own devices; authenticated encryption (XChaCha20-Poly1305 or AES-256-GCM) |
| Signatures | proof of origin | signatures you can verify yourself; for releases, hash-based signatures are the most conservative choice |
| Long-lived secrets | confidentiality over years | split the key (k-of-n secret sharing), so that no single holder or copy can reveal it |
| Absolute secrecy | short messages between two people | a one-time pad (Shannon, 1949): information-theoretically secure key material drawn from a verified entropy source, as long as the message, never reused, and exchanged in person |

Complexity is not security. A layer earns trust only after it has survived measured attack. Combine layers properly, with
independent keys, so that an attacker has to break every one of them.

## 7. Hold less, lose less

- A service cannot hand over, leak or sell what it never held. Keep user content on the user's device, encrypt it there,
  and keep retention short.
- Remove what you do not need: unused accounts, cloud sync you never chose, and data-broker listings (opt out wherever the
  law gives you that right).
- Under US law (FISA Section 702), US service providers can be compelled to help collect the communications of people
  outside the United States, and the other side of those conversations is collected with them. The design that protects
  people best is one that holds nothing readable. *(Public source: ODNI, Section 702 overview.)*

## 8. A checklist to start today

1. Full-disk encryption on every device, with the recovery key kept offline.
2. An outbound firewall that allows by name.
3. A standard (non-administrator) account for daily work.
4. Hardware security keys (FIDO2) for important accounts.
5. Automatic updates off; verification before every install or update, and a contained first run.
6. Local-first tools for private work.
7. Backups that follow 3-2-1 (three copies, on two kinds of media, one off-site), with one copy offline.
8. A yearly review of what you hold, and removal of what you no longer need.

Protecting yourself is not paranoia, and it is not a crime. It is the ordinary care of a free person.

---

*Provided as is, without warranty; use at your own risk; not legal or compliance advice. See DISCLAIMER.md in this
repository for the full terms.*
