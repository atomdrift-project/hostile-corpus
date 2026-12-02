# swift_keystream_hijacker_universal

**Source**: macOS Swift Chrome homepage/search hijacker ("bassistant"), 2026
**SHA-256**: `34ffc008c48aefd1180a04b54596998a846edb9263965b4d95fb60bcf63948e2`
**Size**: 675,736 bytes (universal x86_64 + arm64, ad-hoc signed), stored gzip-compressed

## What is this?

A live, unmodified Mach-O. Never execute it. It force-quits Chrome, inserts a
search engine into the profile's `Web Data` keywords table, rewrites
`Secure Preferences` / `Preferences` (homepage, default search provider) and
recomputes their MACs with Chromium's preference-MAC seed, checks for
VMware/Parallels/VirtualBox, beacons `https://cf.mactrk.com/qptrk`, and
deletes itself through a generated `delself.sh`.

## Why it is here

About 260 strings are stored as `base64(p[i] ^ (KEY[i % 162] >> 4))`, where
`KEY` is a plaintext 162-character alphanumeric literal in `__cstring` and the
keystream restarts for every string (`Decryptor.decrypt` in the binary). The
high-nibble keystream (3..7) leaves the ciphertext printable, so the ordinary
base64 decoder emitted garbled text such as `Cgpdfbuf%eoob$jhp%ehpjb#gp$wbqo=#`
(`Database file not found at path: `), and stng recovered none of the strings.

`decoders::keystream` solves the shared keystream from the table itself and
then finds `KEY` by its high nibbles, so every entry decodes in full: the
tracker URL, the Chrome profile paths, the VM checks, the `keywords` INSERT
statement and the 128-hex-digit preference-MAC seed.
