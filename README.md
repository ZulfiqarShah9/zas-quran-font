# Zas Quran — an OFL 1.1 Quran font

A freely publishable Quran typeface in the IndoPak mushaf tradition, built on
**DigitalKhatt IndoPak** (SIL OFL 1.1) instead of the non-redistributable
quran.com / QuranWBW font used by the private `Zas-Regular`.

| | |
|---|---|
| Family | `Zas Quran` (Regular) |
| Licence | SIL Open Font License 1.1 (`LICENSE.txt`) |
| Base | DigitalKhatt IndoPak, © 2020–2025 Amine Anane / Tarteel Inc. (`source/`) |
| Additions | Noto Sans Latin, Noto Nastaliq Urdu digits (OFL 1.1); own ruku ayn, quarter pies, ruku sign |
| Format | TrueType (static), upem 1000, CFF2 converted once by `tools/cff2_to_ttf.py` |
| Glyphs | 3,811 |
| Code points | 258 |
| Shaping | GSUB 81 lookups (upstream + ccmp tatweel deletion + bare Allah ligatures) / GPOS 93 (upstream 73 + 17 SinglePos + 3 chain-context Zas sign-rule lookups) |
| Weight | upstream outlines eroded by 10/1000 units; diacritic marks fitted to the Zas ink box relative to their GPOS anchor (ink density 0.126 at 100 px, same as Zas) |
| Quran text | `text_indopak` (quran.com API v4 word text), **0 `.notdef` in 6,236/6,236 verses (737,077 chars)** |
| Version | 1.000 |

## Why a second font

`Zas-Regular` is derived from `AlQuran IndoPak by QuranWBW`, whose notice says
*“NOT FOR SALE, NOT FOR MODIFICATION, NOT FOR DISTRIBUTION OR NOT FOR
DEVELOPMENT WITHOUT WRITTEN NOTICE BY QURANWBW.COM”*. Running that font through
FontForge does not change that (FontForge also rewrites its GSUB/GPOS and
destroys the shaping — see `../HANDOFF.md` §0d). Zas Quran is a separate,
legally clean derivative: DigitalKhatt IndoPak is OFL 1.1 with no Reserved Font
Name, so a renamed, extended derivative may be published freely, provided the
upstream copyright line and the OFL text are kept.

