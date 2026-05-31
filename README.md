![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)

# Linear Telemetry Solver

A browser-based mission parameter calculator for interplanetary travel.
Given a destination, crew size, and propulsion mode, it computes transit 
time, fuel consumption, and life support requirements using linear kinematics.


## How it works

User inputs three variables:
- Destination (Moon / Mars)
- Number of crew members
- Propulsion mode (Standard Cruise / Max Thrust)

The solver outputs:
- Transit time (days) → distance / velocity
- Fuel mass (kg) → total mass × consumption rate × distance
- Life support (kg) → crew × (80 kg static + 0.8 kg/day × days)


## Status

In progress: built incrementally as concepts are covered.
Each commit maps to a layer: semantic HTML → CSS layout → JS logic → TS typing.
