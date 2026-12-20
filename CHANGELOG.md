# CHANGELOG

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · Semantic Versioning.


## [3.5.12] — 2026-12-19

### Changed
- Extractor status follows the interface language (18 messages moved to the
  translation layer, English source, pt-BR translation).

### Fixed
- A server query that does not complete is reported as a failed query instead
  of being counted as an empty history, in Watch, Extractor, Crack and Puzzle.
  When every query fails the status says the result does not mean empty.

## [3.5.11] — 2026-12-19

### Fixed
- Key import de-duplicates by private key, not by WIF: the same key in
  compressed and uncompressed form no longer counts twice.
- A key without proven history is rejected by the admission filter instead of
  being kept silently.
- Monitored-keys file is written without repetition inside the batch.
- Monitored-keys card updates on hot load (the counter was left at the old
  value when the engine reloaded the file).

## [3.5.10] — 2026-12-18

### Changed
- Update window: compact DOWNLOAD button with a progress bar in the theme
  colour.

### Fixed
- Download restarts a partial file that is larger than expected and only
  appends on HTTP 206.

## [3.5.1] — 2026-12-13

### Fixed
- **"Download now" opened the release page instead of downloading.** The update notice
  was built from a two-field summary (version + page URL) and lost the manifest fields,
  so the in-app downloader had nothing to stream and fell back to the browser. The notice
  now carries the whole manifest: asset URL, size and SHA-256.

## [3.5.0] — 2026-12-13

### Added — in-app update
- **The update notice downloads the new version itself.** `Download now` streams the
  release asset with a progress bar; when it finishes the button becomes
  `Restart and update`, which swaps the executable in place and relaunches it.
- **Mandatory updates**: a version below the required minimum, or past the deadline,
  shows a blocking window with no close button — download and restart happen there.
- **Verification before execution**: the manifest is signed (Ed25519, public key inside
  the app), the file hash is checked against it, and the code-signing certificate must
  match the pinned publisher. Any mismatch aborts and deletes the download.
- **Rollback**: the previous executable is kept as `.old-<version>` and restored if the
  new one does not confirm startup within 25 s.
- Downloads go through WinHTTP into a stable folder, so the file never carries the
  "downloaded from the internet" mark that triggers SmartScreen.

### Changed
- Code-signing certificate reissued as `CN=BTCTool` (was a personal name); the app pins
  both the new and the previous publisher during the transition.
- The old behaviour — opening the browser on `Download` — is gone.

## [3.4.0] — 2026-12-12

### Added — BTC-Test, a bench tool inside the suite
- **New tool `BTC-Test`** (window `BTC-Tools - Test`, mode `--test`, own tray entry),
  opened from the **TEST** button in the Watch tools row.
- **Converter** — one input, every format: hex, WIF (both forms), addresses
  (P2PKH / P2WPKH / P2SH-P2WPKH / P2TR), pubkeys, hash160, `scriptPubKey`,
  scripthash, xprv/xpub paths and BIP-39 seed. Works offline.
- **Lookup** — address or WIF: transactions, balance, first and last movement, days,
  status. A WIF is shown in **both forms**, with the declared one marked `(declared)`.
- **Batch** — paste a list or load a file, query in parallel, per-row status, CSV export
  with optional private keys (off by default).
- **Transaction** — txid decoding: confirmations, date, fee, vsize and every input/output
  with address and value.
- **Tools** — sat/BTC, double SHA-256, script to asm, address to scripthash.
- Read-only by design: it never touches the monitor files and never writes keys to disk.

### Documentation
- `docs/TEST.en.md` and `docs/TEST.pt-BR.md`: full reference of every tab, column and rule.
- `README.md` / `README.pt-BR.md`: six tools listed, version updated.

### Testing
- `_testes_test.py` runs in the build checklist: type detection, known vectors from
  `priv = 1`, WIF round trip, script/scripthash, conversions and (optional) live queries.
- Window, icon, tray entry and palette verified by the delivery checklist.

## [3.3.32] — 2026-12-12

### Fixed — a key is judged by the address form it declares
- **The verdict now uses only the addresses of the form the WIF declares.** A key stored as `5…`
  (uncompressed) derived a compressed-key SegWit address whose recent movement was being counted
  as the key's own last move — the log showed a date the wallet never shows (`ACCEPTED 2026-12-06`
  for a key whose own address last moved in 2022). Same rule applied to Watch, Extractor and Crack.
- **Log label shows the real form of the key.** The label was always built from the compressed WIF,
  so a key stored uncompressed was printed with a WIF that does not exist in the file.
- Crack no longer discards a hit whose movement sits on the form its pubkey declares.

### Fixed — interface
- The file list panel of the Extractor now follows the log to the end (the scroll position was
  measured after inserting, so it never scrolled).
- The activation/licence window uses the 256 px icon (it was a 64 px image being scaled up).

### Tests
- New key checklist on real keys (`_testes_chaves.py`): 10+ keys with known history, both forms,
  recent/old/no-history, checked offline and against the chain; wired into the build checklist.
- New checks: declared-form verdict in all three tools, log label form, window icon, log auto-scroll.

## [3.3.31] — 2026-12-10

### Fixed — a key stored in two forms is judged by all of its addresses
- **Compressed and uncompressed forms of the same key are now both derived.** They are different
  addresses: the tool used to keep only the compressed form, so a key could be `ACCEPTED` on one
  address and `REJECTED (no history)` on the other. Deduplication is now by script hash.
- **Hot load completes what is missing**: a key already monitored but with missing addresses is
  no longer skipped.
- **The rejected-key memo is cleared whenever a key is sent again** (extractor, IPC handoff or
  file import), so a wrong rejection no longer follows the key forever.

### Changed — honest counts on import
- `stored in the main tool: N new, M already stored` and
  `stored in the monitor: N new, M already stored - total T key(s)`; duplicates are removed by
  private key before delivery, so the log no longer counts lines as if they were keys.
- Date source is labelled `via Blockchain` (date source label).

### i18n
- Missing en-US strings in the extractor and in the watch (valid keys, addresses, movements,
  admission test, recent history) now translate.

## [3.3.30] — 2026-12-10

### Changed — one filter flow, no more "query failed" verdicts
- **Every key follows the same path: transaction lookup → server query (next server on
  failure) → 365-day filter.** A key is only approved or rejected when its last transaction
  is known; until then it is **PENDING** and keeps being queried (60 s rounds) — it is never
  counted as approved or rejected.
- **No "query failed" / "not confirmed" labels** anywhere: the date decides
  (`ACCEPTED (last move 2026-10-21 (49d))` / `REJECTED (last move 2019-12-07 (2559d) (>365d))`).
- **Line per key on load too**: the admission gate printed the five-server confirmation without
  printing the key — now each key has its own ACCEPTED/REJECTED/PENDING line.
- **Live card**: VERIFICADAS / ACEITAS / RECUSADAS / PENDENTES update on every verdict, and a
  rejected key leaves the list immediately.
- **Large volumes**: batch cap scales with the number of addresses, six retry rounds plus a
  persistent pass that rotates through servers until the transaction is found.
- **Faster start**: subscribe uses up to 12 connections (one per logical core, capped) with a
  250 ms stagger.
- **Extractor → watch is direct**: new keys are delivered to the running app (window message)
  instead of being left in a file; the app writes the queue and the approved list itself.
- **Tray**: the loose `Show` item opens the main tool again.

## [3.3.29] — 2026-12-09

### Fixed
- **Verification no longer looks stuck**: the batch has a hard time cap, so one silent server can
  no longer hold the whole check. Keys are decided in parallel and each line is printed the
  moment that key is decided (first lines in ~3 s instead of everything at the end).
- **Full file check dropped from minutes to under 30 s.** Server confirmations use a short
  timeout and independent-source lookups are cached.
- **Tray**: the loose `Show` item works again and brings up the main tool (Watch).

## [3.3.28] — 2026-12-09

### Fixed
- **The independent source no longer blocks a rejection by itself**: a key is kept only when
  that source sees movement **inside the window** (or cannot give a date). An old transaction
  no longer prevents the key from being rejected as stale.
- A key outside the window is now rejected with its date in the log, e.g.
  `REJECTED (last move 2023-03-07 (1372d) (>365d))`, after the five-server confirmation.

## [3.3.27] — 2026-12-09

### Fixed
- **Every verification line carries the date**: `key prefix…suffix - address -> ACCEPTED
  (last move 2026-11-09 (29d))`. When Electrum returns no block header, the date is taken
  from the transaction itself and, as a last resort, from an independent explorer API.
- **A key is never rejected without proof**: rejection needs five different Electrum servers
  reporting no movement together, plus a second opinion from an independent source. One
  server saying there is movement keeps the key.
- **Verification starts as soon as the keys are loaded**, instead of waiting for the server
  discovery cycle (which could take minutes and made it look like nothing was happening).
- **Key count is right**: the close message counted addresses, not keys (20 keys showed as 79).
- Five server confirmations now run in parallel, so a questionable key takes seconds instead
  of half a minute.

## [3.3.26] — 2026-12-09

### Fixed
- **Tray icon appears as soon as the app starts**, for every tool, instead of only when
  minimizing.
- **Tray icon is created inside the tool process.** The icon was previously hosted by a
  helper process that kept the temporary extraction folder locked, which produced
  `Failed to remove temporary directory` on exit and could leave a stale icon owner behind.
  Only one tool holds the icon at a time, and another open tool takes it back automatically
  if the owner closes.
- **Right-click menu on the icon works again** (a notification-icon version switch was
  changing the callback message and suppressing the popup).
- Tray icon is always placed in the visible notification area.

## [3.3.21] — 2026-12-08

### Fixed
- **Tray icon hidden by Windows 11.** The shell was adding the icon, but Windows keeps
  every new tray icon inside the "hidden icons" flyout unless it is promoted. Each build in
  a different folder counts as a new application, so the icon never showed up. The tool now
  marks its own entry as visible before adding the icon, so it always lands in the visible
  notification area.

## [3.3.20] — 2026-12-08

### Fixed
- **The tray icon was invisible**: the icon handle passed to the shell was empty because
  `icon.ico` never shipped inside the executable, and the fallback returned no icon. The
  icon is now loaded from the executable folder, from the bundle, or from the source
  folder, the fallback uses the real Windows resource, and `icon.ico` is embedded in the
  build.

## [3.3.19] — 2026-12-08

### Fixed
- **One tray icon for the whole suite.** Minimizing a second tool no longer leaves two
  icons behind, and the tooltip is always `BTC-Tools` (the watch used to create its own
  icon titled `BTC WATCH`).
- **Close in the tray menu actually closes the tool, skipping the minimize/close dialog**,
  as requested: the menu sends a command straight to the tool instead of a plain window
  close.
- **Scrapper**: the close button of the window shows the minimize/close dialog again, the
  extra `X` next to the tray checkbox is gone, and the window icon no longer falls back to
  the default Tk feather.
- **RECHECK reads the source actually in use** (the filtered list) instead of the whole
  pool, which reported `0 keys valid -> 0 addresses` while keys were on screen.
- The extractor label about workers is translated: `5 workers, no rate limit`.

## [3.3.18] — 2026-12-08

### Changed
- **Window titles carry the suite name**: `BTC-Tools - Watch`, `BTC-Tools - Extractor`,
  `BTC-Tools - Crack`, `BTC-Tools - Puzzle`, `BTC-Tools - Scrapper`. The tray icon itself
  is named **BTC-Tools** instead of repeating the tool name.
- The tray menu lists each open tool by its full window title and recognises windows
  again when they are restored.

### Fixed
- **The "view password" dialog is sized to its content** (460x127) and centered, so the
  COPY and CLOSE buttons no longer fall outside the window.