**Attribution is part of the licence.** Zas Quran is published by
**Zulfiqar Ahmed Shah** (https://github.com/ZulfiqarShah9) as the author of this
derivative, and keeps “© 2020–2025 Amine Anane / Tarteel Inc. (DigitalKhatt
IndoPak)” in the font metadata and in `LICENSE.txt`. The letter outlines are the
upstream authors' work, not original work.

## What the build does

```
python3 tools/cff2_to_ttf.py            # once: CFF2 original -> static TTF
python3 tools/build_open_font.py --check # builds fonts/, verifies coverage
```

`tools/build_open_font.py` keeps the upstream letter outlines and GSUB, erodes
the outlines for weight, and adds:

1. **Metadata** — family `Zas Quran`, version 1.000, OFL name records, combined
   copyright (Zulfiqar Ahmed Shah + DigitalKhatt + Noto), `fsType = 0`.
2. **Weight** — every simple outline eroded by 10/1000 units (skia-pathops
   stroke difference, after a `simplify()` union of the glyph's overlapping
   contours — stroking the raw path used to cut white hairlines inside letters
   and open seams at joins; the eroded outline is then stretched back to its
   original ink width so joined letters keep the upstream overlap). Matches
   the Zas stroke weight (ink density 0.126 at 100 px, vs 0.1595 upstream);
   each frequent diacritic mark (fatha/damma/kasra, tanween, shadda, sukun,
   dagger alef, small high seen, hamza marks) is fitted individually to the
   Zas ink box relative to its GPOS mark anchor, so marks sit at the Zas size
   and height and no longer crowd the letters.
   **Yeh** — the upstream connected final yeh (glyph00241/242/243) and the
   isolated yeh (uni064A/0649) are dotless short bowls with a deep descender.
   In the IndoPak script the word-final / isolated yeh is the dotless "bari
   ye" (Zas U+06CC / U+0649: a low wide bowl, box 27,−180,604,434, advance
   644), with the characteristic top-right beak/notch and inner step. So
   glyph00241/242/243 and `yeh.final.bare` are redrawn as that bare beaked
   bowl (advance 644) and the `fina` lookup maps U+0649 (the indopak text's
   word-final yeh) to `yeh.final.bare`; isolated uni0649 is the bare bowl
   (advance 647) and isolated uni064A is the same bowl plus the two dots below
   (Zas dot boxes 151,−337,258,−225 and 267,−315,370,−209). The upstream
   contextual selection between glyph00241/242/243 and its cursive entry
   anchors (x moved to 644) still apply. The yeh dots mark glyph00106 (a fused
   bowtie) is split into two separate dots sized like Zas (each ~110×116,
   nearly touching, total 224 wide), its mark anchor is lowered to the Zas dot
   band (top −15, bottom −131 under the baseline), and the mark-to-base anchors
   on the medial yeh (glyph00572/571/574/141) sit under the tooth (tooth tip
   −20: 390/310/590/210) instead of the far end of the wide yeh boat.
   **Haa / jeem / khaa** — the medial forms (glyph00126/206, glyph00197/198,
   glyph00201/202) are redrawn as one original closed calligraphic contour: a
   smoothly rising lower band, a solid right exit (no square wall and no thin
   diagonal spur), a broad upper arch, a downward left beak and a closed almond
   counter, so ح and ج stack as two smooth rounded bowls (as in وَالْحِجَارَةُ)
   and the lam+ح/ج/خ joins have no sharp '<' fork or stray connected line.
   Advances and GPOS cursive anchors are unchanged, so all joins hold. The
   initial (glyph00168) and final (glyph00191/134, uni062D) forms keep the
   DigitalKhatt design.
   **Dot glyphs** — glyph00102 (noon), glyph00103 (ba/jeem), glyph00105 (taa)
   and glyph00107 (thaa) are scaled to ~0.70 x / 0.77 y around their GPOS mark
   anchors (158×145 → ~110×112), matching the reference ~107×112 rounded tilted
   square across the whole Quran (ba, ta, tha, noon, jeem, yeh) while keeping
   every attachment point fixed.
   **Noon dot** — the GPOS base anchors of the noon dot (glyph00102) are
   re-seated per form on all 18 contextual noon bodies (glyph00134/136/137/138/
   139/141/143/144/145/146/181/183/184, glyph00571/572/574, glyph00746/747)
   at (0.48, 0.66) of each bowl's ink box, so the dot sits inside the bowl
   hollow as in the reference (الرَّحْمٰنِ, مِّنْ, اِنَّ, بُنِيَ, جَنَّةً) instead
   of floating on the upper rim; this replaces the earlier uniform −100 shift.
   Contours and cursive joins are untouched.
3. **Latin companion** — 110 Noto Sans glyphs (`zas.lat.*`, copied from the Zas
   build, scaled 1000/2048).
4. **Digits** — Arabic-Indic U+0661–U+0669 rescaled and U+0660 drawn as the Zas
   rounded diamond; Urdu digits U+06F0–U+06F9 copied from Noto Nastaliq Urdu
   (same upem, composites decomposed). All 19 digits are fitted to the Zas
   digit ink boxes and advances (e.g. ٠ 0.234 em wide, Urdu ۱ 0.195 em /
   0.459 em tall, ۶ 0.313 em).
5. **Own drawings** — quarter pies U+F6D0–U+F6D3, ruku ayn U+F6D5, ruku sign
   U+E022 (from the Zas project's drawings); juz/hizb-end rosette U+F650 → the
   font's own U+06DE star, scaled to the Zas rosette box.
6. **Mushaf signs at the Zas positions** — U+0614, 0615, 06D6, 06D8, 06D9,
   06DA, 06DB, 06E2, 06E8, 06ED are fitted to the Zas ink boxes (x negative,
   with original quadratic outlines for 0614, 0615, 06D6, 06D9, 06DB and E021
   so the traditional two- and three-sign vertical stacks in 2:2 / 2:96 read
   cleanly between word gaps without overlap; 06DB uses three copies of our own
   dot contour, 06D9 a sweeping crescent + arm, E021 a two-lobed teardrop),
   0.55–0.83 em above the baseline) and removed from the upstream mark/mkmk
   attachment, so they no longer sit on the baseline or on the letters. Twenty
   GPOS lookups (seventeen SinglePos + three chain-context, the chains
   registered in `kern`) reproduce the Zas behaviour: stacking of sign runs
   (second sign −0.293 em; 06DB+06DA+06D6 stacks 06DB on top, 06D6 −0.293 em
   and 06DA −0.586 em, as Zas; upward stacks for 06D8+0615 / 0614+0615;
   composed signs below their partner: 06D6+E01C and 06D6+E01A −340,
   06D9+E021, E01B+06D9 and 06D9+06DA −0.293 em), **sign placement at the
   word end**: the indopak text puts a word-end sign *before* the space, so
   the sign used to touch the preceding word. Now the space is widened from
   0.295 to 0.563 em (`SPW`) and the sign shifted +0.171 em (`X`), so the sign
   ink sits centred in the gap exactly as in Zas; an isolated sign written as
   `space sign space` collapses the leading space (`SPW0`); U+06D8 gets the
   +0.171 em shift only when a word gap follows (`XM`), 0 at verse end; and
   the three iqlab U+06E2 contexts (after 06E1 at word end +0.11 em; after
   06E1 inside a word −0.08/+0.17 em; after fathatan −0.16 em). U+06DC is
   lifted 0.12 em; U+06D8 keeps the upstream small high meem glyph at the Zas
   position; U+06E6 is the upstream 0666 hook at the Zas box; U+06E9 sajdah
   is the word السجدة shaped with the font; U+06EB is the small qaf stop sign
   (ق shaped with the font); U+06DF is blank, as in the Zas build.
