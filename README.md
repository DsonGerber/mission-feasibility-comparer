# Mission Feasibility Comparer: Fighter and Drone Aircraft

A MATLAB tool that takes a mission type, target distance, and payload, then
uses the Breguet range and endurance equations to determine which of five
notional aircraft (two fighters and three drones) can fly the mission. It
reports why each aircraft passes or fails and plots loiter time and the
payload-range tradeoff.

Built as the final project for ASEN 1030 (Intro to Computing for Engineers)
at the University of Colorado Boulder.

**Author:** Dennison Gerber

## How to run

1. Open `MissionSimulation.mlx` in MATLAB (tested in [your MATLAB version]).
2. Run the script.
3. Enter a mission (1 = Long-range strike, 2 = Combat air patrol,
   3 = ISR loiter), a distance to target (km), and a payload (kg).

The program prints a feasibility table and opens two figures.

## Example

Mission 1 (long-range strike), 5,000 km, 100 kg payload:

| Aircraft       | Range (km) | Result                |
|----------------|-----------:|-----------------------|
| Fighter A      | 2,806      | Cannot make round trip |
| Fighter B      | 5,520      | Cannot make round trip |
| MALE drone     | 8,826      | Cannot make round trip |
| HALE drone     | 21,924     | OK                    |
| Tactical drone | 754        | Payload too heavy     |

## How it works

- **Data:** a matrix with one row per aircraft (empty weight, fuel weight,
  max payload, cruise speed, fuel consumption, lift-to-drag ratio, propeller
  efficiency).
- **Function:** `missionPerformance` takes one aircraft's row, its type
  (jet or prop), and the payload, and returns range and endurance using the
  Breguet equations.
- **Loop:** goes through every aircraft, computes loiter time (endurance
  minus out-and-back transit time), and checks payload, round-trip range, and
  minimum loiter time in order.
- **Conditionals:** a `switch` sets the requirements for each mission, and an
  `if/elseif` chain reports the first reason an aircraft fails.
- **Plots:** loiter time per aircraft (green = feasible, gray = not) and
  range vs. payload for all five aircraft.

## Assumptions and limitations

- Aircraft data are rounded, **notional approximations**, not exact
  published specifications.
- Lift-to-drag ratio and cruise speed are fixed values.
- Loiter time is estimated at cruise speed.
- A flat 10% fuel reserve is held back from each aircraft.
- This is a conceptual trade-study tool, not a detailed performance model.

## AI disclosure

I used Claude (Anthropic) for brainstorming, generating the first version of
the code and the example aircraft data, and explaining the Breguet equations
and program logic.