- Removed the "minimized to tray (double-click the icon to restore)" line from the log —
  the icon is single-click now.

## [3.3.15] — 2026-12-08

### Fixed
- **Tray menu labels follow the language and the house style**: `Show`, `Minimize`,
  `Close`, `Exit tray` — first letter only, no all-caps or all-lowercase entries.
- **The "minimize to tray" checkbox sits next to "always on top" in every tool.** In the
  puzzle window the box was packed on the opposite side of the bar and appeared hundreds
  of pixels away; it now follows the same side as the always-on-top control.
- New filter messages ("queries answered", "keys kept under monitoring") are translated
  in English as well, instead of the mixed output that appeared in the log.

## [3.3.12] — 2026-12-08

### Fixed
- **A key with history always has a date.** When no server returned the block header, the
  date is taken from the transaction itself (`transaction.get` returns the block time),
  so a key with movement is never left without a proven date.
- **"No proven date" no longer means a refusal.** A key that has history but whose date
  could not be read stays monitored and is re-evaluated on the next round, instead of
  being moved to the rejected list.
- The block header is now requested from every server on the list, one at a time, the
  same way as the history query.

## [3.3.11] — 2026-12-08

### Changed
- **A query that fails is no longer an answer.** Every address that the first pass could
  not read is asked again, server by server, down the whole server list, until one of
  them replies. Only then is the query considered failed — and even then it is not a
  verdict about the key.

### Fixed
- **Keys were being dropped from the filtered file when the query timed out**, even
  though they had already been verified in earlier runs. A key that no server answered
  for now stays monitored, is kept out of the rejected list, and is re-evaluated on the
  next round.
- Addresses that got no reply at all inside a batch were left out of the result and
  never retried; they are now treated as failures and go through the same retry.

## [3.3.10] — 2026-12-08

### Added
- **Tray icon in every tool**, with one menu for the whole suite: each running tool
  gets its own **Show / Minimize / Close** entries, and the menu lists only the tools
  that are actually open. Tool names are capitalized and the items follow the app
  language.
- **"Minimize to tray" checkbox** in all five windows, placed next to "Always on top",
  in the same position as in BTC WATCH.
- **BTC SCAN is now BTC PUZZLE**, with the same tray treatment as the other tools.

### Changed
- **Extractor lists scroll and follow the output by default**: the result table and the
  file list keep auto-scroll on, it turns off only while you scroll and comes back when
  you reach the end.
- **Keys with history or balance are shown in green** in the extractor result table.
- **History policy counts movement of any date**; the `recent` policy keeps the
  one-year window.
- Worker count and requests-per-worker are chosen in the window, so the speed does not
  depend on a hidden setting.

### Fixed
- **Extractor froze on large `.txt` files** after printing the line count: the batch
  list was rebuilt for every batch (quadratic cost). Files with 130k keys now run at
  the speed of the servers.
- **Minimizing a tool from the tray made it vanish from the menu** and there was no way
  to bring it back; hidden windows of a live process are now listed again.
- **Show no longer resizes or moves the window** — position and size are preserved.
- **Add Keys dialog opened with a light title bar**; it now follows the dark theme.
- Tray dialog and menu items no longer stay in Portuguese when the app runs in English.

## [3.2.87] — 2026-12-07

### Fixed
- **Extractor reads far more keys per second**: the key loop ran one key at a time and
  every worker shared a single 20 req/s bucket, so the worker setting had no effect.
  It now runs a thread pool (one connection per worker), with the rate taken from each
  worker's own limit.
- **One round trip per key**: the address lookups of a key are single request in a single
  request instead of three or four in series, and the block timestamp is only fetched
  when the admission policy needs a date.

### Changed
- The server list falls back to the embedded list instead of a single hard-coded host,
  so each worker talks to a different server.

## [3.2.86] — 2026-12-07

### Added
- **Extractor parallelism controls** in place of the speed button: a free workers field,
  a *safe ceiling* dropdown computed from the machine (cores and free memory) and a
  *req/s per worker* dropdown in steps of 5 (5 to 40, default 20).
- The window shows the product live — `100 x 20 = 2.000 req/s` — and warns when the
  number goes above what the machine or the servers can take.

### Changed
- Each worker talks to a **different Electrum server**, and the app halves that worker's
  rate on the first refusal, recovering slowly afterwards.

## [3.2.83] — 2026-12-07

### Fixed
- **ADD KEYS window** opens complete: the admission test, the days field and the
  `VERIFY AND ADD` button were missing because of a crash during construction.
- The window sizes to its content and is centred, instead of a fixed geometry.
- The window is now covered by the delivery checklist (title, size, theme, dark title
  bar and main button).

## [3.2.81] — 2026-12-07

### Added
- **Notice when a new version is published**, with `DOWNLOAD` and `LATER` — the app keeps
  working while it is open.
- **"Show only for mandatory updates" option** inside the notice: once ticked, it comes
  back only when the version is really required.

## [3.2.79] — 2026-12-07

### Added
- **New version notice**: the app asks the server for the latest published version and
  shows a small, non-blocking window with `DOWNLOAD` and `LATER`.
- **"Show only for mandatory updates" checkbox** inside that notice: once ticked, the
  notice stays away until the license itself requires a newer version.

### Notes
- The version endpoint only carries the notice. Blocking still comes from the license
  minimum version, checked on validation.

## [3.2.77] — 2026-12-07

### Fixed
- **No more "license check expired" while the server is reachable**: when the version
  endpoint does not answer, the guard now revalidates the license over the validation
  endpoint and keeps working.
- **TRY AGAIN button now answers**: it shows `CHECKING...` and, on failure, writes the
  reason on the window instead of doing nothing.
- The tool name travels inside the signed local state, so revalidation knows which tool
  to ask about.

## [3.2.76] — 2026-12-07

### Fixed
- **WHAT'S NEW header always visible**: the notice window carries its own title label
  (`WHAT'S NEW x.y.z`) above the body, instead of an empty line.
- **Release notes generated without markdown**: `###` headings and `**bold**` markers no
  longer leak into the window.
- **Notes in the right language**: the generator was reading a frozen
  `CHANGELOG.en.md`, so the English text could land in the Portuguese slot.

## [3.2.74] — 2026-12-07

### Fixed
- **Extractor and Crack now classify files the same way**: a `.dat`/`.wallet` without a
  Berkeley DB signature is skipped with `skipped (not BDB)` instead of being read as a
  plain text key list. One rule, both tools.

## [3.2.72] — 2026-12-07

### Fixed
- **Dialog windows size to their content** — action buttons are no longer pushed outside
  the frame on long messages.
- **Window titles**: every window carries its own title; the notes window shows
  `WHAT'S NEW x.y.z` instead of a generic caption.
- **Crack: column filter** window fits its buttons (320x470).
- **Extractor: results table** follows the dark theme (the native theme painted the
  field white).
- **Extractor counters** keep accumulating when the scan moves to the next file.

## [3.2.69] — 2026-12-07

### Fixed
- **Extractor counters keep accumulating** when the scan moves to the next file — they
  used to restart at zero, hiding the history total.
- **Window titles**: the notes window now shows `WHAT'S NEW x.y.z` instead of a generic
  caption, and every dialog carries its own title.

## [3.2.68] — 2026-12-07

### Added
- **Extractor: column filters on the results table** — click a header, pick the values,
  the table redraws; the funnel mark shows which column is filtered.
- **Extractor: CSV export** — exports the rows currently visible, with the filters applied.

### Fixed
- **History counter** could stay at zero when a key was accepted from the local cache.

## [3.2.66] — 2026-12-07

### Changed
- **Payment window**: clearer messages when a payment cannot be confirmed yet, and a
  direct link to the support group.

## [3.2.64] — 2026-12-07

### Changed
- **Extractor triage before extraction**: a wallet is skipped when it is flagged fake,
  when several wallets share the same public keys (same template) or when it has no
  history and no balance — no time is spent verifying keys that cannot pay.

## [3.2.63] — 2026-12-07

### Added
- **Card payments (Stripe)**: four plans — 7 days, 30 days, 1 year and lifetime.
- **BTC column filter by condition**: `>`, `>=`, `=`, `<=`, `<` and a range.
- **Language selector on the first run**, English (en-US) preselected.

### Fixed
- **Confirmation action centred below the plan buttons** (it used to break the
  two-column grid), and no prices are shown on the buttons.
- **Notes window fits the screen**: the height cap now follows the monitor.
- **Crack window came out white**: native Windows Treeview theme ignores the field
  colour; switched to the `clam` theme with its own style. Same for scrollbars,
  read-only entries and check buttons.
- **STOP did nothing on CHECK**: it now closes the connections in use and stops the
  running job; the extractor STOP closes the pools and returns the UI.
- **STOP button was disabled during CHECK**: a duplicated widget kept the visible one
  disabled.
- **Disabled window veil**: a block used `attributes("-disabled")`, which turns the
  window pale on Windows.
- **Summary window froze the tool**: the wallet-cluster pass ran on the UI thread.
- **wallet.dat read without `bitcoin-wallet.exe`**: native Berkeley DB reader.

## [3.2.35] — 2026-12-06

### Fixed
- **TRUST column with no provisional result**: each row is drawn once with its final
  verdict (FAKE / REAL / EMPTY), decided from that wallet's own data — it does not
  wait for the scan to finish or for another row.
- **FAKE wallets no longer add BTC** to the total.
- **Dark window title bars**: the DWM attribute is reapplied after the window is
  mapped (before that Windows ignored it and the title came out white).
- **Summary window** opens fully: size comes from its content, not from a saved
  geometry.

### Added
- **SAVE REPORT** in CRACK: CSV at `loot\relatorio_YYYYMMDD_HHMMSS.csv`.
- Main windows **maximised**, no restore.
- Default language **en-US**; PT-BR only when chosen in WATCH.
- Release notes once per version, marked in `%LOCALAPPDATA%\BTCTools\notas.json`
  (changing language does not reopen it).
- Checklist item 20: opens **every** window and fails on size, content, theme and
  title bar (real DWM state).

## [3.2.24] — 2026-12-06

### Added
- **Signed server responses** (HMAC-SHA256): a response without a valid signature
  is ignored, which defeats fake servers, `hosts` redirection and interception.
- **Signed local state** (`lic.dat`) bound to the hardware: detects edited file,
  copied from another machine, expired verification and clock moved forward or
  backward.

### Changed
- With no server reachable the app only unlocks with a recent verification
- Public `GET /v1/versao` reports the published version, the minimum and whether
  the update is mandatory.

## [3.2.21] — 2026-12-06

### Fixed
- **Green row without a password**: exhausting the wordlist in the brute force
  marked the wallet `OPEN` with no password (hashcat exit code 1 was treated as a
  hit). It now only turns `OPEN` with the recovered password, read from the
  potfile line that matches that wallet's hash.
- **Outdated-version warning on exit**: the tool's shutdown went to the server
  without a version and the panel logged `versao_antiga`. Shutdown now reports the
  version, and the server does not compare a version that was not declared.

### Changed
- Windows open centered on first run; position memory applies from the second run.
- Release notes appear once per published version, with that version's CHANGELOG.

## [3.2.17] — 2026-12-06

### Changed
- Column `REAL/FAKE` renamed to **TRUST**.
- **TRUST** now shows `REAL`, `FAKE` or `VAZIA` / `EMPTY`; before it showed
  `REAL` on every row.

### Fixed
- An **encrypted wallet with zero movement** stayed `ENCRYPTED`; it now goes to
  `VAZIA` / `EMPTY` in red. The rule applies to encrypted and passwordless
  wallets alike: zero movement, zero history, empty row.

## [3.2.16] — 2026-12-06

