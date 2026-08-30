**Mailbox** is a desktop mail client for Linux: Mail, Calendar, People, Tasks, Notes,
Journal and Feeds in one application, over open protocols only — IMAP, POP3, SMTP, CalDAV,
CardDAV — with everything stored locally and no service behind it.

The [README](https://github.com/codingncaffeine/Mailbox#readme) carries the full feature
set, the build instructions and the packaging story. Releases ship a self-contained tarball
and a `.deb`, with an AUR `PKGBUILD` in the tree —
[latest release](https://github.com/codingncaffeine/Mailbox/releases/latest).

## Pages

- **[Hardening](Hardening)** — how the application defends itself, layer by layer: the
  sanitizer in front of the rendering engine, the engine's own sandbox, the systemd unit the
  launcher confines everything in, credentials, what leaves the machine, and the supply
  chain. Every claim points at the code at the current release tag, or at a check you can
  run yourself.
