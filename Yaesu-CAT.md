# Yaesu CAT

## How this family talks to the programme

Yaesu radios in this family are read and written over CAT, using the
commands printed in each radio's own CAT Operation Reference Manual.
Two of them are explicit about the cable: the FT-891's "USB connection
is a dual-UART bridge, so the radio appears as two serial ports, and
the manual never says which carries CAT; if the first is silent, try
the other", and the FT-991A's "USB connection is a built-in dual-UART
bridge, so the radio appears as two serial ports and the manual never
says which carries CAT; if the first is silent, try the other." The
FTdx101D and FTdx101MP instead "present two virtual COM ports, and
only the Enhanced COM Port carries CAT" — the Standard COM Port is for
TX control and answers nothing to a CAT probe.

## What every radio in this family shares

A channel cannot be deleted from the programme: "the Yaesu radios have
no such command." Menu settings are never written
(`docs/menu-write-decision.md`).

## FT-710 (verified)

Reads and writes the 99 memories and the 9 PMS pairs, and reads every
menu setting. Writes were proven on a real radio, including creating a
channel in an empty slot and clearing a tag. Needs firmware V01-10 or
later; the programme cannot ask the radio its version, but memory CAT
arrived with that firmware, so a radio that answers the read has
proved it. Nothing is typed in.

Refused: tone, scan-skip and clarifier cannot be set over CAT, so an
edit to any of them is refused rather than silently dropped. The
radio does not report per-channel CTCSS tone frequencies, so the
programme preserves whatever tone the radio already holds.

Erase procedure (front panel): "The FT-710 has no CAT erase command.
To delete a channel on the radio: press and hold [V/M] to open the
memory channel list, select the channel, then touch [ERASE]."

## FTdx10, FTdx101D, FTdx101MP (opt-in)

Read the 99 memories and the 9 PMS pairs and every menu setting, on
the same terms as the FT-710. Writes follow the FT-710's ladder but
have never been sent to a real radio.

Erase procedure (front panel):
- FTdx10: "The FTdx10 has no CAT erase command, so a channel can only
  be deleted at the radio itself. This build does not describe how:
  no FTdx10 operating manual is held here, and inventing front-panel
  key presses would be worse than saying nothing — follow the
  memory-channel erase procedure in the radio's own operating
  manual."
- FTdx101D: "The FTdx101D's CAT command set has no erase command —
  its CAT manual lists the whole set, and there is none — so a memory
  channel can only be cleared at the radio itself. This build does
  not say how: the FTdx101D's operating manual is not held here, and
  inventing front-panel key presses for a radio nobody here has
  touched would be worse than admitting the gap. Use the
  memory-channel erase procedure in the radio's own operating
  manual."
- FTdx101MP: "The FTdx101MP's CAT command set has no erase command —
  its CAT manual lists the whole set, and there is none — so a memory
  channel can only be cleared at the radio itself. This build does
  not say how: the FTdx101MP's operating manual is not held here, and
  inventing front-panel key presses for a radio nobody here has
  touched would be worse than admitting the gap. Use the
  memory-channel erase procedure in the radio's own operating
  manual."

## FT-891 (opt-in)

Reads the 99 memories, the 9 PMS pairs and the 159 menu settings; its
menu addresses are four digits, other Yaesu radios use three or six,
and files accept any of the three widths.

Refused: tone and scan-skip cannot be set over CAT (the memory record
has no tone-number byte and no scan-skip flag), and a transmit-clarifier
flag arriving in a file written for another radio is refused rather
than sent. A CHIRP file's `CW`, `CWR` and `RTTY` rows are not imported:
they resolve to names this radio's own mode list does not print (it
prints `CW`, `CW-R`, `RTTY-LSB` and `RTTY-USB`), so the row is blocked
rather than guessed at.

Guesses: its **speed**. The manual lists four rates and marks none as
the factory setting, so the programme opens at 38400; if your radio is
set differently, change menu 0506 on the radio, because the programme
has no speed setting. Its **socket**: the USB connection is a
dual-UART bridge, so the radio appears as two serial ports, and the
manual never says which carries CAT; if the first is silent, try the
other. And the manual contradicts itself about whether a memory
channel may be read at all, so a read refused for a channel that is
plainly in use is the manual's ambiguity showing, not a fault in the
programme.

Erase procedure (front panel): "The FT-891 has no CAT erase command,
and on this radio that absence is documented rather than merely
unclaimed: the CAT manual prints the whole command set in one Control
Command List and no memory-erase command appears in it. A channel can
therefore be cleared only at the radio itself, and this build does not
describe how — no FT-891 operating manual is held here, and inventing
front-panel key presses for a radio nobody here has touched would be
worse than admitting the gap. Follow the memory-channel erase
procedure in the radio's own operating manual."

## FT-991A (opt-in)

Reads the 99 memories, the 9 PMS pairs and 152 menu settings.

The **PMS pairs are listed as the channel numbers 100 to 117**, which
is what the radio's CAT record uses, while the radio's own front panel
and manual print the same eighteen slots as `P-1L` to `P-9U`. The
numbers are the wire's and the letters are the panel's; they name the
same slots in the same order.

