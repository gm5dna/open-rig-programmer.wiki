# CSV and CHIRP

Open Rig Programmer can export a codeplug to CSV, and import a CSV back onto one — either its own CSV format, or a CHIRP-next export. This page covers both, from the app; the last section gives the command-line equivalents.

## Exporting to CSV

In the app's **Data** toolbar group, **Export CSV…** writes every memory slot of the working codeplug to a CSV file, including empty slots — that's what lets the file round-trip back in through import without losing anything.

The column set depends on what the channels actually use:

- The base set is thirteen columns: `slot`, `display`, `freq_hz`, `mode`, `clar_hz`, `rx_clar`, `tx_clar`, `ctcss`, `ctcss_tone`, `shift`, `tag`, `tag_display`, `scan_skip`.
- If any channel carries a value in one of the fields added for the Icom tier, ten more columns are appended: `tx_frequency`, `duplex`, `offset`, `tone_mode`, `tone_tx`, `tone_rx`, `dtcs_code`, `dtcs_polarity`, `filter`, `data_mode`.
- If any channel also carries a receiver-tier value, seven further columns are appended: `tuning_step_enabled`, `tuning_step`, `program_tuning_step`, `attenuator`, `preamp`, `antenna`, `ip_plus`.

`display` is the one column that's for you, not the importer — it's ignored on the way back in. There is no CHIRP export; CHIRP is import-only.

## Importing a CSV

The **Data** toolbar group has two import buttons, and you need a codeplug already open before either is enabled:

- **Import CSV…** imports this programme's own format (the one Export CSV writes). It expects a full channel set, one row per slot, whose slot inventory matches the currently open codeplug exactly — on a match, every channel is replaced wholesale; on a mismatch, the import is refused outright and nothing changes.
- **Import CHIRP…** imports a CHIRP-next export. Unlike the native format, this is a *merge*: it applies only the rows CHIRP could map at all, by slot, onto the codeplug you already have open — every other slot stays untouched. Every slot the file targets must already exist in that codeplug's own slot inventory, or the import is refused, naming the offending slots.

Neither import is auto-detected from the file's contents — you pick the button (or CLI flag) that matches the file.

After a successful import, an advisory validation pass runs against the connected radio's capabilities (or, if nothing is connected, against the model the working codeplug already targets), and the app surfaces any resulting issues the same way it does elsewhere.

## The loss report (CHIRP only)

CHIRP models channels differently from any radio this programme targets, so importing a CHIRP file is a best-effort translation, not a like-for-like copy. Every place a CHIRP value couldn't be carried across exactly is recorded as a **loss entry**, and you always get the full report, whether or not the import went ahead.

A loss entry is shown as one table row: the CSV **line**, the CHIRP **column** it came from, the offending **value**, the **action** taken, and a plain-English **detail**. The action is one of:

- **dropped** — the value was discarded; there's nothing on the target radio to hold it.
- **approximated** — the value was kept but altered to fit (for example, a channel name truncated to fit the radio's tag length).
- **unsupported** — the value couldn't be mapped at all.

Some loss entries are **blocking** and some aren't. A non-blocking entry means the rest of the import went ahead with that one field adjusted or dropped. A blocking entry means the whole import is refused — nothing is merged — until you resolve it. If even one entry in the file is blocking, the app's import dialogue says so plainly: "CHIRP import refused… nothing was merged," and every blocking row is picked out (labelled "(blocking)" and shown in red) among the rest.

There's no in-app fix-it tool — the dialogue only offers **Dismiss**. To get past a blocking entry, edit the source CHIRP CSV (correct or remove the offending value) and re-import. A non-blocking loss report is shown the same way after a successful merge, so you can see exactly what got adjusted or dropped even though nothing stopped the import.

If the CHIRP file itself is malformed, or missing one of its required columns (`Location`, `Frequency`, `Mode`), that's a parse error rather than a loss report, and it also blocks the import outright.

## From the command line

`rigprog export` and `rigprog import` do the same job outside the GUI, without opening a radio session:

```
rigprog export --csv OUT [--force] FILE
rigprog import --csv IN --into BASE --out FILE [--model NAME] [--force]
rigprog import --chirp IN --into BASE --out FILE [--model NAME] [--force]
```

`--csv` and `--chirp` on `import` are mutually exclusive — pick whichever matches your file. `--into BASE` is the existing codeplug JSON (typically from `rigprog read`) that the import merges onto, matching the GUI's own-format/CHIRP merge rules above. A CHIRP import with a blocking loss entry exits without writing `--out`.

See [Command-Line](Command-Line) for the full flag reference, and [Reading-and-Writing](Reading-and-Writing) for how a codeplug file is read from or sent to a radio in the first place.

_As of v1.10.0 (commit 9cb9668)._