7. **Composed PUA signs** from the font's own letters at Zas ink-box targets:
   U+E01A / U+E01B / U+E01C are two-part signs (compact original left hook +
   a small right-hand قلى / صلى / ق ligature fitted to each part's own box,
   instead of one stretched word); U+E01E قف, U+E01F وقفہ, U+E021 two-lobed
   round stop with dot. **Waqf-lazim label** U+F651 (mid-verse, over
   ۘ) and U+F652 (verse end): the «وقف لازم» text fitted to the Zas text box
   under the roof bracket, plus the bracket contour copied from the Zas
   glyph, so the label has the same size and shape as in Zas (ink box
   −391..276 × 874..1071). The viewer injects it after ۘ in the seven verses
   that carry it (2:8, 2:26, 2:145, 2:258, 3:7, 3:170, 3:181), because the
   quran.com indopak text has only U+06D8 there.
8. **Metrics & mappings** — word space 295 units (Zas; upstream 200); the
   upstream sign-carrier `glyph00099` set to 0 advance (was 400, it added a gap
   after every sign); U+0640 tatweel → empty zero-width plus two GSUB ccmp
   ligature passes (TW+g → g, g+TW → g) that delete up to four tatweels
   before the joining lookups run, so a tatweel no longer breaks a word
   (e.g. الْحَـىُّ joins like الْحَىُّ); the bare `ا ل ل ه` + haraka spellings of
   1:1 and 5:7 are ligated (ccmp) to `allah.kasra/fatha/damma`, drawn as the
   Zas word with shadda + dagger; U+06E1→U+0652 (sukun),
   U+06A9/06AA→0643, U+06CC→064A, U+06D2→0649, U+06C1/06BE→0647, U+0674→0654,
   U+066E→`glyph00133` (beh body, no dots), U+06D7→E01A, U+06E5→E01F,
   U+06EC→E021, U+F6A7/F6A8→06DB, U+FE8E→0627, U+FD7F→06D6, U+2002/2003→space,
   U+200B/200F/FEFF→empty zero-width; every other PUA sign used in the text →
   empty zero-width.
9. **Output** — `fonts/ZasQuran-Regular.ttf` + `.woff2`.

## Text source (important)

The dataset field `quran.json → arabic_indopak` is lossy: it lost the space
after every U+06E1 sukun (and after PUA signs) — 5,220 of 6,236 verses differ
from the word-level quran.com text used here (1,016 are identical), and 405
differ beyond spaces: the dataset also has F6xx PUA / FD7F where the API has
real Unicode signs (ۖ ۘ ۙ ۚ ۛ ۜ ۟), and it lacks the ۞ U+06DE hizb marks the API
text carries. This build and the viewer therefore use the authoritative
**word-level** `text_indopak` from quran.com
API v4 (`/verses/by_chapter/{n}?words=true&word_fields=text_indopak`, the last
word being the ayah number is dropped), fetched 2026-12-24 into
`source/indopak_qurancom.json` (6,236 verses, 91 distinct characters, words
joined with spaces, 199 verses start with ۞ U+06DE).

## Viewer

```
python3 ../tools/build_quran_viewer_open.py
```