### Added
- **Actions on an opened wallet**: double click shows the password in a
  read-only field with a copy button; context menu with view password, copy
  password, send to extract and export keys; SEND TO EXTRACT button on the bar.

### Fixed
- **REAL/FAKE column** now shows `VAZIA` / `EMPTY` when no key has history.
- **Wrong green**: an encrypted wallet showed as `OPEN` without a password when
  the master key record was not read. `OPEN` in green now requires a recovered
  password or proven history.
- **Password on the row**: after cracking, the row shows `OPEN / PASS:<password>`.

## [3.2.14] — 2026-12-06

### Added
- **TOKENLIST**: builds candidates from the likely password (case, leet, years,
  symbols, separators and Portuguese words). It runs **before** the wordlist;
  the wordlist stays the main source.
- **EXPORT KEYS**: decrypts and exports the keys of the wallet whose password was
  found, with address and private key, to a file in the state folder.
- **Mold classification**: wallets sharing most addresses are marked as forged;
  those with no history on any key are marked empty (`VAZIA` / `EMPTY`).

### Fixed
- **CPU cracking**: the public/encrypted key pair was matched in the wrong order,
  so no password was ever accepted. The encrypted key is now read from the record
  that precedes the pubkey.
- **Per-row status**: `OPEN` (green) only with history or a recovered password;
  `VAZIA` and `FAKE` in red; `ENCRYPTED` in yellow.

### Security
- Wordlist and tokenlist are treated as data: size, NUL bytes, executable header
  and line length are validated before use.

## [3.2.8] — 2026-12-06

### Added
- **CRACK: per-row status** — `OPEN` (green: no password or password already found),
  `ENCRYPTED` (yellow: encrypted, password pending), `NO HASH` and `NO BDB` (red).
  The row turns `OPEN` the moment the password is recovered.
- **CRACK: `PASS/SALT` column** — `YES/YES` (with salt), `YES/NO` (no salt),
  `YES/-` (unknown salt), `NO/-`, `-/-`.
- **CRACK: `PASTA` column** with the wallet directory.
- **CRACK: progress bar** between the buttons and the list — stage, `tested / total`
  and `passwords/s`, in the theme colour, same as the extractor.
- **CRACK: GPU/CPU engine** — GPU uses the card; CPU lets you pick 1 to 16 threads.
  A wallet without salt switches to CPU automatically.
- **CRACK: batch selection** — checking rows (☐/☑) cracks them one after another;
  selecting a row checks it.
- **`wordlist.txt` next to the executable** (67,830 passwords, plain text). The
  customer can replace the file or point to another one with the **WORDLIST** button.

### Fixed
- **Modern wallet read as legacy**: the `mkey` record is now parsed in full
  (encrypted key, salt, method and iterations). Previously the salt came out empty
  and the wallet showed as "cannot be cracked".
- **Recursive scan** on CHECK: it now walks every subfolder of the chosen path.
- **STOP** really interrupts the crack, including on the GPU engine.
- **Version** is no longer a hardcoded constant: each build increments it and the
  app reads the `VERSION` file.
### Security
- The wordlist is treated as **data**: size, NUL bytes, executable header and line
  length are validated before use; nothing from the file becomes a command.

## [3.2.0]

### Changed
- **`loot/` left the exe folder**: log, in-use server cache and engine state live in
  `%LOCALAPPDATA%\BTCTools\loot` (writable from a read-only folder). The first run
  copies the old files once.

### Fixed
- WATCH no longer re-checks rejected keys: the list lives in `chaves_rejeitadas.json`,
  read before any network query; add-keys writes to it too.
- WATCH: a key without a proven date never enters the monitor (ACCEPTED/REJECTED/FAILED).
- Extractor: history query progress every 500 addresses, labelled.
- Watch log translations audited (0 Portuguese lines left).
### Added
- CRACK: clicking an encrypted wallet row selects the target; CRACK uses only that one.
- WATCH: RECHECK button (on screen) and EXPORT KEYS (WIF+address backup).
## [3.1.50] — 2026-12-05

### Added
- WATCH: ACCEPTED in green on hot load, with last-move date and days.
- WATCH: "hot" admission policy — switching the radio applies on the next scan while running.
- EXTRACTOR: radios ordered recent history (default) → with history → with balance.
- Progress bar in the theme colour (orange/gold) in extractor and scan.

### Fixed
- Watch translations: `hot: filter … (N removed)`, `file changed: … -> hot load`, `received … ACCEPTED/REJECTED`.

## [3.1.49] — 2026-12-05

### Fixed
- "start with Windows" came checked because of an orphan entry pointing to python/venv; now it starts
  unchecked and only counts when it points to the current exe.
- When checked, it creates `BTC Tools.lnk` in the Startup folder (visible in Settings) via PowerShell.
- "minimize to tray" is the only option checked by default.

## [3.1.48] — 2026-12-05

### Fixed
- EXTRACTOR: the event queue mixed 2- and 4-item tuples and killed the window update
  (frozen bar, stalled table). Both formats are accepted now.
- Progress also for invalid keys.
- Duplicates counted by private key: `keys2.txt` 11,430 lines → 2,970 real keys.
- CRACK: REAL/FAKE without `bitcoin-wallet.exe` (native Berkeley DB reading).

### Added
- ABOUT queries the server on every click (days left or lifetime).
- "always on top" unchecked by default in every tool.

## [3.1.47] — 2026-12-05

### Added
### Fixed
- CRACK marked everything FAKE when `bitcoin-wallet.exe` was missing.
- EXTRACTOR read only 6 text files (13k keys); now it reads every readable file (55 files,
  107k keys) and understands pywallet JSON dumps.
- Scan layout split into two rows (it overflowed the width in EN).

## [3.1.46] — 2026-12-04

### Added
- BTC SCAN aligned with the other tools (icon, dark bar, i18n, translated log, window memory).
- Position memory in EVERY window, dialogs included.
- Activation screen centred and translated.

## [3.1.45] — 2026-12-04

### Fixed
- Watch log fully translated in EN-US (122 messages, indentation preserved).

## [3.1.44] — 2026-12-04

### Changed

- `loot/` left the exe folder: log, in-use server cache and engine state now live
  in `%LOCALAPPDATA%\BTCTools\loot` (writable even from a read-only folder).
  The first run copies the old files once.

### Added
- **Window memory in every tool** (watch, crack, extract and the range scanner): stores
  geometry **and** maximized state in `dados/janela.json`. Closing maximized reopens
  maximized; maximizing at any moment persists right away (no need to close with X);
  restoring returns to the last normal position.

## [3.1.43] — 2026-12-02

### Added
- **SERVERS card** in BTC WATCH, before the keys card: `active/total` from the
  discovery cycle.

### Changed
- BTC CRACK: **CHECK** button (was TRIAGE); row colors with **FAKE red** taking
  priority over any other state; `with history` green, `with balance` gold;
  `mkey` and `read only` red.
- BTC EXTRACT: the folder button became **OPEN OUTPUT** and a real **EXIT** was added.
- Crack legend and log lines translated in EN-US (MOV/REAL-FAKE/PASS legend, file count,
  `skipped (not BDB)`).

## [3.1.42] — 2026-12-02

### Fixed
- **Server discovery returning only 1 result**: both remote third-party lists now
  answer 404 and only the fixed seeds were left. The app now loads an **embedded
  base list** (hundreds of servers) and uses the network only to add new peers.

### Added
- `forks/atualizar_servidores.py`: rebuilds the embedded list from the third-party
  source (1209k), the project's curated list and the servers used by previous
  builds. Runs before every packaging step.

## [3.1.41] — 2026-12-02

### Fixed
- **BTC WATCH log in EN-US**: the panel now translates engine messages with a
  glossary, covering lines with values in the middle — file read, filter, cache,
  discovery, key/address counts, verification, stored records and rejections.
  In pt-BR nothing changes.

## [3.1.40] — 2026-12-02

### Added
- **Progress bar** in BTC EXTRACT, discreet, right below the status log.
- **SPEED** on its own row in BTC EXTRACT and BTC CRACK (it used to fall outside
  the visible area in the action bar), with the level translated in EN-US.

### Fixed
- BTC WATCH log in EN-US: discovery, worker and verification lines
  (`discovery: 791 OK / 16 failed in 79s`, `worker at …`, `checked … -> REJECTED`).
- Extractor texts in EN-US: `Directory`, `key i/total`, `STORED`,
  `has history / no history`, `new`, message about key outside the curve.
- BTC CRACK log translated: `done: N wallet(s), N key(s), N skipped`.
- BTC WATCH: destination/fee/connection line uses a single font and size.

## [3.1.37] — 2026-12-02

### Added
- **Per-column filters in BTC CRACK** (Excel style): click a header, pick values
  with check boxes or type a free term. Filters combine across columns and the
  header shows `▼` while a filter is active.
- **FILE button** in BTC CRACK: checks one `wallet.dat` without scanning a folder.
- **REAL/FAKE column**: authenticity thermometer before the status, with seven
  local checks (Berkeley DB, versions, mkey, secp256k1 pubkeys, hdchain,
  bestblock, orderposnext). A critical failure marks `FAKE` with the reason.
- **PASS column**: `YES` password protected, `NO` plain wallet, `?` unreadable.
- **SPEED** in BTC CRACK and BTC EXTRACT: SLOW / NORMAL / FAST, persisted and
  applied on the next run.

### Changed
- `C/HIST` → `MOV`; `VERDICT` → `STATUS`; numeric columns centered.
- BTC CRACK: wallet verification now queries over several connections at once.
  Measured: 17 → 41 → 80 addresses/s (SLOW/NORMAL/FAST).
- BTC EXTRACT: key verification 4.9 → 20.7 keys/s in NORMAL mode.

### Fixed
- EN-US logs: `verificando`/`checking`, `valid`/`with_hist`/`with_balance`/`stored`
  and BTC CRACK statuses (`WITH BALANCE`, `with history`, `empty`, `no address`,
  `no mkey`, `not BDB`, `read only`).

## [3.1.33] — 2026-12-01

### Fixed
- **Keys already under monitoring skipped verification.** Only keys added in that
  moment were checked; the ones already in the file were merely watched. The app
  now checks the file once per run, a few seconds after startup
  (`N chave(s) monitorada(s): conferindo uma vez`).
- **Local sync state blocked resends.** A stale local mark made the app treat an
  item as already sent even when the server had no record. The mark is no longer
  consulted; the server deduplicates on its own and reports how many records it
  stored.
- **`AttributeError` on startup.** A new method was declared in the wrong class
  of the UI file: it compiled, passed pyflakes, and crashed the app in
  `__init__` (`'_tkinter.tkapp' object has no attribute ...`). The method was
  moved to the class that calls it and verified through the AST.

### Tooling
- **Checklist, item 12 (UI opens)**: now reads the executable's `stderr` and
  fails on any `Traceback`, and also fails when the process exits by itself.
  It used to count system windows, so a window from another program returned
  `ok` while the app crashed during startup.
- **Publishing**: `gh release create` on an existing tag does not replace the
  published asset. The release is deleted and recreated, ensuring the binary in
  the wild is the one that passed the checklist.

## [3.1.26] — 2026-12-01

### Added
- **SCAN button** in the BTC WATCH bar: opens the range scanner inside the same
  executable (`--varre` mode), no extra file and no separate exe.
- Scanner engine and screen go into the **encrypted blob** like any module.

### Fixed
- **BTC EXTRACT clipped its policy control**: the window was 840 px while the
  content needed 859, cutting "com histórico". It now sizes to content (875x732).