The **settings list shows 152 items where the radio's menu chart prints
153 rows**. Row 087, RADIO ID, is left out because the chart gives it
neither a width nor a parameter — ten printed hyphens and nothing else
— so the programme cannot size an answer to it and will not send a
question it cannot read.

Refused: the tone frequency number, the DCS code and scan skip are not
part of what this programme writes to a channel. The memory record does
carry a five-state tone byte — CTCSS off, CTCSS encode and decode,
CTCSS encode, DCS encode and decode, DCS encode — which the programme
reads and writes; what it has no field for is *which* tone or *which*
DCS code. Set the number, the code and the skip marking at the radio.
A CHIRP file's `DTCS` and `Cross` rows are therefore still refused,
and the reason given says so: this radio writes the DCS state but not
the DCS code. A CHIRP file's `CW`, `CWR` and `RTTY` rows are not
imported either, for the FT-891's reason — they resolve to names this
radio's mode list does not print (it prints `CW`, `CW-R`, `RTTY-LSB`
and `RTTY-USB`). And C4FM is one of this radio's fourteen modes that
CHIRP has no name for at all, so no CHIRP file can describe a C4FM
channel.

Guesses: its **speed**. The menu row that sets the rate for the socket
this programme uses is 031 CAT RATE, which lists 4800, 9600, 19200 and
38400 and marks none as the factory setting, so the programme opens at
38400; if your radio is set differently, change menu 031, because the
programme has no speed setting. Menu 029 is not that row — 029 sets the
rate of the rear-panel RS-232C jack, a different port. Its **socket**:
the USB connection is a built-in dual-UART bridge, so the radio appears
as two serial ports and the manual never says which carries CAT; if the
first is silent, try the other.

Erase procedure (front panel): "There is no CAT erase command for the
FT-991A, and here that absence is printed rather than merely
unclaimed: this radio's Control Command List is the whole of its CAT
vocabulary and holds no command that clears a memory channel — the
nearest entries, QMB STORE and QMB RECALL, address the quick-memory
bank instead. Clearing a channel is therefore something only the
radio itself can do, and this build will not describe how: no
FT-991A operating manual is held here, and inventing front-panel key
presses for a radio nobody here has touched would be worse than
saying so. Follow the memory-channel erase procedure in the radio's
own operating manual."

## FTdx5000 (opt-in)

Read and write the memory and PMS (programmable memory scan) channels.
This radio has no tag/name command anywhere in its manual, so no Tag
column is shown for it. The CTCSS tone is a live tone-table index and is
read and written like the clarifier, shift and CTCSS state; there is no
scan-skip position and no data-mode byte in this 27-byte record. No
FTdx5000 has ever answered a frame from this project, so every write
stays behind the opt-in consent route.

Erase procedure (front panel): "This program sends no memory-clear
frame for the FTdx5000: no builder for one exists, and no FTdx5000 has
ever confirmed what a clear command does over CAT. Follow the
memory-channel clear procedure in the radio's own manual instead."

## FT-2000 and FT-2000D (opt-in)

Read and write the memory and PMS channels, on the same 27-byte record
shape as the FTdx5000. This radio has no tag/name command anywhere in its
manual, so no Tag column is shown for it. The CTCSS tone is a live
tone-table index and is read and written. One SERIES manual documents
both the FT-2000 and the FT-2000D; this programme tells them apart only by
which one you chose when you connected. No radio of this family has ever
answered a frame from this project, so every write stays behind the
opt-in consent route.

Erase procedure (front panel):
- FT-2000: "This program sends no memory-clear frame for the FT-2000:
  no builder for one exists, and no FT-2000 has ever confirmed what a
  clear command does over CAT. Follow the memory-channel clear
  procedure in the radio's own manual instead."
- FT-2000D: "This program sends no memory-clear frame for the
  FT-2000D: no builder for one exists, and no FT-2000D has ever
  confirmed what a clear command does over CAT. Follow the
  memory-channel clear procedure in the radio's own manual instead."

## FTdx9000 (opt-in)

Read and write the memory and PMS channels, on the same 27-byte record
shape as the FTdx5000. This radio has no tag/name command anywhere in its
manual, so no Tag column is shown for it. The CTCSS tone is a live
tone-table index and is read and written. This radio is also marketed as
the "FT-9000" — one SERIES manual covers both names — and answers its
identity probe with one of three printed CAT IDs, all accepted. No
FTdx9000 has ever answered a frame from this project, so every write
stays behind the opt-in consent route.

Erase procedure (front panel): "This program sends no memory-clear
frame for the FTdx9000: no builder for one exists, and no FTdx9000 has
ever confirmed what a clear command does over CAT. Follow the
memory-channel clear procedure in the radio's own manual instead."

## FT-950 (opt-in)

