# Repeated TCP 3000 probing

## Objective
Assess visibility and detection quality for this authorised lab scenario.

## MITRE ATT&CK
T1046 (context dependent). This mapping is provisional and depends on observed behaviour and adversary context.

## Tool
Curl (approved test client).

## Procedure
1. Confirm the target is the private lab application and document scope.
2. Record UTC start time and a normal traffic baseline.
3. Generate repeated separate connection attempts to the private Juice Shop service, using a bounded test window.
4. Record end time, inspect local EVE events and query the workspace.
5. Compare with [SOC-002](../09-Detection-Engineering/Analytics-Rules/SOC-002.md).

## Expected telemetry
Repeated distinct flows to TCP 3000; not conventional multi-port scanning.

## Validation and response
Correlate source, destination, timestamps, flow ID and signature if available. Check whether an alert and incident were created; record absence or false positives. Investigate before containment; do not automatically block solely because of a signature.

## Actual results
On 12 December 2026, between 13:04:09 UTC and 13:04:28 UTC, 10 separate HTTP connection attempts were made from the scanner (10.0.2.5) to the Juice Shop application (10.0.1.4) over TCP port 3000. All 10 requests returned HTTP 200.

Suricata recorded 10 HTTP events and generated one alert: `ET POLICY POSSIBLE Web Crawl using Curl` (SID 2002825), categorised as Attempted Information Leak, with severity 2. The alert action was allowed.

The events were successfully ingested into Microsoft Sentinel. No Sentinel incident was created for the test.

Classification: Repeated TCP 3000 connections were successfully observed, and a Curl-related Suricata alert was generated and ingested into Sentinel without an associated Sentinel incident.

Limitations: The test was authorised lab activity. The Curl-related signature does not, by itself, establish malicious activity.
