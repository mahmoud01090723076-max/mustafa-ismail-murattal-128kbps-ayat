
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

## 064 At-Taghabun (closed 2026-12-04)
- peak-bound headroom on the part-38 span: 2.9 dB. Full gain to -19.0 would decode at +1.3 dBFS, so the gain was capped and the surah ships at -21.9 (128k) / -22.3 (64k), TP -1.2 / -1.3. This is the honest result, not a mistake.
- neighbours from the same part: 061 -19.07, 062 -18.95, 063 -19.1. The 2.8 LU dip into 064 is real and accepted; do not raise 064 and do not lower 061-063 to close it.

## 065 At-Talaq (2026-12-04)
- straddles two parts: basmala + ayat 1-3 from part 38 (span 2699.18-2831.63), ayat 4-12 from part 39 (ref 11083997, span 8.77-231.99)
- two span gains, +0.70 dB (part 38) and +1.32 dB (part 39), both chosen to land the same level so there is no step at 065:4
- 13 files; -21.4 LUFS (128k) / -21.9 (64k), TP -1.1 / -1.2
- both spans are peak-bound, same encoder overshoot as 064; the level sits ~2.4 LU under -19.0 as the honest result
- part 39 does NOT open on Talaq 3: it opens with isti'adha and basmala, then Talaq 4. Talaq 3 is at the end of part 38 (2824-2831 s) before صدق الله العظيم. Count is continuous across the join, no gap and no repeat.
- tooling: the misrquran HLS API answers curl but returns 403 to python urllib. Use curl for the API call.

## 060 Al-Mumtahanah (re-cut 2026-12-04)
- the level-only stopgap is replaced: full re-cut from radio part 38, span 843.71-1432.02 s, one span gain +6.27 dB
- 14 files (basmala + 13 ayat); -19.4 LUFS (128k) / -19.4 (64k), TP -3.2 / -2.9
- boundaries on the pause nearest each ayah head; the final file ends on أصحاب القبور with no speech after it