Read and write the memory and PMS channels, on the same 27-byte record
shape as the FTdx5000. This radio has no tag/name command anywhere in its
manual, so no Tag column is shown for it. The CTCSS tone is a live
tone-table index and is read and written; leaving a channel's tone
unset when writing defaults it to wire index 0 rather than refusing.
This radio has one extra regular memory channel over the rest of this
family — its channels are numbered from 000, not 001. No FT-950 has ever
answered a frame from this project, so every write stays behind the
opt-in consent route.

Erase procedure (front panel): "This program sends no memory-clear
frame for the FT-950: no builder for one exists, and no FT-950 has
ever confirmed what a clear command does over its own interface.
Follow the memory-channel clear procedure in the radio's own manual
instead."

## FTdx3000 (opt-in)

Read and write the memory and PMS channels, on the same 27-byte record
shape as the FTdx5000. This radio has no tag/name command anywhere in its
manual, so no Tag column is shown for it. The CTCSS tone is a live
tone-table index on READ but is printed FIXED on the memory-write frame,
so it is read-only over CAT: a read-modify-write silently loses it. AM-N
(the manual's own mode 'D') is ASSUMED excluded from the modes this
programme will write — it is printed only on the live mode command, never
on the memory-read or memory-write legend. No FTdx3000 has ever answered
a frame from this project, so every write stays behind the opt-in consent
route.

Erase procedure (front panel): "This program sends no memory-clear
frame for the FTdx3000: no builder for one exists, and no FTdx3000 has
ever confirmed what a clear command does over its own interface.
Follow the memory-channel clear procedure in the radio's own manual
instead."

## FTdx1200 (opt-in)

Read and write the memory and PMS channels, on the same 27-byte record
shape as the FTdx3000. This radio has no tag/name command anywhere in its
manual, so no Tag column is shown for it. There is no CTCSS tone route
over CAT at all: the tone field is printed fixed on both the read and
write frames, so this build neither reads nor writes it. This radio
identifies with either of two CAT IDs, "0582" or "0583", depending on
whether its optional FFT-1 board is fitted — both answers are accepted
as the same radio. No FTdx1200 has ever answered a frame from this
project, so every write stays behind the opt-in consent route.

Erase procedure (front panel): "This program sends no memory-clear
frame for the FTdx1200: no builder for one exists, and no FTdx1200 has
ever confirmed what a clear command does over its own interface.
Follow the memory-channel clear procedure in the radio's own manual
instead."

## FT-450D (opt-in) — SAFE SHAPE (agreed 13/09/2026)

Registered in the SAFE SHAPE agreed 13/09/2026 (radio-roadmap.md,
RELEASE PATH RULING): read channels 001-504; write 001-500 ONLY (the
Operating Manual folio 58 says the regular channels are read/write, the
CAT book gives MW the ordinary 27-byte frame). PMS 501-504 (2 scan-limit
pairs) are READ-ONLY until an owner probe shows `MW501...;` succeeding on
real hardware, at which point this is a one-line capability flip — not a
hardware-unverified state the opt-in write consent can open, since this
project's own caution rather than a documented radio limit. 505-510 (the
60 m band and the Alaska Emergency channel) are NOT in the dialect at
all: real channels the Operating Manual names, but the CAT book never
gives them a channel number. Tags are front-panel-only (a 7-character
name field with no CAT text route), so NoTag. Tone is a live CTCSS-tone
index and is written, for the 500 regular channels only.

**ASSUMED — the six bench probes this build's registration is waiting
on:**

1. `MC505;` then `IF;` — does it select a channel, and what does it read back?
2. `MC510;` then `IF;` — same, at the far end of the hypothesised 505-510 span.
3. `MW505...;` — a normal MW frame at channel 505: expect refusal if fixed.
4. `MC501;MW501...;` — confirms whether a PMS pair is actually writable (positive control against probe 3).
5. `MC511;` — one past the hypothesised span, expect refusal, to nail the upper bound.
6. `MC000;IF;` vs `MC505;IF;` vs the Alaska channel via the front panel, then `IF;` — whether Alaska has its own MC slot distinct from the five US 60 m slots.

Informed-by, NOT cited as evidence (neither ever sends a CAT frame to
confirm this): Hamlib's `ft450.c` chan_list (1-500 regular, 501-504
PMS/EDGE, silent on 505-510) and CHIRP's `ft450d.py` (`pms[4]` writable
in its own clone protocol; `m60[5]` read-only; a 7-character tag exists
in clone memory only, never exposed by CAT).

Erase procedure (front panel): "This program sends no memory-clear
frame for the FT-450D: no builder for one exists, and no FT-450D has
ever confirmed what a clear command does over its own interface.
Follow the memory-channel clear procedure in the radio's own manual
instead."

## Evidence

- [docs/radio-notes.md](https://github.com/gm5dna/open-rig-programmer/blob/main/docs/radio-notes.md)
- [docs/hardware-notes.md](https://github.com/gm5dna/open-rig-programmer/blob/main/docs/hardware-notes.md) (FT-710)
- [Unverified writes](Unverified-Writes)
- [Reporting a test](Reporting-a-Test)

_As of v1.8.2 (commit e6301037)._
