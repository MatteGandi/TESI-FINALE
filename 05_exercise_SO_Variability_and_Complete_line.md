---
type: exercises
chapter: 05
topic: Variability of processing time and complete-line analysis (effective process time, breakdowns/repairs, linking workstations)
priority: 2
description: Esercizi con soluzioni relativi al capitolo 5
---

# Variability of Processing Time and Complete-Line Analysis

This chapter studies how variability and machine breakdowns affect the performance of a workstation, and how to analyse a complete production line made of several workstations in series. The first three exercises compute the **effective process time** of a single machine that suffers failures and repairs, then use the G/G/1 (VUT) approximation to find cycle time and work-in-process. The last two exercises propagate variability down a line of workstations using the **departure-variability linking equation**, where the squared coefficient of variation of departures from one station becomes the squared coefficient of variation of arrivals to the next.

**Key formulas used throughout:**
- Availability: `A = E[F] / (E[F] + E[R1])`, where `E[F]` is mean time between failures and `E[R1]` is mean repair time.
- Effective process time: `E[Te] = E[Ts] / A`.
- Effective squared coefficient of variation: `ce² = cs² + (1 + cr²)·A·(1 − A)·(E[R1]/E[Ts])`.
- Utilization: `u = λ·E[Te]` (or `λ·E[Ts]` when there are no breakdowns).
- Queue cycle time (VUT / Kingman): `CTq = ((ca² + ce²)/2)·(u/(1 − u))·E[Te]`.
- Cycle time: `CT = CTq + E[Te]`; work-in-process: `WIP = λ·CT` (Little's Law).
- Departure variability (linking): `cd² = u²·cs² + (1 − u²)·ca²`.

---

## Exercise 1 – Percentage Increase in Cycle Time Due to Breakdowns

Compute the percentage increase in the cycle time between a system **without** machine breakdowns and the same system **with** breakdowns and repairs. Job arrivals follow a Poisson process with a mean rate of **4 jobs per hour**. The service-time parameters are **E[Ts] = 0.2 hours** and **Cs² = 1**. The average time between two consecutive breakdowns is **2 hours**, and the repair-time parameters are **E[R1] = 1/3 hour** and **Cr² = 2**.

### Solution

Because both the arrival and the natural-process squared coefficients of variation equal 1, the workstation without breakdowns follows an **M/M/1/∞** model.

**Case 1 – No breakdowns (M/M/1/∞).**

`u = λ·E[Ts] = 4 × 0.2 = 0.8`
`WIP = u/(1 − u) = 0.8/0.2 = 4 pcs`
`CT = WIP/λ = 4/4 = 1 hr`

**Case 2 – With breakdowns.** First compute the effective parameters of the workstation undergoing breakdowns and repair.

`A = E[F]/(E[F] + E[R1]) = 2/(2 + 0.333) = 0.857`
`E[Te] = E[Ts]/A = 0.2/0.857 = 0.233 hrs`
`ce² = cs² + (1 + cr²)·A·(1 − A)·(E[R1]/E[Ts]) = 1 + (1 + 2)·0.857·(1 − 0.857)·(0.333/0.2) = 1.612`

Since `ce² ≠ 1`, the system must be treated as an **M/G/1/∞** model, because the distribution of `E[Te]` is unknown.

`u = λ·E[Te] = 4 × 0.233 = 0.933`
`CTq = ((ca² + ce²)/2)·(u/(1 − u))·E[Te] = ((1 + 1.613)/2)·(0.933/(1 − 0.933))·0.233 = 4.267 h`
`CT = CTq + E[Te] = 4.5 h`

**Percentage increase in cycle time:**

`ΔCT = 4.5 − 1 = 3.5 hrs`
`ΔCT% = (3.5/1)·100 = 350%`

The breakdowns multiply the cycle time by 4.5, a 350% increase, driven mostly by the higher effective utilization (0.933 vs 0.8) and the added variability (`ce² = 1.612`).

---

## Exercise 2 – Station Performance with Failures (M/G/1)

A station consists of one machine with a natural process time of **8 min**. The coefficient of variation of the natural process time is **1.4**. The machine fails every **2 hours** and has a recovery time of **30 min** with a coefficient of variation of **1.4**. The job arrival rate is **45 every 10 hours (a working shift)** with average variability. Evaluate the station's performance.

### Solution

The input data, in consistent units (minutes), are:

| Parameter        | Value                        |
|------------------|------------------------------|
| E[Ts]            | 8 min                        |
| Cs (so cs² = SCV) | 1.4  → cs² = 1.960           |
| E[F]             | 120 min                      |
| E[R1]            | 30 min                       |
| Cr               | 1.4                          |
| λ                | 45/10 pcs/h = 0.075 pcs/min  |
| ca²              | 1                            |

The Kendall notation is **M/G/1/∞**, so the general G/G/1/∞ formula is used.

`A = E[F]/(E[F] + E[R1]) = 120/(120 + 30) = 0.8`
`E[Te] = E[Ts]/A = 8/0.8 = 10 min`
`ce² = cs² + (1 + cr²)·A·(1 − A)·(E[R1]/E[Ts]) = 1.4² + (1 + 1.4²)·0.8·(1 − 0.8)·(30/8) = 3.736`
`u = λ·te = 0.075 × 10 = 0.75`
`CTq = ((ca² + ce²)/2)·(u/(1 − u))·E[Te] = ((1 + 3.736)/2)·(0.75/(1 − 0.75))·10 = 71 min`
`CT = CTq + E[Te] = 81 min`
`WIP = λ·CT = 0.075 × 81 = 6 pcs`

---

## Exercise 3 – Station Performance with Rare but Long Failures (M/G/1)

A single-machine station has a processing time of **15 minutes**, with a variance of **138.6 min²**. The station is prone to failures following an exponential distribution, with a mean time between failures of **30 hours** and a mean time to repair of **75 minutes** with moderate variability. The demand is **3.8 pieces per hour** with moderate variability. Calculate the performance of the station.

### Solution

The input data (in minutes) are:

| Parameter        | Value                                    |
|------------------|------------------------------------------|
| E[Ts]            | 15 min                                   |
| σ²s              | 138.6 min²  → C0² = 138.6/15² = 0.616    |
| E[F]             | 30 h = 1800 min                          |
| E[R]             | 75 min                                   |
| Cr               | 1                                        |
| λ                | 3.8 pcs/h = 0.06333 pcs/min              |
| Ca²              | 1                                        |

`A = E[F]/(E[F] + E[R1]) = 1800/(1800 + 75) = 0.96`
`E[Te] = E[Ts]/A = 15/0.96 = 15.625 min`
`ce² = cs² + (1 + cr²)·A·(1 − A)·(E[R1]/E[Ts]) = 0.616 + (1 + 1)·0.96·(1 − 0.96)·(75/15) = 1`
`u = λ·te = 0.06333 × 15.625 = 0.99`
`CTq = ((ca² + ce²)/2)·(u/(1 − u))·E[Te] = ((1 + 1)/2)·(0.99/(1 − 0.99))·15.625 = 1484 min`
`CT = CTq + E[Te] = 1500 min`
`WIP = λ·CT = 0.06333 × 1500 = 95 pcs`

Even though the failures are rare (every 30 hours) and the effective variability comes back to `ce² = 1`, the very high utilization (0.99) drives the cycle time to about 25 hours and the WIP to 95 pieces — illustrating how performance collapses as utilization approaches 1.

---

## Exercise 4 – Three Workstations in Series (Linking Variability)

Find the system performance measures CT, WIP, and throughput for a line of **three single-capacity workstations**. The arrival rate to the system is **3 jobs per hour**, with exponentially distributed inter-arrival times. The processing-time data are:

| WS | E[Ts] [hr] | Cs² |
|----|------------|-----|
| 1  | 0.25       | 4   |
| 2  | 0.29       | 3   |
| 3  | 0.30       | 2   |

### Solution

The line is analysed station by station. The squared coefficient of variation of departures from one station (`cd²`) becomes the arrival SCV (`ca²`) of the next station, using the linking equation `cd² = u²·cs² + (1 − u²)·ca²`.

**Workstation 1 (M/G/1/∞).** The arrival SCV is 1 (exponential arrivals to the line).

`u = λ·t0 = 3 × 0.25 = 0.75`
`CTq = ((ca² + Cs²)/2)·(u/(1 − u))·E[Ts] = ((1 + 4)/2)·(0.75/0.25)·0.25 = 1.875 hrs`
`WIPq = λ·CTq = 3 × 1.875 = 5.625 jobs`
`CT = CTq + E[Ts] = 1.875 + 0.25 = 2.125 hrs`
`TH = λ = 3 jobs/hr`
`WIP = CT·TH = 2.125 × 3 = 6.375 jobs`
`cd² = u²·cs² + (1 − u²)·ca² = 0.75²·4 + (1 − 0.75²)·1 = 2.69`

**Workstation 2 (G/G/1/∞).** The arrival SCV equals the departure SCV of WS 1: `ca²(2) = cd²(1) = 2.69`.

`u = λ·t0 = 3 × 0.29 = 0.87`
`CTq = ((ca² + cs²)/2)·(u/(1 − u))·E[Ts] = ((2.69 + 3)/2)·(0.87/0.13)·0.29 = 5.52 hrs`
`WIPq = λ·CTq = 3 × 5.52 = 16.56 jobs`
`CT = CTq + E[Ts] = 5.52 + 0.29 = 5.81 hrs`
`TH = λ = 3 jobs/hr`
`WIP = CT·TH = 5.81 × 3 = 17.43 jobs`
`cd² = u²·c0² + (1 − u²)·ca² = 0.87²·3 + (1 − 0.87²)·2.69 = 2.92`

**Workstation 3 (G/G/1/∞).** The arrival SCV equals the departure SCV of WS 2: `ca²(3) = cd²(2) = 2.92`.

`u = λ·t0 = 3 × 0.30 = 0.9`
`CTq = ((ca² + c0²)/2)·(u/(1 − u))·E[Ts] = ((2.92 + 2)/2)·(0.9/0.1)·0.30 = 6.647 hrs`
`WIPq = λ·CTq = 3 × 6.647 = 19.942 jobs`
`CT = CTq + E[Ts] = 6.647 + 0.30 ≈ 6.947 hrs`
`TH = λ = 3 jobs/hr`
`WIP = CT·TH = 6.947 × 3 ≈ 20.842 jobs`

**Total line.** The line cycle time and WIP are the sums of the stations; the throughput equals the (bottleneck-limited) arrival rate.

`CT = CT1 + CT2 + CT3 = 2.125 + 5.81 + 6.942 = 14.882 hrs`
`TH = TH3 = ra = 3 jobs/hr`
`WIP = WIP1 + WIP2 + WIP3 = 6.375 + 17.43 + 20.826 = 44.645 jobs`

(The small differences between 6.947 and 6.942, and between 20.842 and 20.826, are due to rounding carried through the calculations.)

---

## Exercise 5 – Two-Workstation Line: Impact of Future Failures

A production line has **2 single-machine workstations**. The arrival rate is **2.875 jobs/h**, exponentially distributed. The first workstation has a production rate of **3 jobs/h** with a coefficient of variation of **1**. The second workstation has the **same coefficient of variation** but a production rate of **4 jobs/h**.

Because the second workstation is getting old, it is expected to start failing according to a Poisson process (mean inter-failure time **40 hours**, average repair time **300 minutes**). The production team wants to evaluate the impact of these future failures. Compute:
- a) Line performance in terms of TH, CT, WIP.
- b) Line performance once WS 2 begins to fail.

