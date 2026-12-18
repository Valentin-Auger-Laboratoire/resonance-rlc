# Resonance of a series RLC circuit: from the lab bench to simulation

**Try the demo:** https://valentin-auger-laboratoire.github.io/portfolio/demos/rlc/

## The lab
Physics lab, **CPGE TSI, March 2024**, built and measured on my own. A signal generator drives a resistor, an inductor and a capacitor in series. The oscilloscope shows the generator voltage (channel 1) and the capacitor voltage u_C (channel 2).

| The bench | The oscilloscope during the lab |
|---|---|
| ![My setup: component boxes, generator set to 24.88 Hz, calculator](images/banc-tp.jpg) | ![Oscilloscope: damped oscillations of u_C](images/oscilloscope-tp.jpg) |

Circuit values:
- inductance L = 0.1 H, capacitance C = 100 nF, so f₀ = 1/(2π√(LC)) ≈ 1,592 Hz;
- resistance R = 100 Ω or 10 kΩ, plus the generator's internal 50 Ω;
- quality factor Q = √(L/C) / R_total ≈ 6.67 with 100 Ω, ≈ 0.1 with 10 kΩ.

What had to be shown:
- **f ≪ f₀:** u_C follows the generator (same amplitude, in phase);
- **f ≫ f₀:** u_C becomes tiny and goes into phase opposition;
- **current resonance:** it always occurs at f₀;
- **voltage resonance:** it only exists if Q > 1/√2. It is therefore present with R = 100 Ω and disappears with R = 10 kΩ.

In the photo, the generator shows **24.88**: a low-frequency square wave. On each edge, the circuit rings and then dies down, which is what the oscilloscope shows. The demo reproduces this screen.

The lab sheet and its answers are **not** published: everything in this repository is recomputed from the circuit laws.

## The Python script
In March 2024, I plotted u_C over time for several quality factors (Q = 0.1; 0.5; 100):

![My screen in March 2024](images/ecran-script-2024.jpg)

**The original script is lost.** It was **recreated in 2026** in `python/`, with the values of the lab circuit:
- `regime_libre.py`: capacitor discharge. The circuit equation is solved with 4th-order Runge-Kutta, then compared with the exact solution (gap below 10⁻⁷ V) → `images/regime-libre-2026.png`.
- `resonance.py`: resonance curves (U_C, current, phase shift) and lab values (f₀, Q, bandwidth) → `images/resonance-2026.png`.

```bash
cd python
python regime_libre.py
python resonance.py
```

## The web demo (`demo/`)
- **Virtual oscilloscope:**
  - channel 1 = generator output, which drops slightly at resonance because of its 50 Ω;
  - channel 2 = u_C;
  - scales picked automatically in the 1-2-5 sequence;
  - sine or square wave.
- **Five experiments:** 10 Hz, 100 kHz, at resonance, R = 10 kΩ, and the 24.88 Hz square wave from my photo.
- **Resonance curves:** u_C, current with its bandwidth Δω = ω₀/Q, and phase shift, for a family of quality factors and for the tuned circuit. Clicking on a curve changes the frequency.
- **Free response:** Q = 0.1, 0.5 and 100, plus the tuned circuit.
- **Tests:** `node demo/tests/test.js`, 266 tests.
  - Complex formulas = reduced formulas.
  - Voltage resonance at x = √(1 − 1/2Q²), and only if Q > 1/√2.
  - Current resonance at x = 1, bandwidth 1/Q.
  - Runge-Kutta = exact solutions (underdamped, critically damped, overdamped).
  - Pseudo-period and envelope.
  - Simulated forced sine = formula.
  - Square wave: periodic regime, overshoot E + 2E·e^(−απ/ω_d).

Assumptions: ideal components (the inductor's resistance is adjustable, zero by default as in the lab) and a perfect oscilloscope probe.

---

← [Portfolio](https://valentin-auger-laboratoire.github.io/portfolio/#projets)
