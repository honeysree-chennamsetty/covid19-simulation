# COVID-19 Simulation

A Python simulation of COVID-19 spread across countries using **Markov chains**.

## Features
- Models disease states: Healthy, Infected, Symptomatic, Immune, Deceased
- Simulates population by age group per country
- Generates visualized time-series charts

## Files
- `assignment3.py` – Main simulation logic
- `helper.py` – Dataset reader and plot generator
- `sim_parameters.py` – Transition probabilities and holding times
- `test.py` – Unit tests

## How to Run
```bash
pip install numpy pandas matplotlib
python test.py
```