### Solution

The method is the same as in Exercise 4 (analyse each station with the VUT formula and link the variability), with the addition of the effective-process-time correction of Exercises 1–3 applied to WS 2 in part (b).

For each station: `E[Ts] = 1/(production rate)`; utilization `u = λ·E[Ts]`; `CTq = ((ca² + cs²)/2)·(u/(1 − u))·E[Ts]`; `CT = CTq + E[Ts]`; and the line totals are `CT = CT1 + CT2`, `WIP = λ·CT`, `TH = λ`. Departures from WS 1 are linked to arrivals at WS 2 via `cd² = u²·cs² + (1 − u²)·ca²`. In part (b), WS 2's effective parameters are recomputed with `A = 40/(40 + 5) = 0.889` (repair time 300 min = 5 h), raising both its effective process time and its effective variability `ce²`.

**Results:**

| Scenario              | TH [jobs/h] | CT [h] | WIP [jobs] |
|-----------------------|-------------|--------|------------|
| a) No failures        | 2.875       | 8.89   | 25.56      |
| b) With WS 2 failures | 2.875       | 11.8   | 33.92      |

The future failures of WS 2 leave throughput unchanged (still limited by the arrival rate) but increase the line cycle time from about 8.89 h to about 11.8 h, and the WIP from about 25.56 to about 33.92 jobs — a roughly 33% deterioration caused entirely by the added effective variability and utilization at the second station.

---

*End of document – Variability of processing time and complete-line analysis exercises.*
