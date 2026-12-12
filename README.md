# Sealed Box Calculator

Get sealed box volume Vb in liters or cubic feet, system Qtc, resonance Fc and F3 from Thiele-Small Qts, Fs and Vas for any subwoofer driver.

Free tool: [The Yield Grid](https://theyieldgrid.com/sealed-box-calculator/)

## 1. Evaluate an existing box: 20 liters, Qts 0.45, Fs 28 Hz, Vas 60 liters

Rules from the tool: Qtc = Qts × √(Vas / Vb + 1); Fc = Fs × (Qtc / Qts); A = (1 / Qtc²) − 2; F3 = Fc × √((A + √(A² + 4)) / 2).

- Qtc = 0.45 × √(60 / 20 + 1) = 0.45 × √4 = 0.900.
- Fc = 28 × (0.900 / 0.45) = 28 × 2 = 56.0 Hz.
- A = (1 / 0.900²) − 2 = 1.235 − 2 = −0.765.
- F3 = 56.0 × √((−0.765 + √(0.765² + 4)) / 2) = 56.0 × 0.8295 = 46.5 Hz.

Result: Qtc 0.900, Fc 56.0 Hz, F3 46.5 Hz in a 20-liter box — a well-damped alignment, neither boomy nor overdamped.

## 2. Size the box for Qtc 0.707: Qts 0.45, Fs 28 Hz, Vas 60 liters

Rules from the tool: Vb = Vas / ((Qtc / Qts)² − 1).

- Vb = 60 / ((0.707 / 0.45)² − 1) = 60 / (2.468 − 1) = 60 / 1.468 = 40.86 liters.
- Fc = 28 × (0.707 / 0.45) = 44.0 Hz.
- A = (1 / 0.707²) − 2 ≈ 0.001; F3 = 44.0 × √((0.001 + √(0.001² + 4)) / 2) = 44.0 Hz.

Result: 40.86 liters for the classic maximally-flat Qtc 0.707 — Fc 44.0 Hz and F3 44.0 Hz. The same driver in a 15.24-liter box hits Qtc 1.000 instead (Fc 62.2 Hz, F3 48.9 Hz): smaller box, higher resonance, peakier bass.

Warnings from the tool: Qts above 0.6 suits infinite baffle better; Qtc below 0.55 is overdamped and very large; Qtc above 1.1 sounds boomy with poor transient response. Standards: AES Thiele-Small Loudspeaker Standards.

## Try it

Run your own Qts, Fs, Vas and target Qtc through the calculator for the exact box volume, resonance and roll-off.
