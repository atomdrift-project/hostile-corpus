# Protopterus RAT (2024 and 2026 builds)

| File | SHA-256 | MalwareBazaar name |
|---|---|---|
| `protopterus_2024.exe` | `863281e75bea6b4651193a796f49d959cea1ab3ac9fe9316afc2045aa74572a6` | `defragmentation.exe` |
| `protopterus_2026.exe` | `3e99878c5b0db1c031a5bafe97986c274e34f207701da934d1a6889d6de6c3ca` | `need.exe` |

Origin: MalwareBazaar tag `Protopterus`, fetched 2026-12-02; described by
Citizen Lab, "Surfacing malware targeting Azerbaijani civil society"
(December 2026). x86-64 MinGW C++ Windows RAT: keylogging, clipboard, screen
and (2026) audio capture, WinHTTP C2 behind Cloudflare.

Every API name, DLL name and C2 string is built on the stack and decoded by
one routine, `buf[i] ^= key[i % strlen(key)]`, with a different short ASCII
key (in `.rdata`) at each of about a hundred call sites:
`lea r8,[rip+key]; mov edx,len; lea rcx,[rsp+d]; call decode`.

The 2026 build is optimized; the 2024 build is the same scheme compiled at
`-O0` (length spilled to the stack and reloaded, buffer passed through RAX,
decoder XORs in 32-bit registers after `movzx`). Many keys are shared
between the builds (`GetAsyncKeyState` uses `1123` in both).

stng's `xor::stack_key` tests assert that the 2026 build yields
`GetAsyncKeyState`, `m.needtowatchthelist.com`, `/abouttaskcurrent`,
`WinHttpOpenRequest`, `OpenClipboard`, `waveInAddBuffer`, `edge_diagnostics`
and `RegSetValueExW`, and that the 2024 build yields `GetClipboardData`,
`pcalua.exe -a`, its `cmd.exe /c ping ... & rmdir` self-delete and its
multipart upload header.
