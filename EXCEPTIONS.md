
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