- **Policy as radio buttons** instead of the `OptionMenu` (Tk's own font/height):
  `Segoe UI 9`, background `#161b22`, text `#c9d1d9`, lowercase labels.
- The scanner writes `hits_varredura.txt` and `estado_varredura.json` **next to
  the exe** — before they landed in the bundle temp folder and vanished on close.

### Added (verification)
- **Visual checklist** (`forks/verificar_visual.py`): opens each window and
  checks element by element (visible, inside the area, palette colour) + PNG.

## [3.1.25] — 2026-12-01

### Fixed
- **BTC EXTRACT was clipping the policy control**: the window was 840 px wide
  while the content needed 859, cutting the "com histórico" label. It now sizes
  to its content (875x732) with a matching minimum.
- **Policy as radio buttons**: it was an `OptionMenu` (Tk's own font and height,
  off-standard). Now three radios in the BTC WATCH style — `Segoe UI 9`,
  background `#161b22`, text `#c9d1d9`, lowercase labels.

### Added
- **Visual checklist** (`forks/verificar_visual.py`): opens every window for
  real and checks **element by element** — visible, inside the area, palette
  colour — saving a PNG of each. Today: 5 windows, 24 ok, 0 failures.

## [3.1.24] — 2026-12-01

### Added
- **CHECK KEY** in BTC EXTRACT: paste a WIF, 64-char hex or address and get the
  **full dossier** — hex, compressed and uncompressed WIF, all three addresses
  (P2PKH compressed, P2PKH uncompressed and P2SH-segwit) with balance,
  transaction count and last activity. Queries the Electrum chain (rotating
  pool, 25 req/s) and writes the dossier to `dossie.txt` in the output folder.
- Re-checks a dumped key without scanning anything: the spot verification that
  was missing for "does this key hold money?".

## [3.1.23] — 2026-11-30

### Fixed
- **ABOUT window rebuilt**: the three buttons are now identical (same
  background, text colour and width) and **uppercase**. The footer is reserved
  before the content, so nothing sits against the edge, and the window now sizes
  itself to its content.
- **No white system boxes** in any of the three tools: notices that used
  `messagebox` (extractor and monitor) now open in the dark modal; the network
  switch confirmation got its own themed dialog.
- **No dialog locks the app**: removed `grab_set` from the two dialogs still
  using it (file conflict and network confirmation).
- Colour `#d8a32a` (off-palette) replaced by the standard warning colour.

### Added
- **Appearance checklist** in the delivery verifier (item 13): white system box,
  widget without `bg`/`fg`, off-palette colour and focus-locking dialog. Today:
  21 ok, 0 failures.

## [3.1.22] — 2026-11-30

### Added
- **RELEASE NOTES window** on first launch, with a plain list of what changed. On
  close the app writes `changelog: true` to the config and never opens it again.
- **OPEN TICKET button** in the ABOUT window, pointing to
  `github.com/blackunixteam/BTC-Tool/issues/new/choose`. Label and text in both
  languages (PT-BR / EN-US) according to the selection.

## [3.1.20] — 2026-11-30

### Fixed
- **A key with balance always enters BTC WATCH.** The admission filter now only
  decides about history; any key holding balance is accepted regardless of the
  chosen policy, and the log reports how many entered and the sats total.
- **Removed the “com saldo” / with-balance option** from the admission test: it
  existed to filter what already enters without a filter.
- **`fee` alignment** in BTC WATCH: fixed-width, right-aligned value, so `auto`
  and `12.5` no longer shift the label.
- **BTC EXTRACT policy menu**: width is now measured from the longest label —
  “com histórico” is no longer truncated.

## [3.1.19] — 2026-11-30

### Changed
- Notice title now uses the **same title colour as the other windows** (`#f0b72f`),
  in both Portuguese and English.

## [3.1.18] — 2026-11-30

### Fixed
- **No more white Windows boxes in BTC CRACK.** Validation errors (missing chat,
  missing folder) and the Telegram help fallback used the native `messagebox`,
  which is light and ignores the theme. All of them now open in the same dark
  modal.
- If the modal itself fails, the safety net is a dark window with a themed title
  bar instead of a white system box.

## [3.1.17] — 2026-11-30

### Fixed
- **White title bar on the notice window**: `DwmSetWindowAttribute` was applied
  before the window became visible and Windows ignored it. The window is now
  deiconified, the attribute applied and repeated 300 ms later; if DWM refuses,
  it retries after 200 ms.
- `transient()` was **hiding the notice** (state `withdrawn`): the window is
  reshown at the end of setup.

## [3.1.16] — 2026-11-30

### Changed
- The notice window now **sizes itself to its content** — the whole help text and
  the CLOSE button fit, with no scrollbar.
- Scrolling only appears when the content is taller than the screen (last resort).

## [3.1.15] — 2026-11-30

### Fixed
- **The Telegram help (?) window flashed and vanished**, and BTC CRACK then hung
  until it was killed from Task Manager. Two causes: the modal was taller than
  the screen while the button bar was drawn last, ending up outside the visible
  area; and `grab_set` locked focus into a dialog with no reachable close button.
- The modal now has a **scrollable area** and the button bar is reserved at the
  bottom before the content, so FECHAR / CLOSE is always visible. `Esc` closes it
  too.
- Removed `grab_set`: the app no longer gets stuck behind the notice.
- Modal failures now write the traceback to the log instead of vanishing silently.

## [3.1.14] — 2026-11-30

### Added
- **CRACK PASSWORD button** in BTC CRACK. The triage used to identify an
  encrypted wallet and stop there; it now keeps the hash in **hashcat mode 11300**
  format and the button feeds it to hashcat with the chosen wordlist, with
  `--status` in the log. Without hashcat installed the app prints the exact
  command.
- Hashes are written to `loot\hashes_wallet.txt`, with `hashcat.pot` alongside.

### Fixed
- **Window icon**: `iconphoto` was applied before the window was mapped and
  Windows replaced it with the default icon on first paint. It is now reapplied
  350 ms later.
- The delivery checklist now validates the **exe icon colour** (logo orange)
  instead of only the existence of the resource — the gap that let a wrong icon
  through.

## [3.1.13] — 2026-11-30

### Changed
- **The Telegram session now lives next to the executable.** The app no longer
  depends on a fixed folder (`D:\Tools\tg-files`): the `sessao.session` file
  inside the `BTC-Watch.exe` folder is enough. The field accepts an absolute
  path, a bare file name (resolved against the exe folder) or stays empty to use
  that default.
- **The `.env` file is also read from the executable folder** to prefill API ID
  and API HASH.
- The help text (**?** button) now explains that the session proves the login,
  that it must be copied next to the exe and that the field accepts an absolute
  path or just the file name.

### Fixed
- A relative path typed in the field was resolved against the **working
  directory**, which changes depending on the shortcut used to launch the app.
  It now always resolves against the executable folder.

## [3.1.12] — 2026-11-30

### Changed
- **Simpler Telegram**: the topic field is now collapsed behind the **+ fórum**
  link — a regular channel downloads everything with only the chat filled in.
  Previously, typing the "Files" tab name there produced an error and nothing
  was downloaded.
- **EXT field** next to the destination: `dat` by default (only what the triage
  uses), accepts a list (`dat,txt`) and empty means everything. It turns a
  channel with 51 files / 6.43 GB into 2 files when only `.dat` matters.
- API ID and API HASH are **prefilled from the tg-files `.env`** when the config
  is empty; the session points to `sessao.session` automatically.
- A **?** button next to the credentials explains, step by step, where to get
  `api_id`/`api_hash` (my.telegram.org) and what the session file is.

### Fixed
- **Two simultaneous runs** locked the session (`database is locked`) with no
  message. The second run is now refused with a clear warning.
- Telegram errors translated: `ChannelPrivateError` and `FloodWait` become
  "Telegram refused the search right now, wait 1–2 minutes".
- **In-app notice modal** returned without waiting to be closed (missing
  `wait_window`), so the help window vanished behind the main one.

## [3.1.11] — 2026-11-29

### Changed
- The renewal window is now split by language: one **como renovar (português)**
  block and one **how to renew (english)** block, each with its own steps —
  previously both languages were mixed in the same line.
- The full key is shown in the notice, together with the expiry date.

### Added
- The **RENEW ON TELEGRAM** button carries the key in the link
  and opens the menu with it already selected — no typing needed.
- **COPIAR CHAVE / COPY KEY** button for Telegram Web users.
- Instructions in the notice itself: on Telegram Web, send `/start` with the key.

## [3.1.10] — 2026-11-29

### Fixed
- **The version sent to the server came from `config.json`.** Without that file
  the app reported `1.0.0`, the server treated it as an old client and replied
  with plain text instead of the modal — resulting in an unstyled notice, no
  icon and, in some cases, a running process with no window. The version now
  comes from the executable's own constant.
- **All notices share one window**: outdated version, expired, revoked, invalid
  key and machine limit use the same dark modal, with the app icon and the
  masked key.
- **The window measures its own content** instead of a fixed height — the plan
  list used to be cut off.
- The process now exits properly after the notice.

### Added
- **Renewal window** with step-by-step instructions, a plan table
  (7 / 30 / 365 days and lifetime) and a **RENEW ON TELEGRAM** button that opens
  the sales bot.

## [3.1.5] — 2026-11-29

### Added
- **Outdated version** warning in a **bilingual modal window**, showing the
  installed version, the required minimum and a button that opens the download
  page.
- Clients older than this version receive the same message as text during
  validation, so the warning is readable even without the modal.
- **Language menu** (`PT-BR` / `EN-US`) on the main screen. The choice is stored in
  the active network profile and applies to BTC WATCH, BTC EXTRACT and BTC CRACK,
  which now open already translated.
- **Network selector** `NETWORK: MAINNET` / `NETWORK: TESTNET`. Each network has its
  own configuration file (`config_mainnet.json`, `config_testnet.json`) and separate
  key files; switching networks neither mixes them nor loses the configured
  destination.
- **Destination address change inside the app**, validated against the active
  network: a malformed address or one from another network is refused before saving.
- **Key network check on import**: a testnet WIF is refused on mainnet and a mainnet
  WIF is refused on testnet, with the reason in the report.
- **Admission test "no filter — clean key"**: accepts a valid key without querying
  history or balance.
- **Wallet diagnostics** in BTC CRACK (DIAGNOSE button) and BTC EXTRACT: classifies a
  `wallet.dat` as real, suspicious or fake by comparing pubkey and privkey record by
  record and counting valid and invalid entries.
- **Consistent connection status**: with no key loaded the indicator stays neutral
  instead of showing an error.

### Fixed
- Counters, admission legends, extractor and crack columns and buttons remained in
  Portuguese in English mode; escaped accents bypassed translation.
- Extractor and crack could not find the configuration when running as an executable
  and stayed in Portuguese.
- Close window and ABOUT window were not translated.
- Phase label stayed stuck at "zero keys" after loading keys.
- Accepted keys were written to the wrong network file when the active network was
  testnet, leaving the counter at zero.
- Mainnet server discovery was triggered in testnet mode.

### Changed
- All admission labels lowercased in both languages.
- Activity counter font unified; export selector width increased so "with history"
  is not truncated.

## [2.4.3] — 2026-11-29

### Added
- **Close prompt**: `MINIMIZE` (monitoring continues in the tray) or `CLOSE`
  (monitoring stops). The red warning appears only when a key is loaded.
- **Immediate key reload** when adding keys, without waiting for a check cycle.
- **Live phase counter**, refreshed every second.
### Fixed
- **+ LOAD KEYS** window opened with a light title bar.
- **with history** checkbox in the extractor was truncated on the selector line.
- Added keys did not show up immediately in the monitored address list.

### Changed
- Version removed from window titles; the information moved to the ABOUT tab.

## [2.0.0] — 2026-11-29

### Changed
- **One executable, three modes**: BTC WATCH (default), BTC EXTRACT and BTC CRACK,
  through the main screen buttons or the `--extract` and `--crack` parameters.## [3.5.2] — 2026-12-13

### Fixed
- **In-app update downloads the release asset**, not the release page: the download used to save
  the HTML page (~147 KB) and fail the size check.
- **Resumable download over `urllib` with `Range`**: GitHub drops the connection mid-transfer and
  the transfer now resumes until the whole file arrives.
- **Full-file integrity**: SHA-256 is computed over the complete file and compared with the signed
  manifest; a mismatch restarts the download once.
- **Restart waits for the old process**, clears `_MEIPASS2`/`_PYI_*` before launching and never
  starts a second instance (rollback is skipped when the new build is already running).
- **Version comes from the `VERSION` file next to the exe**, so the notice never offers to replace
  the app with itself.
- **Update check retries while a dialog is open** instead of being skipped by What's New.
- **Update window**: action buttons centered, text in English.

## [3.5.1] — 2026-12-13

### Fixed
- **"Download now" opened the release page instead of downloading.** The update notice
  was built from a two-field summary (version + page URL) and lost the manifest fields,
  so the in-app downloader had nothing to stream and fell back to the browser. The notice
  now carries the whole manifest: asset URL, size and SHA-256.

## [3.5.0] — 2026-12-13

### Added — in-app update
- **The update notice downloads the new version itself.** `Download now` streams the
  release asset with a progress bar; when it finishes the button becomes
  `Restart and update`, which swaps the executable in place and relaunches it.
- **Mandatory updates**: a version below the required minimum, or past the deadline,
  shows a blocking window with no close button — download and restart happen there.
- **Verification before execution**: the manifest is signed (Ed25519, public key inside
  the app), the file hash is checked against it, and the code-signing certificate must
  match the pinned publisher. Any mismatch aborts and deletes the download.
- **Rollback**: the previous executable is kept as `.old-<version>` and restored if the
  new one does not confirm startup within 25 s.
- Downloads go through WinHTTP into a stable folder, so the file never carries the
  "downloaded from the internet" mark that triggers SmartScreen.

### Changed
- Code-signing certificate reissued as `CN=BTCTool` (was a personal name); the app pins
  both the new and the previous publisher during the transition.
- The old behaviour — opening the browser on `Download` — is gone.

## [3.4.0] — 2026-12-12

### Added — BTC-Test, a bench tool inside the suite
- **New tool `BTC-Test`** (window `BTC-Tools - Test`, mode `--test`, own tray entry),
  opened from the **TEST** button in the Watch tools row.
- **Converter** — one input, every format: hex, WIF (both forms), addresses
  (P2PKH / P2WPKH / P2SH-P2WPKH / P2TR), pubkeys, hash160, `scriptPubKey`,
  scripthash, xprv/xpub paths and BIP-39 seed. Works offline.
- **Lookup** — address or WIF: transactions, balance, first and last movement, days,
  status. A WIF is shown in **both forms**, with the declared one marked `(declared)`.
- **Batch** — paste a list or load a file, query in parallel, per-row status, CSV export
  with optional private keys (off by default).
- **Transaction** — txid decoding: confirmations, date, fee, vsize and every input/output
  with address and value.
- **Tools** — sat/BTC, double SHA-256, script to asm, address to scripthash.
- Read-only by design: it never touches the monitor files and never writes keys to disk.

### Documentation
- `docs/TEST.en.md` and `docs/TEST.pt-BR.md`: full reference of every tab, column and rule.
- `README.md` / `README.pt-BR.md`: six tools listed, version updated.

### Testing
- `_testes_test.py` runs in the build checklist: type detection, known vectors from
  `priv = 1`, WIF round trip, script/scripthash, conversions and (optional) live queries.
- Window, icon, tray entry and palette verified by the delivery checklist.

## [3.3.32] — 2026-12-12

### Fixed — a key is judged by the address form it declares
- **The verdict now uses only the addresses of the form the WIF declares.** A key stored as `5…`
  (uncompressed) derived a compressed-key SegWit address whose recent movement was being counted
  as the key's own last move — the log showed a date the wallet never shows (`ACCEPTED 2026-12-06`
  for a key whose own address last moved in 2022). Same rule applied to Watch, Extractor and Crack.
