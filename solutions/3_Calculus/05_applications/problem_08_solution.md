# Problem 8. Number of Requests Handled by a Server

## Problem

The rate at which requests arrive at a server during the first five minutes is

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>r(t) = 100 + 20t     requests per minute,     0 ≤ t ≤ 5</strong></div>

1. Compute the total number of requests that arrived during this time.
2. Compute the average incoming request rate over this interval.
3. Compare the average rate with r(0) and r(5).

---

## Solution

### 1. Compute the total number of requests

The total number of requests is the integral of the arrival rate over time:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>R = ∫₀⁵ (100 + 20t) dt</strong></div>

An antiderivative is 100t + 10t². Therefore,

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>R = [100t + 10t²]₀⁵</strong></div>

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>R = 500 + 250 = 750 requests</strong></div>

### 2. Compute the average arrival rate

The average rate over an interval is the total accumulated quantity divided by the length of the interval:

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>r average = 750 / 5 = 150 requests per minute</strong></div>

### 3. Compare with the endpoint rates

At the beginning,

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>r(0) = 100 requests per minute</strong></div>

At the end,

<div align="center" style="margin:16px 0; font-size:1.08em;"><strong>r(5) = 100 + 20 × 5 = 200 requests per minute</strong></div>

The average rate is 150 requests per minute, exactly halfway between 100 and 200. This happens because the rate is a linear function and increases uniformly over the interval.

### Final result 

- **Total requests:** 750.
- **Average arrival rate:** 150 requests per minute.
- **Initial rate:** 100 requests per minute.
- **Final rate:** 200 requests per minute.

---

**Conclusion:** The result has been checked using the mathematical conditions stated in the problem.
