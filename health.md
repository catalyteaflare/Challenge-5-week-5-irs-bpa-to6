# Is the endpoint answering? (part 4)

Read these from **Serving > trainer-case-selection > Metrics**, with the time range set to cover your burst (cell 11 prints when it started and ended, in UTC: right after the burst, **Last 30 mins** covers it). Hover over a point to read its value. `calls.json`, written by cell 11, keeps your twenty calls and what came back.

The endpoint is shared and its charts may not show your broken calls: `calls.json` is the record of your own failures.

| Number | Value | Unit |
|---|---|---|
| Request rate (chart: Response rate) | 0.6 | per second |
| Error rate (chart: Response error rates; add the 4XX and 5XX lines) | 0.035 | per second |
| Latency P50 (chart: Latency, p50) | 27 | ms |
| Latency P99 (chart: Latency, p99) | 29  | ms |

Failures I caused on purpose: 3 calls were broken (calls 4, 11, and 17)

Share of my unbroken calls that failed: 0%

Is the endpoint answering as it should, against the limits in README.md? Write yes or no after "Verdict:".

Verdict: Yes

Why: The endpoint is answering as it should. The health limits are no more than 15% of your own unbroken calls fail;
P99 latency under 30,000 ms. We have 0% of our unbroken calls failing (and the broken calls are our own), and P99 is at around 30 ms, well below the allowed 30,000 ms.