- **Log label shows the real form of the key.** The label was always built from the compressed WIF,
  so a key stored uncompressed was printed with a WIF that does not exist in the file.
- Crack no longer discards a hit whose movement sits on the form its pubkey declares.

### Fixed — interface
- The file list panel of the Extractor now follows the log to the end (the scroll position was
  measured after inserting, so it never scrolled).
- The activation/licence window uses the 256 px icon (it was a 64 px image being scaled up).

### Tests
- New key checklist on real keys (`_testes_chaves.py`): 10+ keys with known history, both forms,
  recent/old/no-history, checked offline and against the chain; wired into the build checklist.
- New checks: declared-form verdict in all three tools, log label form, window icon, log auto-scroll.

## [3.3.31] — 2026-12-10

### Fixed — a key stored in two forms is judged by all of its addresses
- **Compressed and uncompressed forms of the same key are now both derived.** They are different
  addresses: the tool used to keep only the compressed form, so a key could be `ACCEPTED` on one
  address and `REJECTED (no history)` on the other. Deduplication is now by script hash.
- **Hot load completes what is missing**: a key already monitored but with missing addresses is
  no longer skipped.
- **The rejected-key memo is cleared whenever a key is sent again** (extractor, IPC handoff or
  file import), so a wrong rejection no longer follows the key forever.

### Changed — honest counts on import
- `stored in the main tool: N new, M already stored` and
  `stored in the monitor: N new, M already stored - total T key(s)`; duplicates are removed by
  private key before delivery, so the log no longer counts lines as if they were keys.
- Date source is labelled `via Blockchain` (date source label).

### i18n
- Missing en-US strings in the extractor and in the watch (valid keys, addresses, movements,
  admission test, recent history) now translate.

## [3.3.30] — 2026-12-10

### Changed — one filter flow, no more "query failed" verdicts
- **Every key follows the same path: transaction lookup → server query (next server on
  failure) → 365-day filter.** A key is only approved or rejected when its last transaction
  is known; until then it is **PENDING** and keeps being queried (60 s rounds) — it is never
  counted as approved or rejected.
- **No "query failed" / "not confirmed" labels** anywhere: the date decides
  (`ACCEPTED (last move 2026-10-21 (49d))` / `REJECTED (last move 2019-12-07 (2559d) (>365d))`).
- **Line per key on load too**: the admission gate printed the five-server confirmation without
  printing the key — now each key has its own ACCEPTED/REJECTED/PENDING line.
- **Live card**: VERIFICADAS / ACEITAS / RECUSADAS / PENDENTES update on every verdict, and a
  rejected key leaves the list immediately.
- **Large volumes**: batch cap scales with the number of addresses, six retry rounds plus a
  persistent pass that rotates through servers until the transaction is found.
- **Faster start**: subscribe uses up to 12 connections (one per logical core, capped) with a
  250 ms stagger.
- **Extractor → watch is direct**: new keys are delivered to the running app (window message)
  instead of being left in a file; the app writes the queue and the approved list itself.
- **Tray**: the loose `Show` item opens the main tool again.

## [3.3.29] — 2026-12-09

### Fixed
- **Verification no longer looks stuck**: the batch has a hard time cap, so one silent server can
  no longer hold the whole check. Keys are decided in parallel and each line is printed the
  moment that key is decided (first lines in ~3 s instead of everything at the end).
- **Full file check dropped from minutes to under 30 s.** Server confirmations use a short
  timeout and independent-source lookups are cached.
- **Tray**: the loose `Show` item works again and brings up the main tool (Watch).

## [3.3.28] — 2026-12-09

### Fixed
- **The independent source no longer blocks a rejection by itself**: a key is kept only when
  that source sees movement **inside the window** (or cannot give a date). An old transaction
  no longer prevents the key from being rejected as stale.
- A key outside the window is now rejected with its date in the log, e.g.
  `REJECTED (last move 2023-03-07 (1372d) (>365d))`, after the five-server confirmation.

## [3.3.27] — 2026-12-09

### Fixed
- **Every verification line carries the date**: `key prefix…suffix - address -> ACCEPTED
  (last move 2026-11-09 (29d))`. When Electrum returns no block header, the date is taken
  from the transaction itself and, as a last resort, from an independent explorer API.
- **A key is never rejected without proof**: rejection needs five different Electrum servers
  reporting no movement together, plus a second opinion from an independent source. One
  server saying there is movement keeps the key.
- **Verification starts as soon as the keys are loaded**, instead of waiting for the server
  discovery cycle (which could take minutes and made it look like nothing was happening).
- **Key count is right**: the close message counted addresses, not keys (20 keys showed as 79).
- Five server confirmations now run in parallel, so a questionable key takes seconds instead
  of half a minute.

## [3.3.26] — 2026-12-09

### Fixed
- **Tray icon appears as soon as the app starts**, for every tool, instead of only when
  minimizing.
- **Tray icon is created inside the tool process.** The icon was previously hosted by a
  helper process that kept the temporary extraction folder locked, which produced
  `Failed to remove temporary directory` on exit and could leave a stale icon owner behind.
  Only one tool holds the icon at a time, and another open tool takes it back automatically
  if the owner closes.
- **Right-click menu on the icon works again** (a notification-icon version switch was
  changing the callback message and suppressing the popup).
- Tray icon is always placed in the visible notification area.

## [3.3.21] — 2026-12-08

### Fixed
- **Tray icon hidden by Windows 11.** The shell was adding the icon, but Windows keeps
  every new tray icon inside the "hidden icons" flyout unless it is promoted. Each build in
  a different folder counts as a new application, so the icon never showed up. The tool now
  marks its own entry as visible before adding the icon, so it always lands in the visible
  notification area.

## [3.3.20] — 2026-12-08

### Fixed
- **The tray icon was invisible**: the icon handle passed to the shell was empty because
  `icon.ico` never shipped inside the executable, and the fallback returned no icon. The
  icon is now loaded from the executable folder, from the bundle, or from the source
  folder, the fallback uses the real Windows resource, and `icon.ico` is embedded in the
  build.

## [3.3.19] — 2026-12-08

### Fixed
- **One tray icon for the whole suite.** Minimizing a second tool no longer leaves two
  icons behind, and the tooltip is always `BTC-Tools` (the watch used to create its own
  icon titled `BTC WATCH`).
- **Close in the tray menu actually closes the tool, skipping the minimize/close dialog**,
  as requested: the menu sends a command straight to the tool instead of a plain window
  close.
- **Scrapper**: the close button of the window shows the minimize/close dialog again, the
  extra `X` next to the tray checkbox is gone, and the window icon no longer falls back to
  the default Tk feather.
- **RECHECK reads the source actually in use** (the filtered list) instead of the whole
  pool, which reported `0 keys valid -> 0 addresses` while keys were on screen.
- The extractor label about workers is translated: `5 workers, no rate limit`.

## [3.3.18] — 2026-12-08

### Changed
- **Window titles carry the suite name**: `BTC-Tools - Watch`, `BTC-Tools - Extractor`,
  `BTC-Tools - Crack`, `BTC-Tools - Puzzle`, `BTC-Tools - Scrapper`. The tray icon itself
  is named **BTC-Tools** instead of repeating the tool name.
- The tray menu lists each open tool by its full window title and recognises windows
  again when they are restored.

### Fixed
- **The "view password" dialog is sized to its content** (460x127) and centered, so the
  COPY and CLOSE buttons no longer fall outside the window.
- Removed the "minimized to tray (double-click the icon to restore)" line from the log —
  the icon is single-click now.

