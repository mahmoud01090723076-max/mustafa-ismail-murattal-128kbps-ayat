
## 059 Al-Hashr (2026-12-04)
- re-cut from r1 master (688.20 s, -17.14 LUFS, TP -2.98); span gain -1.45 dB -> -19.00 LUFS, TP -4.87
- live total before: 721.01 s; master total 688.20 s; difference -32.81 s (live files carried ~1.3 s extra boundary silence per ayah)
- head 1.44 s, tail 2.00 s; boundaries on the pause nearest each ayah head

## 060 Al-Mumtahanah (2026-12-04)
- residual: level corrected to -19.04 LUFS (128k) / -18.98 (64k); ayah boundary silences NOT restored from the master. Word check clean. Left as agreed.

## 061 As-Saff (2026-12-04)
- cut from radio part 38, span 1433.31-1770.81 s, one span gain +3.97 dB -> -19.07 LUFS (128k) / -19.11 (64k), TP -1.66 / -1.75
- live 061001 was truncated (5.0 s for a 9-word ayah); replaced

## 062 Al-Jumu'ah (2026-12-04)
- cut from radio part 38, span 1772.0-2025.0 s, one span gain +2.9 dB -> -18.95 LUFS (128k) / -18.99 (64k), TP -1.61 / -1.23

## 063 Al-Munafiqun (2026-12-04)
- cut from radio part 38, span 2026.50-2321.67 s, one span gain +3.2 dB plus a peak limiter (0.55) on the span -> -19.1 LUFS (128k) / -19.2 (64k), TP -2.4 / -1.8
- 12 files (basmala + 11 ayat); boundaries on the pause nearest each ayah head, verified by the first word after each cut

## 063 Al-Munafiqun (cleanup pass)
- shipped with a sample-peak limiter at 0.55 (up to 3.2 dB of gain reduction). Needs a re-cut with one span gain and no limiter.

## 062 Al-Jumu'ah (cleanup pass)
- the final madd of الرازقين fades out at 2025.5 s and the shipped tail ends at 2025.0 s. Extend the tail by 0.5 s.

## 064 At-Taghabun (2026-12-04)
- cut from radio part 38, span 2321.67-2699.18 s, 19 files (basmala + 18 ayat)
- one span gain, capped by the peak ceiling: +0.5 dB -> -21.9 LUFS (128k) / -22.3 (64k), TP -1.2 / -1.3
- SHORT LANDING: at -19.0 LUFS the decoded peak reaches +1.3 dBFS on this material, so the gain was capped 2.9 dB below target. Open: accept, or re-cut with a gentle true-peak limiter.

## Surahs 081-088 (2026-12-04)

### Root cause: one fixed offset applied where the master level steps
The live 081-088 files carried about -6.9 dB where per-span gains of -1.9 to -3.4 dB were
needed. Same masters, measured: 087 master -16.6 LUFS vs live -23.5; 084 master -16.5 vs
live -23.4. The r1 master steps between surahs (-15.2 to -16.6 LUFS over 081-088), so a
single fixed offset cannot land every surah at -19.0. Fixed by re-cutting each surah from
its own r1 region with its own gain, no limiter.

### Per surah (files, master LUFS, gain dB, after LUFS, TP dBTP)
- 081 At-Takwir: 30, -16.4, -2.2, -19.0, -6.0
- 082 Al-Infitar: 20, -16.0, -2.6, -19.0, -6.8
- 083 Al-Mutaffifin: 37, -16.6, -1.9, -19.0, -5.7
- 084 Al-Inshiqaq: 26, -16.5, -2.0, -19.0, -5.0
- 085 Al-Buruj: 23, -16.4, -2.2, -19.0, -5.7
- 086 At-Tariq: 18, -15.2, -3.4, -19.0, -7.0
- 087 Al-A'la: 20, -16.6, -2.0, -19.0, -5.9
- 088 Al-Ghashiyah: 27, -16.1, -2.5, -19.0, -5.4

### Endpoint trims (tail ceiling 2.0 s, trimmed only when over)
- 081 2.81 -> 2.00; 082 2.90 -> 2.00; 083 2.78 -> 2.00; 084 2.72 -> 2.00; 085 3.09 -> 2.00;
  086 2.95 -> 2.00; 087 2.97 -> 2.00. 088 none. No lead exceeded 1.5 s.

### Boundaries and word check
Cut on the pause nearest the next ayah's first word, cross-checked against the old file end.
083004/005: cut at 32.81 s, the pause before "li-yawmin 'azim"; the old file ended 1.1 s
earlier. Word check clean on all 201 files (fuzzy first and last word plus count); the only
flags were ASR mishears that also appear in the live files.

### Speech seconds
Repo total vs r1 master: -0.9% to 0.0%, matching the logged tail trims surah by surah
(088 has no trim and matches exactly). No audio is missing from the cut.
