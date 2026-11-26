# A Simulation Model of Audio Packet Transmission, Reception, Buffer and Playback

A MATLAB simulation of how audio packets travel through a network and are played back at the receiver. I developed a simulation of packet transmission using MATLAB, using my knowledge of Streaming Live Media for this project. It was built as the course project for **DMET 704 Multimedia Networking (Winter 2020)** at the German University in Cairo, Faculty of Media Engineering and Technology. The model takes a packet stream, adds network delays, applies a playback delay and shows the result as curves, together with the perfect and the estimated play-out delay.

## Key features

- **Interactive inputs** in the MATLAB command window: start time, number of packets, network delays (one value per packet, entered as an array), playback delay and buffer size.
- **Four curves on one figure** (stair plots):
  1. Packets generated
  2. Packets received (generation time plus network delay)
  3. Perfect play-out
  4. Play-out with the chosen playback delay
- **Perfect play-out delay**, calculated from the network delays (largest delay minus smallest delay). If the chosen playback delay is smaller, the script warns that play-out errors will occur.
- **Estimated play-out delay for the next talk spurt**, using the exponentially weighted average from the course: `ED = (1 - 0.1) * ED + 0.1 * ND(i)` (µ = 0.1).
- **Buffer array** printed to the command window, holding the value in the buffer at each time step (`mmProject.m`).

## Tech stack

- MATLAB (base functions only: `input`, `stairs`, `fprintf`, `legend`)

## Repository structure

```
.
├── mmProject.m                         # Simulation script (latest version, with buffer output)
├── Project MM.txt                      # Earlier version of the script, as printed in the report
├── Project Decription.pdf              # Assignment brief (DMET 704, Winter 2020)
├── Project Report.pdf                  # Project report (inputs, outputs, example, code)
├── Project Report.docx                 # Editable version of the report
├── Screenshot 2020-12-28 155225.png    # Sample output
└── Screenshot 2021-01-04 170007.png    # Sample output
```

## How to run

Requires MATLAB.

1. Open MATLAB and set the repository folder as the current folder.
2. Run the script:
   ```matlab
   mmProject
   ```
3. Answer the prompts. Enter the network delays in brackets, with one value per packet, for example `[7,7,9,8,7,9,8,8]`.
4. The command window shows the estimated play-out delay, the perfect play-out delay and the buffer array; a figure window shows the four curves.

## Example

The example from the project report:

| Input | Value |
|---|---|
| Start time | 1 |
| Number of packets | 8 |
| Network delays | `[7,7,9,8,7,9,8,8]` |
| Playout value | 5 |
| Buffer size | 4 |

| Output | Value |
|---|---|
| Estimated play-out delay | 4.5224 |
| Perfect play-out delay | 2 |

## Results

Sample output of the simulation:

![Sample output 1](Screenshot%202020-12-28%20155225.png)

![Sample output 2](Screenshot%202021-01-04%20170007.png)

## Team

Built as a team of three: Abdelrahman Khaled Ahmed, SeifAllah AlaaEldin Elsayed Arafaa and Youssef Ayman.

## Author

Abdelrahman Abdelrahman — https://abdelrahman.eu