## [3.3.15] — 2026-12-08

### Fixed
- **Tray menu labels follow the language and the house style**: `Show`, `Minimize`,
  `Close`, `Exit tray` — first letter only, no all-caps or all-lowercase entries.
- **The "minimize to tray" checkbox sits next to "always on top" in every tool.** In the
  puzzle window the box was packed on the opposite side of the bar and appeared hundreds
  of pixels away; it now follows the same side as the always-on-top control.
- New filter messages ("queries answered", "keys kept under monitoring") are translated
  in English as well, instead of the mixed output that appeared in the log.

## [3.3.12] — 2026-12-08

### Fixed
- **A key with history always has a date.** When no server returned the block header, the
  date is taken from the transaction itself (`transaction.get` returns the block time),
  so a key with movement is never left without a proven date.
- **"No proven date" no longer means a refusal.** A key that has history but whose date
  could not be read stays monitored and is re-evaluated on the next round, instead of
  being moved to the rejected list.
- The block header is now requested from every server on the list, one at a time, the
  same way as the history query.

## [3.3.11] — 2026-12-08

### Changed
- **A query that fails is no longer an answer.** Every address that the first pass could
  not read is asked again, server by server, down the whole server list, until one of
  them replies. Only then is the query considered failed — and even then it is not a
  verdict about the key.

### Fixed
- **Keys were being dropped from the filtered file when the query timed out**, even
  though they had already been verified in earlier runs. A key that no server answered
  for now stays monitored, is kept out of the rejected list, and is re-evaluated on the
  next round.
- Addresses that got no reply at all inside a batch were left out of the result and
  never retried; they are now treated as failures and go through the same retry.

## [3.3.10] — 2026-12-08

### Added
- **Tray icon in every tool**, with one menu for the whole suite: each running tool
  gets its own **Show / Minimize / Close** entries, and the menu lists only the tools
  that are actually open. Tool names are capitalized and the items follow the app
  language.
- **"Minimize to tray" checkbox** in all five windows, placed next to "Always on top",
  in the same position as in BTC WATCH.
- **BTC SCAN is now BTC PUZZLE**, with the same tray treatment as the other tools.

### Changed
- **Extractor lists scroll and follow the output by default**: the result table and the
  file list keep auto-scroll on, it turns off only while you scroll and comes back when
  you reach the end.
- **Keys with history or balance are shown in green** in the extractor result table.
- **History policy counts movement of any date**; the `recent` policy keeps the
  one-year window.
- Worker count and requests-per-worker are chosen in the window, so the speed does not
  depend on a hidden setting.

### Fixed
- **Extractor froze on large `.txt` files** after printing the line count: the batch
  list was rebuilt for every batch (quadratic cost). Files with 130k keys now run at
  the speed of the servers.
- **Minimizing a tool from the tray made it vanish from the menu** and there was no way
  to bring it back; hidden windows of a live process are now listed again.
- **Show no longer resizes or moves the window** — position and size are preserved.
- **Add Keys dialog opened with a light title bar**; it now follows the dark theme.
- Tray dialog and menu items no longer stay in Portuguese when the app runs in English.

## [3.2.87] — 2026-12-07

### Fixed
- **Extractor reads far more keys per second**: the key loop ran one key at a time and
  every worker shared a single 20 req/s bucket, so the worker setting had no effect.
  It now runs a thread pool (one connection per worker), with the rate taken from each
  worker's own limit.
- **One round trip per key**: the address lookups of a key are single request in a single
  request instead of three or four in series, and the block timestamp is only fetched
  when the admission policy needs a date.

### Changed
- The server list falls back to the embedded list instead of a single hard-coded host,
  so each worker talks to a different server.

## [3.2.86] — 2026-12-07

### Added
- **Extractor parallelism controls** in place of the speed button: a free workers field,
  a *safe ceiling* dropdown computed from the machine (cores and free memory) and a
  *req/s per worker* dropdown in steps of 5 (5 to 40, default 20).
- The window shows the product live — `100 x 20 = 2.000 req/s` — and warns when the
  number goes above what the machine or the servers can take.

### Changed
- Each worker talks to a **different Electrum server**, and the app halves that worker's
  rate on the first refusal, recovering slowly afterwards.

## [3.2.83] — 2026-12-07

### Fixed
- **ADD KEYS window** opens complete: the admission test, the days field and the
  `VERIFY AND ADD` button were missing because of a crash during construction.
- The window sizes to its content and is centred, instead of a fixed geometry.
- The window is now covered by the delivery checklist (title, size, theme, dark title
  bar and main button).

## [3.2.81] — 2026-12-07

### Added
- **Notice when a new version is published**, with `DOWNLOAD` and `LATER` — the app keeps
  working while it is open.
- **"Show only for mandatory updates" option** inside the notice: once ticked, it comes
  back only when the version is really required.

## [3.2.79] — 2026-12-07

### Added
- **New version notice**: the app asks the server for the latest published version and
  shows a small, non-blocking window with `DOWNLOAD` and `LATER`.
- **"Show only for mandatory updates" checkbox** inside that notice: once ticked, the
  notice stays away until the license itself requires a newer version.

### Notes
- The version endpoint only carries the notice. Blocking still comes from the license
  minimum version, checked on validation.

## [3.2.77] — 2026-12-07

### Fixed
- **No more "license check expired" while the server is reachable**: when the version
  endpoint does not answer, the guard now revalidates the license over the validation
  endpoint and keeps working.
- **TRY AGAIN button now answers**: it shows `CHECKING...` and, on failure, writes the
  reason on the window instead of doing nothing.
- The tool name travels inside the signed local state, so revalidation knows which tool
  to ask about.

## [3.2.76] — 2026-12-07

### Fixed
- **WHAT'S NEW header always visible**: the notice window carries its own title label
  (`WHAT'S NEW x.y.z`) above the body, instead of an empty line.
- **Release notes generated without markdown**: `###` headings and `**bold**` markers no
  longer leak into the window.
- **Notes in the right language**: the generator was reading a frozen
  `CHANGELOG.en.md`, so the English text could land in the Portuguese slot.

## [3.2.74] — 2026-12-07

### Fixed
- **Extractor and Crack now classify files the same way**: a `.dat`/`.wallet` without a
  Berkeley DB signature is skipped with `skipped (not BDB)` instead of being read as a
  plain text key list. One rule, both tools.

## [3.2.72] — 2026-12-07

### Fixed
- **Dialog windows size to their content** — action buttons are no longer pushed outside
  the frame on long messages.
- **Window titles**: every window carries its own title; the notes window shows
  `WHAT'S NEW x.y.z` instead of a generic caption.
- **Crack: column filter** window fits its buttons (320x470).
- **Extractor: results table** follows the dark theme (the native theme painted the
  field white).
- **Extractor counters** keep accumulating when the scan moves to the next file.

## [3.2.69] — 2026-12-07

### Fixed
- **Extractor counters keep accumulating** when the scan moves to the next file — they
  used to restart at zero, hiding the history total.
- **Window titles**: the notes window now shows `WHAT'S NEW x.y.z` instead of a generic
  caption, and every dialog carries its own title.

## [3.2.68] — 2026-12-07

### Added
- **Extractor: column filters on the results table** — click a header, pick the values,
  the table redraws; the funnel mark shows which column is filtered.
- **Extractor: CSV export** — exports the rows currently visible, with the filters applied.

### Fixed
- **History counter** could stay at zero when a key was accepted from the local cache.

## [3.2.66] — 2026-12-07

### Changed
- **Payment window**: clearer messages when a payment cannot be confirmed yet, and a
  direct link to the support group.

## [3.2.64] — 2026-12-07

### Changed
- **Extractor triage before extraction**: a wallet is skipped when it is flagged fake,
  when several wallets share the same public keys (same template) or when it has no
  history and no balance — no time is spent verifying keys that cannot pay.

## [3.2.63] — 2026-12-07

### Added
- **Card payments (Stripe)**: four plans — 7 days, 30 days, 1 year and lifetime.
- **BTC column filter by condition**: `>`, `>=`, `=`, `<=`, `<` and a range.
- **Language selector on the first run**, English (en-US) preselected.

### Fixed
- **Confirmation action centred below the plan buttons** (it used to break the
  two-column grid), and no prices are shown on the buttons.
- **Notes window fits the screen**: the height cap now follows the monitor.
- **Crack window came out white**: native Windows Treeview theme ignores the field
  colour; switched to the `clam` theme with its own style. Same for scrollbars,
  read-only entries and check buttons.
- **STOP did nothing on CHECK**: it now closes the connections in use and stops the
  running job; the extractor STOP closes the pools and returns the UI.
- **STOP button was disabled during CHECK**: a duplicated widget kept the visible one
  disabled.
- **Disabled window veil**: a block used `attributes("-disabled")`, which turns the
  window pale on Windows.
- **Summary window froze the tool**: the wallet-cluster pass ran on the UI thread.
- **wallet.dat read without `bitcoin-wallet.exe`**: native Berkeley DB reader.

## [3.2.35] — 2026-12-06

### Fixed
- **TRUST column with no provisional result**: each row is drawn once with its final
  verdict (FAKE / REAL / EMPTY), decided from that wallet's own data — it does not
  wait for the scan to finish or for another row.
- **FAKE wallets no longer add BTC** to the total.
- **Dark window title bars**: the DWM attribute is reapplied after the window is
  mapped (before that Windows ignored it and the title came out white).
- **Summary window** opens fully: size comes from its content, not from a saved
  geometry.

### Added
- **SAVE REPORT** in CRACK: CSV at `loot\relatorio_YYYYMMDD_HHMMSS.csv`.
- Main windows **maximised**, no restore.
- Default language **en-US**; PT-BR only when chosen in WATCH.
- Release notes once per version, marked in `%LOCALAPPDATA%\BTCTools\notas.json`
  (changing language does not reopen it).
- Checklist item 20: opens **every** window and fails on size, content, theme and
  title bar (real DWM state).

## [3.2.24] — 2026-12-06

### Added
- **Signed server responses** (HMAC-SHA256): a response without a valid signature
  is ignored, which defeats fake servers, `hosts` redirection and interception.
- **Signed local state** (`lic.dat`) bound to the hardware: detects edited file,
  copied from another machine, expired verification and clock moved forward or
  backward.

### Changed
- With no server reachable the app only unlocks with a recent verification
- Public `GET /v1/versao` reports the published version, the minimum and whether
  the update is mandatory.

## [3.2.21] — 2026-12-06

### Fixed
- **Green row without a password**: exhausting the wordlist in the brute force
  marked the wallet `OPEN` with no password (hashcat exit code 1 was treated as a
  hit). It now only turns `OPEN` with the recovered password, read from the
  potfile line that matches that wallet's hash.
- **Outdated-version warning on exit**: the tool's shutdown went to the server
  without a version and the panel logged `versao_antiga`. Shutdown now reports the
  version, and the server does not compare a version that was not declared.

### Changed
- Windows open centered on first run; position memory applies from the second run.
- Release notes appear once per published version, with that version's CHANGELOG.

## [3.2.17] — 2026-12-06

### Changed
- Column `REAL/FAKE` renamed to **TRUST**.
- **TRUST** now shows `REAL`, `FAKE` or `VAZIA` / `EMPTY`; before it showed
  `REAL` on every row.

### Fixed
- An **encrypted wallet with zero movement** stayed `ENCRYPTED`; it now goes to
  `VAZIA` / `EMPTY` in red. The rule applies to encrypted and passwordless
  wallets alike: zero movement, zero history, empty row.

## [3.2.16] — 2026-12-06

### Added
- **Actions on an opened wallet**: double click shows the password in a
  read-only field with a copy button; context menu with view password, copy
  password, send to extract and export keys; SEND TO EXTRACT button on the bar.

