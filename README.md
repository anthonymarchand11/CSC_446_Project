# CSC_446_Projec# Distributed Cloud Edge-to-Core Network Pipeline – Discrete-Event Simulation

CSC 446 Project (Option B): performance modeling and bottleneck optimization of a
multi-tier edge-to-cloud packet processing network.

**Authors:** Anthony Marchand (AM), Bifei Wang (BW), Noah Hicks (NH)

The simulation is written in Python. It uses the event-scheduling
(next-event time-advance) approach, with a future event list stored as a min-heap.
All times are in milliseconds.

---

## Requirements

- Python 3.8 or newer
- The packages listed in `requirements.txt` (NumPy, SciPy, Matplotlib)

Install them with:

```
pip install -r requirements.txt
```

Google Colab already has all three packages installed, so this step can be skipped there.

---

## How to run

The whole program is in one file and runs from start to finish with no input.

**Jupyter Notebook / JupyterLab / Google Colab**

1. Open the notebook, GroupProject_AM_NH_BW.ipynb
2. Run the code cell (in Colab: **Runtime → Run all**).

```

**Running time:** about 4 - 5 minutes in total.

**Long output:** the program prints about 490 lines. Jupyter, Colab and VS Code may
show the output in a small scroll box or only show its end. Scroll to the top of
the output box, or save the output to a file as shown above, to see everything.
Collab has no problems showing the entire output.

---

## What the program outputs

When run normally, the program prints the following, in this order:

1. **Part 3.2 – Network performance and statistical analysis**
   - The results of each of the 8 replications: mean and 99th-percentile
     end-to-end latency, blocking probability at Node 3, and for every node its
     utilization (ρ), average queue length (Lq), arrival rate (λ), average number
     in the node (L) and mean time in the node (W).
   - A summary with 95% confidence intervals for every metric, over the 8 replications.
   - A Little's Law verification table (L compared with λ × W) for all 7 processing nodes.
2. **Part 3.3 – Bottleneck identification and capacity planning**
   - A bottleneck table for the baseline network (utilization, Lq and W with 95% CIs).
   - A check that common random numbers (CRN) are working: every design must see
     identical arrivals (this prints `True`).
   - The mean and 99th-percentile latency of the baseline, the proposed upgrade and
     the three alternative upgrades.
   - Paired t-tests comparing the proposed upgrade with each alternative, with 95%
     and Bonferroni-adjusted confidence intervals and p-values.
   - The 99th-percentile latency of each design in each replication.

---

## Welch's method (warm-up period)

The warm-up period was chosen with Welch's method. To produce the Welch plot:

1. At the top of the file, change `RUN_WELCH = False` to `RUN_WELCH = True`.
2. Run the program. It shows the Welch plot instead of the Part 3.2 results.
3. Change it back to `RUN_WELCH = False` to run the normal analysis.

The plot uses 8 replications of 4 traffic cycles (192 s) each, with no warm-up,
1-second bins and a moving-average window of w = 5.

---

## Settings

These values can be changed in the code:

| Setting | Where | Value used |
|---|---|---|
| Number of replications | `Sim(rep_num=...)` / `NUM_REPS` | 8 |
| Statistics collection length | `Sim(secs=...)` / `RUN_SECS` | 48 s |
| Warm-up period | `warm_up` in `Sim.run_sim` / `WARM_UP` | 48,000 ms |
| Base random seed | `Sim(rng=...)` / `BASE_SEED` | 48 (replication r uses seed 48 + r) |
| Welch plot | `RUN_WELCH` | `False` |

**Adding servers (capacity planning).** Extra servers are passed as a dictionary of
`{node index: number of servers to add}`. The node indices are:

| Index | Node |
|---|---|
| 0 | Node 1 – Ingress Edge Router |
| 1 | Node 2 – Deep Packet Inspection |
| 2 | Node 3 – Central Load Balancer |
| 3 | Node 4 – Compute Cluster A |
| 4 | Node 5 – Compute Cluster B (GPU) |
| 5 | Node 6 – Security Quarantine |
| 6 | Node 7 – Database Ingestion |

For example, `Sim(extra_servers={0: 1, 5: 1})` adds one server to Node 1 and one
to Node 6, which is our proposed upgrade. The designs compared in Part 3.3 are set
in `PROPOSED` and `ALTERNATIVES`.

**Reproducibility.** Every random source (Node 1 inter-arrival times, the service
times of each node, and the routing decisions at Nodes 2 and 3) has its own random
number stream, created from the replication seed. The same seed therefore always
gives the same results, and every design in Part 3.3 is tested with exactly the
same traffic.

---

## Code structure

| Class / function | Purpose |
|---|---|
| `Distributions` | Random-variate generators for each service-time distribution |
| `IngressEdge` | Node 1 – NHPP arrivals, 3 servers, Log-Normal service |
| `PacketInspection` | Node 2 – 2 servers, Exponential service, 90/10 routing, blocking by Node 3 |
| `LoadBalancer` | Node 3 – 4 servers, Triangular service, buffer K = 15, 60/40 routing |
| `ComputeClusterA` | Node 4 – 5 servers, Weibull service |
| `ComputeClusterB` | Node 5 – 3 servers, Erlang-3 service |
| `ThreatAnalysis` | Node 6 – 1 server, Gamma service |
| `DatabaseIngestion` | Node 7 – 4 servers, Uniform service |
| `Sink` | Node 8 – records end-to-end latency of each packet |
| `Network` | Builds the network, runs the event loop, collects statistics for one replication |
| `Sim` | Runs the replications and prints the Part 3.2 report with confidence intervals |
| `welch_data`, `welch_moving_average`, `welch_main` | Welch's method for the warm-up period |
| `run_design`, `bottleneck_table`, `paired_t`, `capacity_planning` | Part 3.3 experiments and paired t-tests |

**Who implemented what.** Each author's code is marked in the source with their
initials: `# NH`, `# AM` or `# BW`.

- **Noah Hicks (NH):** the distributions, all node classes, the `Network` event
  loop and statistics, and the `Sim` replication runner.
- **Anthony Marchand (AM):** Welch's method, the warm-up statistics reset,
  confidence intervals and the server-adding hook for capacity planning.
- **Bifei Wang (BW):** separate random-number streams for CRN, the fix to the
  server-adding method, the 3.2 summary report (mean latency, confidence-interval
  summary, Little's Law verification), and the whole Part 3.3 analysis
  (bottleneck table, design comparison and paired t-tests).

---

## Modeling assumptions

- **NHPP arrivals:** a piecewise-constant rate over a repeating 48-second cycle:
  0.40 pkts/ms for 0–16 s, 0.70 pkts/ms for 16–32 s (peak) and 0.50 pkts/ms for 32–48 s.
- **Log-Normal (Node 1):** µ = 4.0 ms and σ = 1.2 ms are taken as the mean and
  standard deviation of the service time itself.
- **Erlang-3 (Node 5):** µ = 8.0 ms is taken as the mean service time.
- **Weibull and Gamma:** β is the scale parameter.
- **Node 3 buffer:** K = 15 is the number of waiting packets, not counting the 4 in service.
- **Node 6 routing:** Node 6 sends all packets to Node 7, as in the topology figure.