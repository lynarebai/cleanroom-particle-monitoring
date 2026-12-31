# Clean room particle monitoring

Monitoring stations I built at CEKO Sensors (Denmark, autumn 2026) to follow the air quality of a semi-clean room from outside the room.



## Why

Particle levels in the room were only checked by hand, with a handheld reference counter (Trotec PC220). There was no history of the particle concentration saved, and people had to go into the room to read the measurements of the reference counter. The idea was to have cheap sensors logging all the time, with the values on a web page that anyone on the company Wi-Fi could open, even from outside the room.

<p align="center">
  <img src="images/trotec.jpeg" alt="Trotec PC220 reference counter" width="250"><br>
  <em>Trotec PC220, the reference counter used for the calibration</em>
</p>

## How it works

![Wiring of one monitoring station](images/wiring.png)

Each unit is:

- a **NextPM** particle counter (Tera Sensor), on UART, which counts particles in 5 size bins from 0.3 to 10 µm
- a **BME680** for temperature, humidity and pressure, on I²C
- a **Raspberry Pi 4** that reads both every 10 s, saves the data and serves the web page

The page shows the live particle counts with an estimated ISO 14644-1 class, the temperature, humidity and pressure, curves over the last days, and the daily files to download in Excel. It is mostly used on a tablet next to the door of the room.

The first unit runs in the clean room, and the software is ready for 3 units (more are planned in the labs).

The code is written in Python, with the Pi services starting on their own after a power cut and a one-click script to install everything from a Windows PC.

## Calibration

The NextPM is calibrated for mass (µg/m³), not for counting particles. In the smallest bin it counted about 11 times more than the reference counter. So I placed both instruments side by side in the room and ran four 15-minute runs, then computed one correction factor per bin (reference ÷ NextPM):

![Correction factors](images/correction_factors.png)

Then I checked the corrected sensor against the reference on two new runs:

![Calibration check](images/calibration_results.png)

- **0.3–0.5 µm:** stable factor, within about 10–15 % of the reference after correction.
- **0.5–1 µm:** usable only as an approximation (around ±40 %).
- **Larger bins:** too few particles to correct reliably, so they are shown raw.

## What I learned

- A low-cost sensor can be useful, but only after checking it against a reference, in the room where it will be used.
- With very few large particles, one or two particles can change the ISO class, so the class on the page is indicative only. An official measurement still needs a certified counter.
- Making it easy for colleagues matters as much as the measurement itself: clear page, files that open directly in Excel, and a short user guide.

## Next

Measure the sensor offset with a filter on the inlet, check the BME680 against a reference, and gather all units on one page.

---

The code and data belong to CEKO Sensors and are not published here. The code was written with AI assistance; the hardware setup, calibration and testing were done by me.