### Fixed
- **REAL/FAKE column** now shows `VAZIA` / `EMPTY` when no key has history.
- **Wrong green**: an encrypted wallet showed as `OPEN` without a password when
  the master key record was not read. `OPEN` in green now requires a recovered
  password or proven history.
- **Password on the row**: after cracking, the row shows `OPEN / PASS:<password>`.

## [3.2.14] — 2026-12-06

### Added
- **TOKENLIST**: builds candidates from the likely password (case, leet, years,
  symbols, separators and Portuguese words). It runs **before** the wordlist;
  the wordlist stays the main source.
- **EXPORT KEYS**: decrypts and exports the keys of the wallet whose password was
  found, with address and private key, to a file in the state folder.
- **Mold classification**: wallets sharing most addresses are marked as forged;
  those with no history on any key are marked empty (`VAZIA` / `EMPTY`).

### Fixed
- **CPU cracking**: the public/encrypted key pair was matched in the wrong order,
  so no password was ever accepted. The encrypted key is now read from the record
  that precedes the pubkey.
- **Per-row status**: `OPEN` (green) only with history or a recovered password;
  `VAZIA` and `FAKE` in red; `ENCRYPTED` in yellow.

### Security
- Wordlist and tokenlist are treated as data: size, NUL bytes, executable header
  and line length are validated before use.

## [3.2.8] — 2026-12-06

### Added
- **CRACK: per-row status** — `OPEN` (green: no password or password already found),
  `ENCRYPTED` (yellow: encrypted, password pending), `NO HASH` and `NO BDB` (red).
  The row turns `OPEN` the moment the password is recovered.
- **CRACK: `PASS/SALT` column** — `YES/YES` (with salt), `YES/NO` (no salt),
  `YES/-` (unknown salt), `NO/-`, `-/-`.
- **CRACK: `PASTA` column** with the wallet directory.
- **CRACK: progress bar** between the buttons and the list — stage, `tested / total`
  and `passwords/s`, in the theme colour, same as the extractor.
- **CRACK: GPU/CPU engine** — GPU uses the card; CPU lets you pick 1 to 16 threads.
  A wallet without salt switches to CPU automatically.
- **CRACK: batch selection** — checking rows (☐/☑) cracks them one after another;
  selecting a row checks it.
- **`wordlist.txt` next to the executable** (67,830 passwords, plain text). The
  customer can replace the file or point to another one with the **WORDLIST** button.

### Fixed
- **Modern wallet read as legacy**: the `mkey` record is now parsed in full
  (encrypted key, salt, method and iterations). Previously the salt came out empty
  and the wallet showed as "cannot be cracked".
- **Recursive scan** on CHECK: it now walks every subfolder of the chosen path.
- **STOP** really interrupts the crack, including on the GPU engine.
- **Version** is no longer a hardcoded constant: each build increments it and the
  app reads the `VERSION` file.
### Security
- The wordlist is treated as **data**: size, NUL bytes, executable header and line
  length are validated before use; nothing from the file becomes a command.

## [3.2.0]

### Changed
- **`loot/` left the exe folder**: log, in-use server cache and engine state live in
  `%LOCALAPPDATA%\BTCTools\loot` (writable from a read-only folder). The first run
  copies the old files once.

### Fixed
- WATCH no longer re-checks rejected keys: the list lives in `chaves_rejeitadas.json`,
  read before any network query; add-keys writes to it too.
- WATCH: a key without a proven date never enters the monitor (ACCEPTED/REJECTED/FAILED).
- Extractor: history query progress every 500 addresses, labelled.
- Watch log translations audited (0 Portuguese lines left).
### Added
- CRACK: clicking an encrypted wallet row selects the target; CRACK uses only that one.
- WATCH: RECHECK button (on screen) and EXPORT KEYS (WIF+address backup).
## [3.1.50] — 2026-12-05

### Added
- WATCH: ACCEPTED in green on hot load, with last-move date and days.
- WATCH: "hot" admission policy — switching the radio applies on the next scan while running.
- EXTRACTOR: radios ordered recent history (default) → with history → with balance.
- Progress bar in the theme colour (orange/gold) in extractor and scan.

### Fixed
- Watch translations: `hot: filter … (N removed)`, `file changed: … -> hot load`, `received … ACCEPTED/REJECTED`.

## [3.1.49] — 2026-12-05

### Fixed
- "start with Windows" came checked because of an orphan entry pointing to python/venv; now it starts
  unchecked and only counts when it points to the current exe.
- When checked, it creates `BTC Tools.lnk` in the Startup folder (visible in Settings) via PowerShell.
- "minimize to tray" is the only option checked by default.

## [3.1.48] — 2026-12-05

### Fixed
- EXTRACTOR: the event queue mixed 2- and 4-item tuples and killed the window update
  (frozen bar, stalled table). Both formats are accepted now.
- Progress also for invalid keys.
- Duplicates counted by private key: `keys2.txt` 11,430 lines → 2,970 real keys.
- CRACK: REAL/FAKE without `bitcoin-wallet.exe` (native Berkeley DB reading).

### Added
- ABOUT queries the server on every click (days left or lifetime).
- "always on top" unchecked by default in every tool.

## [3.1.47] — 2026-12-05

### Added
### Fixed
- CRACK marked everything FAKE when `bitcoin-wallet.exe` was missing.
- EXTRACTOR read only 6 text files (13k keys); now it reads every readable file (55 files,
  107k keys) and understands pywallet JSON dumps.
- Scan layout split into two rows (it overflowed the width in EN).

## [3.1.46] — 2026-12-04

### Added
- BTC SCAN aligned with the other tools (icon, dark bar, i18n, translated log, window memory).
- Position memory in EVERY window, dialogs included.
- Activation screen centred and translated.

## [3.1.45] — 2026-12-04

### Fixed
- Watch log fully translated in EN-US (122 messages, indentation preserved).

## [3.1.44] — 2026-12-04

### Changed

- `loot/` left the exe folder: log, in-use server cache and engine state now live
  in `%LOCALAPPDATA%\BTCTools\loot` (writable even from a read-only folder).
  The first run copies the old files once.

### Added
- **Window memory in every tool** (watch, crack, extract and the range scanner): stores
  geometry **and** maximized state in `dados/janela.json`. Closing maximized reopens
  maximized; maximizing at any moment persists right away (no need to close with X);
  restoring returns to the last normal position.

## [3.1.43] — 2026-12-02

### Added
- **SERVERS card** in BTC WATCH, before the keys card: `active/total` from the
  discovery cycle.

### Changed
- BTC CRACK: **CHECK** button (was TRIAGE); row colors with **FAKE red** taking
  priority over any other state; `with history` green, `with balance` gold;
  `mkey` and `read only` red.
- BTC EXTRACT: the folder button became **OPEN OUTPUT** and a real **EXIT** was added.
- Crack legend and log lines translated in EN-US (MOV/REAL-FAKE/PASS legend, file count,
  `skipped (not BDB)`).

## [3.1.42] — 2026-12-02

### Fixed
- **Server discovery returning only 1 result**: both remote third-party lists now
  answer 404 and only the fixed seeds were left. The app now loads an **embedded
  base list** (hundreds of servers) and uses the network only to add new peers.

### Added
- `forks/atualizar_servidores.py`: rebuilds the embedded list from the third-party
  source (1209k), the project's curated list and the servers used by previous
  builds. Runs before every packaging step.

## [3.1.41] — 2026-12-02

### Fixed
- **BTC WATCH log in EN-US**: the panel now translates engine messages with a
  glossary, covering lines with values in the middle — file read, filter, cache,
  discovery, key/address counts, verification, stored records and rejections.
  In pt-BR nothing changes.

## [3.1.40] — 2026-12-02

### Added
- **Progress bar** in BTC EXTRACT, discreet, right below the status log.
- **SPEED** on its own row in BTC EXTRACT and BTC CRACK (it used to fall outside
  the visible area in the action bar), with the level translated in EN-US.

### Fixed
- BTC WATCH log in EN-US: discovery, worker and verification lines
  (`discovery: 791 OK / 16 failed in 79s`, `worker at …`, `checked … -> REJECTED`).
- Extractor texts in EN-US: `Directory`, `key i/total`, `STORED`,
  `has history / no history`, `new`, message about key outside the curve.
- BTC CRACK log translated: `done: N wallet(s), N key(s), N skipped`.
- BTC WATCH: destination/fee/connection line uses a single font and size.

## [3.1.37] — 2026-12-02

### Added
- **Per-column filters in BTC CRACK** (Excel style): click a header, pick values
  with check boxes or type a free term. Filters combine across columns and the
  header shows `▼` while a filter is active.
- **FILE button** in BTC CRACK: checks one `wallet.dat` without scanning a folder.
- **REAL/FAKE column**: authenticity thermometer before the status, with seven
  local checks (Berkeley DB, versions, mkey, secp256k1 pubkeys, hdchain,
  bestblock, orderposnext). A critical failure marks `FAKE` with the reason.
- **PASS column**: `YES` password protected, `NO` plain wallet, `?` unreadable.
- **SPEED** in BTC CRACK and BTC EXTRACT: SLOW / NORMAL / FAST, persisted and
  applied on the next run.

### Changed
- `C/HIST` → `MOV`; `VERDICT` → `STATUS`; numeric columns centered.
- BTC CRACK: wallet verification now queries over several connections at once.
  Measured: 17 → 41 → 80 addresses/s (SLOW/NORMAL/FAST).
- BTC EXTRACT: key verification 4.9 → 20.7 keys/s in NORMAL mode.

### Fixed
- EN-US logs: `verificando`/`checking`, `valid`/`with_hist`/`with_balance`/`stored`
  and BTC CRACK statuses (`WITH BALANCE`, `with history`, `empty`, `no address`,
  `no mkey`, `not BDB`, `read only`).

## [3.1.33] — 2026-12-01

### Fixed
- **Keys already under monitoring skipped verification.** Only keys added in that
  moment were checked; the ones already in the file were merely watched. The app
  now checks the file once per run, a few seconds after startup
  (`N chave(s) monitorada(s): conferindo uma vez`).
- **Local sync state blocked resends.** A stale local mark made the app treat an
  item as already sent even when the server had no record. The mark is no longer
  consulted; the server deduplicates on its own and reports how many records it
  stored.
- **`AttributeError` on startup.** A new method was declared in the wrong class
  of the UI file: it compiled, passed pyflakes, and crashed the app in
  `__init__` (`'_tkinter.tkapp' object has no attribute ...`). The method was
  moved to the class that calls it and verified through the AST.

### Tooling
- **Checklist, item 12 (UI opens)**: now reads the executable's `stderr` and
  fails on any `Traceback`, and also fails when the process exits by itself.
  It used to count system windows, so a window from another program returned
  `ok` while the app crashed during startup.
- **Publishing**: `gh release create` on an existing tag does not replace the
  published asset. The release is deleted and recreated, ensuring the binary in
  the wild is the one that passed the checklist.

## [3.1.26] — 2026-12-01

### Added
- **SCAN button** in the BTC WATCH bar: opens the range scanner inside the same
  executable (`--varre` mode), no extra file and no separate exe.
- Scanner engine and screen go into the **encrypted blob** like any module.

### Fixed
- **BTC EXTRACT clipped its policy control**: the window was 840 px while the
  content needed 859, cutting "com histórico". It now sizes to content (875x732).
