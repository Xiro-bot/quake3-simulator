# Quake 3 / Defrag library — layout, manifest, recipes

(Moved from Claude's global memory on 2026-10-18; this file is the skill's knowledge base. Add to it as conventions and recipes are learned.)

## Library root

`~/q3-defrag-library/` is the canonical pk3 collection. 935 pk3s in `_master/` (manifest 935 rows) as of 2026-12-14 (r7-brigi added 2026-12-14, Rust7 2011-07-23, all/run, classics — single bsp; r7-brick (2011-04) exists, not installed; full r7-pornstar series added 2026-12-14 — r7-pornstar, 2, 3 (4 is 404), Rust7 2008-04 → 2009-11, all/run, classics, one bsp each, no packs; Chiro typed "r7-pornstarXX" = the whole series; q3wcp8 added 2026-12-11 → pack `q3wpak0.pk3` (24 MB) = q3wcp1–8 + q3wxs1, Threewave CTF 2001-02-23, all/**fastcaps**, classics — filed like run maps, gametype column `fastcaps`, per the map-lzctf1v2 precedent; q3wcp9–24 + 0/3p/17v exist, not installed — probe each for its pack; Killua-Fukki added 2026-12-10, Killua' 2008-06-23, all/run, classics — single bsp, `Killua-Fukki.pk3` capitalised real filename; ~25 killua-* in the catalog, installed: Akuma, Pornstar, Fukki (+ pornstar-killua); r7-spoocter added 2026-12-10, Rust7 2010-11-19, all/run, classics — single bsp; Chiro typed "r7-spookter" (404), k→c; kool_b21 added 2026-12-10, Kool-Aid 2021-01-31, all/run, modern — single bsp; Chiro typed "cool_b21", c→k; kool_haster03 added 2026-12-01, Kool-Aid 2023-03-06, all/run, modern — single bsp; Chiro typed "kool_aster03" (404), the series is kool_haster01–04, only 03 installed; TOILET + kool_short3 added 2026-11-30, both single bsp, all/run, modern: `TOILET.pk3` capitalised real filename, cid 2026-11-20, cache miss (newer than .dfr_index.json), metadata off the map page; kool_short3 Kool-Aid 2020-01-02, kool_short1/2 exist, not installed; nxo-color added 2026-11-27, N!xxo 2009-01-19, all/run, classics — single bsp; ~20 nxo-* in the catalog, installed: lavarun, color; ilowa-strafe3 added 2026-11-26, Ilowa 2008-05-06, all/run, pads (strafe regex) — single bsp; ~18 ilowa-* in the catalog, only -strafe3 installed; full sdc-uk series added 2026-11-26 — 25 pk3s, one bsp each, no packs, all/run, all modern (2015 + 2022-23); Chiro typed "sdc-uk_XX" = the whole series; `SDC-UK_24.pk3` capitalised real filename; 09, 17–20, 28, 29 are 404; the older sdc01–sdc50-10 series (2002-08) is a separate set, not installed; rdk-20 added 2026-11-12, eLeMeNt 2016-04-20, all/run, modern — single bsp; ~90 rdk-* in the catalog (rdk-1..28 + variants, castle/lith/waterfall series), only rdk-20 installed; hunterun-19 added 2026-11-11, hunt3r! 2013-01-13, all/run, classics — single bsp; hunterun-01..21 exist, only -19 installed; lovet-tyaz added 2026-11-09, lovet<--ater 2009-07-01, all/run, classics — single bsp; pneumo-speed series added 2026-11-08, all 7 the catalog holds — speed5/7/8/8sv/11 (2012, classics), speed12 + speed12_slick (2015, modern); 5, 12, 12_slick **cpm-only**, the rest all; single bsp each; `Pneumo-Speed11.pk3` capitalised real filename; Chiro typed "pneuno-speedi" — no speed1/2/3/4/6/9/10 exist (404); kool_1000 added 2026-11-07, Kool-Aid 2020-11-25, all/run, modern — single bsp; Chiro typed "k00l-1000" then "kool-1000", the catalog name has an underscore (kool-1000 is 404); nightstrafe added 2026-11-06 → pack `nights.pk3` = nightstrafe + nightslick, procbak 2026-01-09, all/run, modern; awcup added 2026-11-06, Biotrix 2020-08-02, all/run, modern — single bsp; awcup_rl (2020-11-15, separate pk3) exists, not installed; nood-burn added 2026-11-02, noodles 2018-03-25, all/run, modern — single bsp; ~48 nood-* in the catalog, installed: aDr, mu-cki, xpc32, charon, burn; hangtime3-3 added 2026-11-01, NaturalSpringWater 2023-09-22, all/run, modern — single bsp, NOT a pack despite hangtime3-1..6 sharing a date; Chiro typed "hangtime303"; hangtime series = -df, 1-1..1-6, 2-1..2-6, 2-df, 3-1..3-6, 3-df — installed: 3-df, 3-3; cruton4 added 2026-10-30, stammer 2014-05-01, all/run, classics; cruton series = cruton, 2–6, each with -icy and -rox variants (+ cruton6-vq3), 19 maps — installed: cruton2, cruton4; kabcorp-1hour added 2026-10-30, <KABCORP> 2014-07-09, **cpm-only**/run, classics; kabcorp-2houres (cpm, 2014-04-20) exists, not installed; r7-lex added 2026-10-29, Rust7 2022-09-30, all/run, modern — single bsp, not a pack; inder-bless added 2026-10-29, INDER 2013-06-15, all/run, classics; inder-bless2–4 (Dec 2014) exist, not installed; sharkrun-nc added 2026-10-29, Sharky 2008-02-02, **cpm-only**/run, classics — single bsp; sharkrun-nc2 / 001 / ebonics-rox (cpm) and -viral / -minions (all) exist, not installed; dfwc04-3 added 2026-10-29, BardoK & CMC|DS_Bl!cc3R 2007-03-18, all/run, dfwc + classics — single bsp; dfwc04-1..8 exist, only -3 installed; hgb-nye5 added 2026-10-29, halvorgb 2025-12-30, all/run, modern — single bsp; nye, nye2–4 exist, not installed; poon-tech added 2026-10-28, p00nie 2020-02-19, all/run, modern — single bsp; 13 poon-* in the catalog, installed: tech, wood, fragmentary; kool_drk1 + kool_drk2 added 2026-10-27, Kool-Aid 2019-07, all/run, modern — the whole series, drk3–12 all 404; FRcup05 + vp-100-slick + just_pads added 2026-10-27, all single bsp, all/run: `FRcup05.pk3` capitalised real filename, Chronos 2008-01-28, classics — frcup01–43 exist, only 05 + 21 installed; vp-100-slick very-potent 2025-05-11, modern — Chiro typed "wp-100-slick", wp→vp; just_pads effect 2014-02-25, pads (filename regex); hgb-mint added 2026-10-27, halvorgb 2021-03-26, all/run, modern — single bsp; ~110 other hgb-* maps in the catalog, only hgb-shitmap4 installed; nxo-lavarun added 2026-10-26, N!xxo 2008-12-29, all/run, classics — single bsp; full xdwc series added 2026-10-24 — 12 pk3s, one bsp each, no packs: xdwc14-1/-2 cpm/classics 2014-12-21; xdwc2024-1/-1-hasteless/-3/-3-og/-4-half1 and xdwc2025-1-q3/-1-q3-slick/-3/-3-turbo/-4 all/modern, Kool-Aid / very-potent / jhheight; `xdwc` is not `dfwc`, so not in dfwc/; guessed gaps 2024-2, 2024-4-half2, 2025-1, 2025-2, 2026-1 all 404 on defrag.racing; zeel-voltex added 2026-10-23, ZeeL 2016-07-04, all/run, modern — single bsp; `zeel-voltex_300slick` is a separate catalog map, not installed; r7-smally1 added 2026-10-11 → pack `r7-smallypack.pk3` = smally1–7, Rust7 2013-03-25, all/run, classics; mistes-shihen added 2026-10-11 → pack `mistes-quickmaps01.pk3` = shihen + evaquated, Yony! 2014-05-19, vq3/run, classics; lucy-g added 2026-10-04, lucY. 2026-09-26, all/run, modern — cache miss, newer than .dfr_index.json; pento added 2026-09-30, author pento 2010-05-24, all/run, classics — Chiro typed "bento", fuzzy match on the index found it; pento2/pento4 exist, not installed; Totempaal.pk3 added 2026-09-29 — capitalised real filename, catalog name totempaal, Unknown 2020-04-18, all/run, modern; effect-gnivar added 2026-09-28, effect 2015-02-22, all/run, modern; kool_trigger added 2026-09-23, Kool-Aid 2021-01-17, all/run, modern; inder-ghost added 2026-09-23, inder 2014-02-01, all/run, classics; pipesarecool added 2026-09-22, Jagof Mathis 2013, all/run, standalone; (kool_mini1–8 added 2026-09-10, all standalone, physics=all/run, Kool-Aid 2019–2023, cats all,modern,cpm,vq3).

## Directory layout

- `_master/` — canonical pk3 pool. Real files live here; everything else is symlinks.
- `_mod/` — defrag mod runtime files (`zz-defrag_*.pk3`: mapscripts, shaders, media 190/191, testmaps, vm).
- `active/CURRENT` — one-line text file naming the currently active category (e.g. `all`).
- `all/`, `cpm/`, `vq3/`, `classics/`, `modern/`, `dfwc/`, `pads/` — category dirs, populated with symlinks back into `_master/`.
- `manifest.tsv` — index of every pk3 (see schema below).

## manifest.tsv schema

Tab-separated, header row present. Columns:
1. `pk3` — filename in `_master/`
2. `categories` — comma-separated subset of `all,classics,modern,cpm,vq3,pads,dfwc`
3. `physics` — `vq3` | `cpm` | `all` | `?`
4. `gametype` — `run` | `?`
5. `date` — release date `YYYY-MM-DD` or `?`

## defrag-set script

`~/q3-defrag-library/defrag-set <category>` (executable bash).
- Valid categories: `all pads vq3 cpm classics modern dfwc`
- Re-symlinks the chosen category dir into `$HOME/Library/Application Support/Quake3/defrag/`
- Updates `active/CURRENT` to the new category
- No-arg invocation prints usage + per-category map counts + current active

## Q3 install on macOS

Q3 reads maps from: `$HOME/Library/Application Support/Quake3/defrag/`
The defrag-set script is the supported way to change which set is loaded — do NOT hand-edit that dir.

## Map sources

- **FIRST STEP for any map request: look the name up in `.dfr_index.json` (see below) before touching the network.** The cache resolves the real filename and metadata in one shot. Chiro often gives stylized/leetspeak titles (e.g. `k00l_3amig0s`) — the actual pk3 is the plain catalog name (`kool_3amigos`, author Kool-Aid). Probe defrag.racing to confirm 302 vs 404 if the index name and the requested name differ.
- **Working:** `https://defrag.racing/maps/download/<name>` → 302 redirect to `https://dl.defrag.racing/downloads/maps/<name>.pk3`. Use this for single-map downloads.
- **Blocked — do NOT retry, ever:** `ws.q3df.org`, `q3df.org`, `dl.q3df.org`, `cs.ws.q3df.org` all sit behind Cloudflare JS challenge ("Just a moment..." / 403). WebFetch and plain curl (any User-Agent) cannot pass it. The 403 body is ~5.6KB regardless of spelling, so it can't even confirm existence. Don't waste cycles probing q3df hosts — go straight to the index + defrag.racing.
- **`q3defrag.org/files/`** has engine builds (`defrag/defrag_1.91.*.zip`, `dfengine/`) but no map directory.

## Bulk catalog access (defrag.racing)

**Cached:** `~/q3-defrag-library/.dfr_index.json` — 15,369 maps, ~2.8MB, keyed by lowercased map name. Each entry has `name, physics, gametype, date, author, weapons, items, functions`. Use this first; only re-fetch if a queried map is missing or the cache is stale.

Site is Inertia.js (Laravel). Initial page HTML embeds an `<div data-page="...">` JSON blob with a `version` hash. To enumerate the catalog without the SPA:

```
curl -sL "https://defrag.racing/maps?page=N" \
  -H "X-Inertia: true" \
  -H "X-Inertia-Version: <hash>" \
  -H "X-Inertia-Partial-Data: maps" \
  -H "X-Inertia-Partial-Component: Maps"
```

Returns JSON: `props.maps.data[]` with `name, physics (vq3|cpm|all), gametype (run|freestyle|...), date_added, author, weapons, items, functions`. 16 maps/page, ~961 pages total (~15K maps, ~7.7MB). Parallel-fetchable, ~1min for the full catalog.

**Caveat:** `?sort=` and `?search=` URL params are accepted but cosmetic — backend always returns `date_added DESC`. No popularity sort is exposed; classify by date or build heuristics.

## Categorization conventions

- **`physics=all` → both `vq3/` AND `cpm/`** (the map works under both physics modes)
- **Pads/trainers detected by filename regex:** `(pad|strafe|training|torture|noob|jumppad|cj|st-)`. Matching pk3s go to `pads/` instead of `classics/modern/`. Run maps with no pad signal split into `classics/` (date < 2015) vs `modern/` (≥ 2015).
- **`dfwc`** category is substring-based: any pk3 with `dfwc` in the name (covers `dfwc03-1`, `dfwc2016-round_*`, `dfwc2017-6`, `training_for_dfwc*`).
- **`zz-*.pk3`** = defrag mod runtime, NOT maps. They live in `_mod/` and are unconditionally re-symlinked into the active `defrag/` folder by `defrag-set`.

## Adding a new map (recipe)

1. Probe `https://defrag.racing/maps/download/<name>` — expect `302`. If `404`, the name is wrong; ask Chiro for clarification before guessing alternates.
2. Download into `~/q3-defrag-library/_master/<name>.pk3`.
3. Look up metadata in `.dfr_index.json` (key = lowercase name) → physics, gametype, date. If missing (cache predates the map's release), GET `https://defrag.racing/maps/<name>`, extract `data-page="..."` from HTML, html-unescape, JSON-parse — fields live at `props.map.{physics,gametype,date_added,author}`.
4. Apply categorization conventions (above) to compute target dirs. Always include `all`.
5. `ln -sf "../_master/<name>.pk3"` into each chosen category dir.
6. Append a row to `manifest.tsv`: `pk3 \t categories \t physics \t gametype \t date`.
7. If the currently-active category (per `active/CURRENT`) is one of the new map's categories, run `defrag-set "$current"` to refresh symlinks in `defrag/`.

## Pack pk3s (one file, many maps) — learned 2026-05-27/28

Some catalog entries are individual logical maps but the actual download is a **single pack pk3** containing the whole series. Known cases: `dmp02_*` → `dmp02_werre.pk3` (all dmp02 maps), `r7-italy1..5` → `r7-italy.pk3` (all 5 italy maps, 18 MB), `kakawki0001..0030` → `zavod_kakawek1/2/3.pk3` (10 maps each; note the kakawki→kakawek spelling shift — grep `_master` for the redirect-target basename, not the catalog name, before downloading); `dkr-long.pk3` → dkr-long + 5 weapon variants (`-bfg/-lightning/-plasma/-rocket/-slide`) in one pk3 despite the 302 target matching the catalog name — the redirect probe alone can't rule out a pack, always check the bsp list; `bms00NN` → `bms_pack1..10.pk3` (full series bms0001–bms0070 installed 2026-08-25, all physics=all/run; packs 1–4 hold 10 maps, packs 5–10 hold 5; author "Unknown", releases ongoing weekly through 2026-08-25 — bms0071+/pack11 may appear, probe the 302); `lovet-arcaon-{strafe,rocket,slick}` → `lovet-arcaon.pk3` (3 variants, lovet<--ater 2009-08-23, physics=all/run — the `-strafe` member is a run map, categorized classics not pads); `kool_speed` series (added 2026-07-22): `1..5_rl` → `kool_speed12345_rl.pk3`, `1..3_slick` → `kool_speed_slick.pk3`, `4..6_slick` → `kool_speed_slick2.pk3`, `7/_rl/_slick` → `kool_speed7.pk3`; base 1–6, 123-combos and 6_rl are standalone (14 pk3s total, all physics=all/run); `xsc2026-round1..5` → `xsc2026.pk3` (all 5 rounds, 55 MB, Kool-Aid 2026-04-11, physics=all/run; added 2026-07-29); `kool_quickgrass2..14_slick` → `kool_quickgrass_slick.pk3` (13 slick variants in one 25 MB pk3, dated 2023-03-06; but `kool_quickgrass1_slick` is standalone and `kool_quickgrass15_slick` ships inside `kool_quickgrass15.pk3` — the series' slick variants are split across three pk3s, so probe every member; `kool_quickgrass16_slick` does not exist, 404; `koolgrass_slick` is a separate map, not part of the series; full series 1–16 + slicks = 19 pk3s installed 2026-09-03, all physics=all/run, 2019-04→2025-11); `r7-smally1..7` → `r7-smallypack.pk3` (added 2026-10-11; Rust7's r7-* series are often packs — probe first); `mistes-shihen`/`mistes-evaquated` → `mistes-quickmaps01.pk3` (added 2026-10-11; other mistes-* not checked for packs); `nightstrafe`/`nightslick` → `nights.pk3` (added 2026-11-06, procbak 2026-01-09); `q3wcp1..8` + `q3wxs1` → `q3wpak0.pk3` (added 2026-12-11, fastcaps); `dart-color9` → `dart-color9_autopacked.pk3` (base + `_slick` + `_rl` bsps; `_autopacked` suffix is a defrag.racing repack convention — expect more of these on newer uploads; added 2026-07-18, physics=all/run/2026-07-02). The pk3 filename usually differs from the catalog name. NOTE: `.dfr_index.json` cache predates these (no `bms*`/`lovet-arcaon` keys) — a cache miss doesn't mean the map is absent; probe the 302.

**How to detect:** the `defrag.racing/maps/download/<name>` 302 `Location:` header points at the real pk3. If it doesn't match `<name>.pk3`, it's a pack. Q3 indexes by `.bsp` inside the pk3, so any `/map <member>` works once the pack is in `defrag/`.

**Handling:**
- Save the pack under its real filename in `_master/` (truthful: `r7-italy.pk3`, not `r7-italy4.pk3`).
- Symlink the pack — not each member — into category dirs. One symlink covers the whole series.
- One manifest row for the pack pk3.
- Before downloading any single map, probe the 302 first; if the redirect target's basename already exists in `_master/`, it's already covered → skip.

**Implication for batches:** the direct `dl.defrag.racing/downloads/maps/<name>.pk3` shortcut from the batch recipe below assumes filename == catalog name. That breaks for pack members. For batch runs of a numbered series, probe one member to learn the pack name, then fetch the single pack instead of N copies.

**Series-batch recipe (refined 2026-05-30 on bug<digit>* — 146 catalog entries collapsed to 111 pk3s):**
1. Enumerate from `.dfr_index.json`.
2. Batch-HEAD all members in ONE curl `-K` config with `head` + `output = "/dev/null"` + `write-out = "%{url_effective} -> %{redirect_url}\n"`. Captures all redirects in one process; sift the `URL -> redirect_url` lines from the mixed header output with regex.
3. Dedupe redirect targets → unique pk3 set; fetch those via second curl `-K` GET.
4. **Don't trust the redirect probe alone for member→pk3 mapping** — re-derive it from `zipfile.ZipFile(pk3).namelist()` filtered to `.bsp`. The pack pk3 is authoritative.
5. Compute categories as union over members' physics (e.g. `bug53.pk3` holds bug53 `all` + bug53_bw `cpm` → cats include both cpm and vq3). Manifest physics column: `all` if any member is `all`, else the single physics.
6. Symlink the pack (one file) into category dirs; one manifest row per pk3, dated to earliest member.

**Biotrix family (added 2026-07-22, 187 new pk3s):** near-1:1 catalog→pk3 (only pack = `biotrix-catacombspack.pk3`, which duplicated our existing `biotrix-catacombs.pk3` — same 2 bsps — so it was skipped). Watch for case-sensitive real filenames on this author (`BIOTRIX-XXX.pk3`, `biotrix-bNBhX.pk3`, `lucY-biotrix.pk3` etc.) — save under exact redirect-target case. cpm-only: bnbhx/exp3/lostindf(2)/nachos/nege-fix/sms3/cpm1; vq3-only: bnbhx2; rest `all`.

## Batch download (multiple maps at once) — learned 2026-05-27

Doing N maps as separate sequential `curl` processes gets **rate-limited**: after a few rapid hits, defrag.racing/Cloudflare drops connections and curl hangs (code `000`, eventually blows the 120s Bash-tool timeout). Single one-off downloads are fine; batches are not.

**Working recipe for a batch:**
1. Resolve all names against `.dfr_index.json` first (one pass, no network).
2. Hit the **direct download host** to skip the per-request redirect: `https://dl.defrag.racing/downloads/maps/<name>.pk3` (this is the 302 target of `defrag.racing/maps/download/<name>`; returns `200 application/octet-stream`).
3. Fetch **all of them in ONE curl process** via a config file (connection reuse paces them, dodges the throttle):
   ```
   # /tmp/dl.cfg
   retry = 3
   retry-delay = 2
   retry-connrefused
   http2
   url = "https://dl.defrag.racing/downloads/maps/NAME.pk3"
   output = "_master/NAME.pk3"
   ...repeat url/output per map...
   ```
   then `curl -sS --max-time 240 -K /tmp/dl.cfg`.
4. **Verify + symlink + manifest in Python, NOT a zsh loop** (see caveat below). Use `zipfile.is_zipfile()` to validate, `os.symlink("../_master/<name>.pk3", "<cat>/<name>.pk3")`, append manifest rows.

**zsh caveats (the Bash tool runs zsh here):**
- `args+=(-o f url); curl "${args[@]}"` → `curl: (3) Malformed input to a URL function`. Array splatting of interleaved flag/URL pairs breaks. Use a `-K` config file instead.
- `"$var[$x]"` inside a string is parsed as an **array subscript** → `bad math expression`. Don't interpolate `[...]` after a `$var` in zsh. Do batch logic in Python to avoid the whole class of bugs.

## BSP floor profiler

`~/q3-defrag-library/tools/bsp-floor-profile.py <pk3>...` — reads the Q3 BSP inside a pk3 (no extraction), finds spawn + target_startTimer, and lists upward-facing polygon faces along the spawn→timer run direction (`along[a,b] z=… perp size`). Use it to measure start-pad drops/steps before modelling a map's start in the trainer. Faces are merged bboxes; overlapping `along` ranges at rising z = stacked steps. Measured 2026-09-10: kool_mini2 start −80 → −200 at 416 (**120 drop**), kool_mini5 64 → −8/−80 at 1136 (72/144), kool_mini8 descending 48-ish stairs, kool_mini1/7 ascending 48 steps, kool_mini6 flat 1700, kool_mini3 no polygon floors found (patches?).

## Learning tools

Strafe-jump trainer (browser sim) + deploy workflow + physics-fidelity decisions: see [[project-quake-strafe-trainer]] (split out 2026-06-11). Canonical copy `~/q3-defrag-library/tools/strafe-trainer.html`, live at https://xiro-bot.github.io/quake3-simulator/.

## Scope I help with

1. **Library mgmt** — categorize pk3s, update manifest, add to `_master/` + symlinks
2. **Sourcing** — defrag.racing first (see above); q3df.org only as a last resort via browser
3. **Q3 config** — defrag/CPMA cvars, binds, demo playback
4. **Engine / mod** — ioquake3, CNQ3, mod installs, macOS-specific Q3 issues

## Engine + mDd proxymod

- Engine in use: `/Applications/ioQuake3 Defrag.app` (iodfe-style defrag-patched ioq3 — exposes engine-side snap HUD via `scr_hud_snap_*` / `iodfe_hud_snap_*` cvars).
- **mDd proxymod** (`cgame-proxymod` by Jelvan1, github.com/Jelvan1/cgame-proxymod): replaces defrag's bundled cgame QVM with a native dylib that adds `mdd_*` cvars (snap HUD, training tools, etc). Tab-complete `mdd_` in console; `mdd_help <cvar>` for docs.
- Engine reality: `ioQuake3 Defrag.app` is an AppleScript wrapper that runs `/Applications/ioquake3.app/Contents/MacOS/ioquake3 +set fs_game defrag ...` — i.e. vanilla ioq3 1.36 (universal binary, arm64+x86_64) plus `fs_game defrag`. It is NOT a defrag-patched engine fork; the defrag-specific features (snap HUD via `scr_hud_snap_*`, etc.) come from the bundled `cgame.qvm` inside `~/Library/Application Support/Quake3/defrag/zz-defrag_vm_191.pk3`.
- **Launcher args override configs:** the wrapper's `do shell script` line (`ioQuake3 Defrag.app/Contents/Resources/Scripts/main.scpt`) used to hard-code `+set cg_fov 120`, silently beating autoexec. Removed 2026-08-18 (backup `~/q3-defrag-library/tools/main.scpt.bak-2026-08-18`); it now only sets fs_game + window geometry (1920x1080 borderless windowed). Edit with `osacompile -o main.scpt -e '...'` then `codesign --force --deep -s - <app>`. If a cvar "won't stick", check this file first.
- **Brightness on macOS:** hardware gamma is a no-op → `r_gamma` does nothing until `r_ignorehwgamma 1` (software gamma, needs vid_restart; also disables overbright bits → darker image). Set 2026-08-18 with `r_gamma 0.9` (= 50% on the menu slider, range 0.5–1.3), `cg_fov 125`.
- **CRITICAL filename gotcha:** Jelvan ships the proxymod as `cgameaarch64.dylib` (aarch64 convention) but **vanilla ioq3's arm64 build searches for `cgame%sarm64.dylib` → `cgamearm64.dylib`** (verified via `strings`). Without the rename/symlink the engine silently never attempts to load it. Workaround: symlink `cgamearm64.dylib -> cgameaarch64.dylib` in `defrag/`.
- Install (Apple Silicon, arm64 — Chiro's machine):
  - Binary: `cgameaarch64.dylib` from the project's `latest` release.
  - Library copy: `~/q3-defrag-library/_mod/cgameaarch64.dylib` (versioned with the library, NOT auto-relinked by defrag-set).
  - Active copy: `~/Library/Application Support/Quake3/defrag/cgameaarch64.dylib` PLUS `cgamearm64.dylib` symlink → `cgameaarch64.dylib`.
  - autoexec.cfg must contain `seta vm_cgame 0` (otherwise the engine loads the bundled QVM and `mdd_*` cvars never register). The base `q3config.cfg` historically set `vm_cgame "2"`; autoexec overrides it.
  - Verify on launch: console prints `Try loading dll file .../cgamearm64.dylib` then `[mDd] cgame-proxy X.X.X`. If you see `Loading vm file vm/cgame.qvm` instead, the dylib name/path is wrong.
- `defrag-set` is safe with the dylib in place — the script only touches `*.pk3` symlinks.
- To upgrade: replace both copies (library + active) with the new release dylib; no autoexec change.

## Online auto-download (enabled 2026-05-22)

- `seta cl_allowDownload "1"` set in `autoexec.cfg`. When joining online servers that announce `sv_dlURL`, ioq3 uses libcurl (via `cl_cURLLib "libcurl.dylib"`) to fetch missing pk3s over HTTP.
- **Stock ioq3 has NO solo auto-download**, and no command that rescans pk3s short of `/game_restart`. Solo download = Quake3e (below).

## Quake3e — second engine for map download (installed 2026-11-10)

- Asked 2026-11-10: "id like my quake3 to auto download the maps i dont have". CNQ3 has no macOS build; Quake3e (github.com/ec-/Quake3e, `latest` release ships `quake3e-macos-aarch64.zip`) does.
- Installed side by side, ioq3 untouched: binaries in `/Applications/Quake3e/`, launcher `/Applications/Quake3e Defrag.app` (AppleScript, same window args as the ioq3 wrapper). Same homepath `~/Library/Application Support/Quake3`, same `defrag/`, shares `q3config.cfg` + `autoexec.cfg` (backups `~/q3-defrag-library/tools/*.bak-2026-11-10`).
- In game: `/dlmap <name>` downloads from `cl_dlURL` (curl follows the defrag.racing 302), saves `defrag/<name>.pk3`, rescans pk3s → `/map <name>` works at once. `/map` on a missing map still only says "Can't find map" — Quake3e's `cl_mapAutoDownload 1` fires on demo playback and server joins, never on a local `/map`.
- autoexec lines (ioq3 ignores them): `seta cl_mapAutoDownload 1`, `seta cl_dlURL "https://defrag.racing/maps/download/%1"` (default points at ws.q3df.org, Cloudflare-blocked).
- Proxymod loads natively: Quake3e looks for `cgame%saarch64.dylib` = Jelvan's filename, no symlink needed. Verified 2026-11-10 in an isolated homepath: `dlmap kool_b21` → downloaded → `map kool_b21` → `[mDd] cgame-proxy 1.4.0`.
- Downloads are real pk3s in `defrag/` (pack members save under the member name), not in the library — `defrag-set` leaves them (WARN branch); harvest them into `_master/` as for online downloads.
- Downloads land in `~/Library/Application Support/Quake3/defrag/` as real (non-symlink) pk3 files. `defrag-set` preserves them across category swaps via its WARN-and-leave branch (lines 47-49 of the script).
- **Harvest pattern (manual, post-session)**: after an online run that pulled new maps, real pk3s in `defrag/` should be moved into `_master/`, replaced with symlinks, and added to `manifest.tsv` with proper categorization. Not yet automated — could be added as a `defrag-harvest` helper if it becomes routine.

## Physics notes

- **Circle-jump speed** (asked 2026-09-10): the 320 ground cap applies to the projection of velocity onto wishdir, so turning while strafing keeps accelerating past 320 — but the per-frame gain is only the component along velocity, so the ground equilibrium is ~430 cpm / ~410 vq3, NOT the naive accel/friction ratio (600) — that first answer was wrong. A single flat-ground CJ peaks ~555 cpm / ~543 vq3 frame-perfect. **"598 after the CJ" = the first chained strafe jump** (13° air slack: 415→521→599 cpm). Now demoed by the CJ-chain bot in the trainer, see [[project-quake-strafe-trainer]].

## Capture-as-we-go

When Chiro states a convention, preference, or fix that should persist (e.g. "always tag dfwc maps as cpm physics", "use ioquake3 not vanilla", a working download URL pattern), update this memory immediately rather than relying on session context.
