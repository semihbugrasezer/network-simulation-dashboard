# Network Simulation Dashboard

Interactive comparison of queueing algorithms on three network topologies, built from ns-3 simulation results. Senior project, B.Sc. Computer Engineering.

**[Open the live dashboard →](https://network-simulation-dashboard.vercel.app)**

## What it compares

| | |
| --- | --- |
| **Topologies** | Star, Ring, Mesh |
| **Queueing algorithms** | DropTail, RED, CoDel, FQ_CoDel, PIE |
| **Metrics** | Packet delivery ratio, delay, throughput, flow fairness (max/min throughput ratio), packet loss |

## Selected results

- **Star:** the choice of algorithm made no difference. All five delivered 99.99 % of packets at 2.09 ms delay.
- **Ring:** FQ_CoDel delivered the most packets (12.06 %, against 1.23 % for DropTail), at the cost of the highest delay (123.28 ms).
- **Mesh:** delivery stayed between 5.56 % and 5.82 % for all algorithms. FQ_CoDel had the lowest delay (179.82 ms, against 280.78 ms for DropTail).

## Scope

This repository holds the dashboard only. The results are stored in `src/App.js`; the ns-3 simulation code is not included. The notes inside the dashboard are in Turkish.

## Run locally

```bash
npm install
npm start        # http://localhost:3000
```

Built with React and Recharts.

## License

[MIT](LICENSE)