- **Policy as radio buttons** instead of the `OptionMenu` (Tk's own font/height):
  `Segoe UI 9`, background `#161b22`, text `#c9d1d9`, lowercase labels.
- The scanner writes `hits_varredura.txt` and `estado_varredura.json` **next to
  the exe** — before they landed in the bundle temp folder and vanished on close.

### Added (verification)
- **Visual checklist** (`forks/verificar_visual.py`): opens each window and
  checks element by element (visible, inside the area, palette colour) + PNG.

## [3.1.25] — 2026-12-01

### Fixed
- **BTC EXTRACT was clipping the policy control**: the window was 840 px wide
  while the content needed 859, cutting the "com histórico" label. It now sizes
  to its content (875x732) with a matching minimum.
- **Policy as radio buttons**: it was an `OptionMenu` (Tk's own font and height,
  off-standard). Now three radios in the BTC WATCH style — `Segoe UI 9`,
  background `#161b22`, text `#c9d1d9`, lowercase labels.

### Added
- **Visual checklist** (`forks/verificar_visual.py`): opens every window for
  real and checks **element by element** — visible, inside the area, palette
  colour — saving a PNG of each. Today: 5 windows, 24 ok, 0 failures.

## [3.1.24] — 2026-12-01

### Added
- **CHECK KEY** in BTC EXTRACT: paste a WIF, 64-char hex or address and get the
  **full dossier** — hex, compressed and uncompressed WIF, all three addresses
  (P2PKH compressed, P2PKH uncompressed and P2SH-segwit) with balance,
  transaction count and last activity. Queries the Electrum chain (rotating
  pool, 25 req/s) and writes the dossier to `dossie.txt` in the output folder.
- Re-checks a dumped key without scanning anything: the spot verification that
  was missing for "does this key hold money?".

## [3.1.23] — 2026-11-30

### Fixed
- **ABOUT window rebuilt**: the three buttons are now identical (same
  background, text colour and width) and **uppercase**. The footer is reserved
  before the content, so nothing sits against the edge, and the window now sizes
  itself to its content.
- **No white system boxes** in any of the three tools: notices that used
  `messagebox` (extractor and monitor) now open in the dark modal; the network
  switch confirmation got its own themed dialog.
- **No dialog locks the app**: removed `grab_set` from the two dialogs still
  using it (file conflict and network confirmation).
- Colour `#d8a32a` (off-palette) replaced by the standard warning colour.

### Added
- **Appearance checklist** in the delivery verifier (item 13): white system box,
  widget without `bg`/`fg`, off-palette colour and focus-locking dialog. Today:
  21 ok, 0 failures.

## [3.1.22] — 2026-11-30

### Added
- **RELEASE NOTES window** on first launch, with a plain list of what changed. On
  close the app writes `changelog: true` to the config and never opens it again.
- **OPEN TICKET button** in the ABOUT window, pointing to
  `github.com/blackunixteam/BTC-Tool/issues/new/choose`. Label and text in both
  languages (PT-BR / EN-US) according to the selection.

## [3.1.20] — 2026-11-30

### Fixed
- **A key with balance always enters BTC WATCH.** The admission filter now only
  decides about history; any key holding balance is accepted regardless of the
  chosen policy, and the log reports how many entered and the sats total.
- **Removed the “com saldo” / with-balance option** from the admission test: it
  existed to filter what already enters without a filter.
- **`fee` alignment** in BTC WATCH: fixed-width, right-aligned value, so `auto`
  and `12.5` no longer shift the label.
- **BTC EXTRACT policy menu**: width is now measured from the longest label —
  “com histórico” is no longer truncated.

## [3.1.19] — 2026-11-30

### Changed
- Notice title now uses the **same title colour as the other windows** (`#f0b72f`),
  in both Portuguese and English.

## [3.1.18] — 2026-11-30

### Fixed
- **No more white Windows boxes in BTC CRACK.** Validation errors (missing chat,
  missing folder) and the Telegram help fallback used the native `messagebox`,
  which is light and ignores the theme. All of them now open in the same dark
  modal.
- If the modal itself fails, the safety net is a dark window with a themed title
  bar instead of a white system box.

## [3.1.17] — 2026-11-30

### Fixed
- **White title bar on the notice window**: `DwmSetWindowAttribute` was applied
  before the window became visible and Windows ignored it. The window is now
  deiconified, the attribute applied and repeated 300 ms later; if DWM refuses,
  it retries after 200 ms.
- `transient()` was **hiding the notice** (state `withdrawn`): the window is
  reshown at the end of setup.

## [3.1.16] — 2026-11-30

### Changed
- The notice window now **sizes itself to its content** — the whole help text and
  the CLOSE button fit, with no scrollbar.
- Scrolling only appears when the content is taller than the screen (last resort).

## [3.1.15] — 2026-11-30

### Fixed
- **The Telegram help (?) window flashed and vanished**, and BTC CRACK then hung
  until it was killed from Task Manager. Two causes: the modal was taller than
  the screen while the button bar was drawn last, ending up outside the visible
  area; and `grab_set` locked focus into a dialog with no reachable close button.
- The modal now has a **scrollable area** and the button bar is reserved at the
  bottom before the content, so FECHAR / CLOSE is always visible. `Esc` closes it
  too.
- Removed `grab_set`: the app no longer gets stuck behind the notice.
- Modal failures now write the traceback to the log instead of vanishing silently.

## [3.1.14] — 2026-11-30

### Added
- **CRACK PASSWORD button** in BTC CRACK. The triage used to identify an
  encrypted wallet and stop there; it now keeps the hash in **hashcat mode 11300**
  format and the button feeds it to hashcat with the chosen wordlist, with
  `--status` in the log. Without hashcat installed the app prints the exact
  command.
- Hashes are written to `loot\hashes_wallet.txt`, with `hashcat.pot` alongside.

### Fixed
- **Window icon**: `iconphoto` was applied before the window was mapped and
  Windows replaced it with the default icon on first paint. It is now reapplied
  350 ms later.
- The delivery checklist now validates the **exe icon colour** (logo orange)
  instead of only the existence of the resource — the gap that let a wrong icon
  through.

## [3.1.13] — 2026-11-30

### Changed
- **The Telegram session now lives next to the executable.** The app no longer
  depends on a fixed folder (`D:\Tools\tg-files`): the `sessao.session` file
  inside the `BTC-Watch.exe` folder is enough. The field accepts an absolute
  path, a bare file name (resolved against the exe folder) or stays empty to use
  that default.
- **The `.env` file is also read from the executable folder** to prefill API ID
  and API HASH.
- The help text (**?** button) now explains that the session proves the login,
  that it must be copied next to the exe and that the field accepts an absolute
  path or just the file name.

### Fixed
- A relative path typed in the field was resolved against the **working
  directory**, which changes depending on the shortcut used to launch the app.
  It now always resolves against the executable folder.

## [3.1.12] — 2026-11-30

### Changed
- **Simpler Telegram**: the topic field is now collapsed behind the **+ fórum**
  link — a regular channel downloads everything with only the chat filled in.
  Previously, typing the "Files" tab name there produced an error and nothing
  was downloaded.
- **EXT field** next to the destination: `dat` by default (only what the triage
  uses), accepts a list (`dat,txt`) and empty means everything. It turns a
  channel with 51 files / 6.43 GB into 2 files when only `.dat` matters.
- API ID and API HASH are **prefilled from the tg-files `.env`** when the config
  is empty; the session points to `sessao.session` automatically.
- A **?** button next to the credentials explains, step by step, where to get
  `api_id`/`api_hash` (my.telegram.org) and what the session file is.

### Fixed
- **Two simultaneous runs** locked the session (`database is locked`) with no
  message. The second run is now refused with a clear warning.
- Telegram errors translated: `ChannelPrivateError` and `FloodWait` become
  "Telegram refused the search right now, wait 1–2 minutes".
- **In-app notice modal** returned without waiting to be closed (missing
  `wait_window`), so the help window vanished behind the main one.

## [3.1.11] — 2026-11-29

### Changed
- The renewal window is now split by language: one **como renovar (português)**
  block and one **how to renew (english)** block, each with its own steps —
  previously both languages were mixed in the same line.
- The full key is shown in the notice, together with the expiry date.

### Added
- The **RENEW ON TELEGRAM** button carries the key in the link
  and opens the menu with it already selected — no typing needed.
- **COPIAR CHAVE / COPY KEY** button for Telegram Web users.
- Instructions in the notice itself: on Telegram Web, send `/start` with the key.

## [3.1.10] — 2026-11-29

### Fixed
- **The version sent to the server came from `config.json`.** Without that file
  the app reported `1.0.0`, the server treated it as an old client and replied
  with plain text instead of the modal — resulting in an unstyled notice, no
  icon and, in some cases, a running process with no window. The version now
  comes from the executable's own constant.
- **All notices share one window**: outdated version, expired, revoked, invalid
  key and machine limit use the same dark modal, with the app icon and the
  masked key.
- **The window measures its own content** instead of a fixed height — the plan
  list used to be cut off.
- The process now exits properly after the notice.

### Added
- **Renewal window** with step-by-step instructions, a plan table
  (7 / 30 / 365 days and lifetime) and a **RENEW ON TELEGRAM** button that opens
  the sales bot.

## [3.1.5] — 2026-11-29

### Added
- **Outdated version** warning in a **bilingual modal window**, showing the
  installed version, the required minimum and a button that opens the download
  page.
- Clients older than this version receive the same message as text during
  validation, so the warning is readable even without the modal.
- **Language menu** (`PT-BR` / `EN-US`) on the main screen. The choice is stored in
  the active network profile and applies to BTC WATCH, BTC EXTRACT and BTC CRACK,
  which now open already translated.
- **Network selector** `NETWORK: MAINNET` / `NETWORK: TESTNET`. Each network has its
  own configuration file (`config_mainnet.json`, `config_testnet.json`) and separate
  key files; switching networks neither mixes them nor loses the configured
  destination.
- **Destination address change inside the app**, validated against the active
  network: a malformed address or one from another network is refused before saving.
- **Key network check on import**: a testnet WIF is refused on mainnet and a mainnet
  WIF is refused on testnet, with the reason in the report.
- **Admission test "no filter — clean key"**: accepts a valid key without querying
  history or balance.
- **Wallet diagnostics** in BTC CRACK (DIAGNOSE button) and BTC EXTRACT: classifies a
  `wallet.dat` as real, suspicious or fake by comparing pubkey and privkey record by
  record and counting valid and invalid entries.
- **Consistent connection status**: with no key loaded the indicator stays neutral
  instead of showing an error.

### Fixed
- Counters, admission legends, extractor and crack columns and buttons remained in
  Portuguese in English mode; escaped accents bypassed translation.
- Extractor and crack could not find the configuration when running as an executable
  and stayed in Portuguese.
- Close window and ABOUT window were not translated.
- Phase label stayed stuck at "zero keys" after loading keys.
- Accepted keys were written to the wrong network file when the active network was
  testnet, leaving the counter at zero.
- Mainnet server discovery was triggered in testnet mode.

### Changed
- All admission labels lowercased in both languages.
- Activity counter font unified; export selector width increased so "with history"
  is not truncated.

## [2.4.3] — 2026-11-29

### Added
- **Close prompt**: `MINIMIZE` (monitoring continues in the tray) or `CLOSE`
  (monitoring stops). The red warning appears only when a key is loaded.
- **Immediate key reload** when adding keys, without waiting for a check cycle.
- **Live phase counter**, refreshed every second.
### Fixed
- **+ LOAD KEYS** window opened with a light title bar.
- **with history** checkbox in the extractor was truncated on the selector line.
- Added keys did not show up immediately in the monitored address list.

### Changed
- Version removed from window titles; the information moved to the ABOUT tab.

## [2.0.0] — 2026-11-29

### Changed
- **One executable, three modes**: BTC WATCH (default), BTC EXTRACT and BTC CRACK,
  through the main screen buttons or the `--extract` and `--crack` parameters.
