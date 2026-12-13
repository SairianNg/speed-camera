# Speed Camera Simulator

Interactive web demo for Math 101 Calculus, Project 1: *How accurately can a camera estimate speed?*

A cat drives a car past a speed camera. Stop the car at any moment to compare the true speed with the camera's forward estimate v_F = [s(t+h) − s(t)]/h and central estimate v_C = [s(t+h) − s(t−h)]/(2h), using noisy position readings (error up to ε).

- Position model: s(t) = 10t + 1.5t² − 0.1t³ m, 0 ≤ t ≤ 10 s, camera at 30 fps
- Guided 5-step walkthrough, live readout and ticket verdicts, speed and error-vs-h charts
- Everything runs in one file, `index.html`, with no build step

Live page: https://sairianng.github.io/speed-camera/