* `ZasQuran-viewer.html` — self-contained viewer (font + text embedded), same
  features as `../quran-viewer.html`: surah / mushaf-page modes, flow layout,
  ruku stack (558), quarter pies (240), ayah-number pill, Arabic-Indic / Urdu /
  English digits. CSS metrics (baseline, ayn belly point, digit ink heights,
  rosette seat) are computed from the font by the builder.
* `compare.html` — Zas (QuranWBW-based, `arabic_webtext`) vs Zas Quran (OFL,
  `arabic_indopak`): facts, 15 verses side by side, sign and digit cells with
  ink ranges (the waqf-lazim label is injected in both columns for 2:26, 3:7).

`../quran-viewer.html` (the Zas viewer) links to both pages in its top bar.

## Known approximations and gaps

* U+E003 (×4) and U+E004 (×1) — undrawn PUA marks → empty zero-width.
* U+06DF (×25) is blank and U+06EB (×3) is the small qaf stop sign, exactly as
  in the Zas build; U+06E1 sukun → U+0652 (DigitalKhatt has no 06E1 glyph).
* U+06A9/06AA (165), U+06CC (35), U+06C1 (7), U+06BE (3), U+06D2 (1) → the
  standard Arabic letter glyphs (the text is 99.97 % standard letters).
* U+06D8 keeps the upstream small high meem outline (shape slightly different
  from the Zas meem, same position); U+06DC and U+06E4 keep the upstream mark
  anchors (within ~0.05–0.09 em of the Zas heights, varying per base letter).
* U+06E2 (iqlab) has three GPOS contexts; Zas additionally nudges it by a few
  units per word context, so a small number of iqlab instances sit 0.03–0.10
  em off (the remaining sign/letter overlaps are almost all 06E2).
* Harakat (fatha, damma, kasra, tanwin, sukun, dagger alef) are fitted to the
  Zas mark ink boxes relative to their GPOS anchors, so their size and height
  match; the damma and fatha use DigitalKhatt's hollow-loop / slanted stroke
  drawings rather than Zas's solid wedge, and their horizontal position still
  follows the DigitalKhatt base anchors (within ~0.05 em on some bases).
* Letterforms other than the final/isolated yeh and the redrawn medial
  haa/jeem/khaa bowl keep the DigitalKhatt design: the initial haa arch
  (glyph00168) and final forms (glyph00191/134, uni062D) are DK's style
  rather than Zas's rounded hanging bowls; the connected ra also has a thin
  horizontal tail, seen slightly wider than Zas.
  The medial/initial yeh keeps DK's tooth with the two dots below.
* The verse-end sign has a negative left ink box (as in Zas, where a 717-unit
  verse-end marker glyph supplies the space); the viewer reserves 0.72 em of
  RTL line-end padding so it sits inside the line as in Zas.
* The juz/hizb-end rosette is the font's U+06DE star scaled to the Zas box
  (different drawing from the Zas rosette); `text_indopak` carries no juz-end
  mark, so the viewer shows none.
* No PUA ligature glyphs for quran.com's `arabic_webtext` (the Zas font's
  private encoding) — this font renders `arabic_indopak`.
* LTAT/RTAT elongation axes of the CFF2 original are not exposed (outlines
  taken at the default location); U+0640 is zero-width instead of stretching.

## Files

```
open-font/
  LICENSE.txt                       OFL 1.1, upstream + Zas copyright
  FONTLOG.txt
  README.md
  ZasQuran-v1.000.zip               release package (fonts, docs, viewer, sources)
  ZasQuran-viewer.html              OFL viewer (built)
  compare.html                      Zas vs Zas Quran comparison (built)
  fonts/ZasQuran-Regular.ttf/.woff2
  source/DigitalKhatt-IndoPak-OFL.otf   upstream CFF2 original
  source/DigitalKhatt-IndoPak-OFL.ttf   static TTF conversion (build input)
  source/NotoNastaliqUrdu.ttf           Urdu digits (build input)
  source/indopak_qurancom.json          quran.com text_indopak, word-joined
  source/OFL-DigitalKhatt.txt, OFL-NotoNastaliqUrdu.txt
  specimens/signs.png, signs.html       signs + verse sample
  tools/cff2_to_ttf.py, build_open_font.py
```

## Still to do for a public release

FontBakery run, specimen PDF, zip package with `LICENSE.txt`/`FONTLOG.txt`/
README, author name confirmation for the copyright line, optional OTF/WOFF
outputs, and (if wanted) patching `quran.json`'s `arabic_indopak` field with
the text in `source/indopak_qurancom.json`.
