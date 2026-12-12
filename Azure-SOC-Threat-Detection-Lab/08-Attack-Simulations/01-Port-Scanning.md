# Network port scanning

## Objective

Assess visibility and detection quality for this authorised lab scenario by generating controlled network scanning traffic and validating its visibility across Suricata and Microsoft Sentinel.

## MITRE ATT&CK

T1046 – Network Service Discovery. This mapping is provisional and depends on observed behaviour and adversary context.

## Tool

Nmap.

## Procedure

1. Confirm the target is the private lab application and document scope.
2. Record UTC start time and establish a normal traffic baseline.
3. Run a small authorised scan of several approved ports on the private Juice Shop VM.
4. Record end time, inspect local EVE events and query the workspace.
5. Compare with [SOC-001](../09-Detection-Engineering/Analytics-Rules/SOC-001.md).

## Expected telemetry

Distinct destination ports contacted from one source IP address. Suricata flow events may be generated, and a scan-related signature may fire depending on the detection rules and observed traffic.

## Validation and response

Correlate source, destination, timestamps, flow ID and signature if available. Check whether an alert and incident were created; record their absence or any false positives. Investigate before containment; do not automatically block solely because of a signature.

## Actual results

**Test date:** December 12, 2026

**Test time:** Approximately 07:22 UTC.

**Source:** `vm-soc-scanner` (10.0.2.5).

**Destination:** `vm-juice-shop` (10.0.1.4).

**Tool version:** Nmap 7.80.

**Scan command:**

    sudo nmap -sT -Pn -p 22,80,443,3000,8080 10.0.1.4

**Observed port states:**

| Port | State |
|---|---|
| 22/tcp | Open |
| 80/tcp | Closed |
| 443/tcp | Closed |
| 3000/tcp | Open |
| 8080/tcp | Closed |

**Telemetry and detection results:**

- VXLAN packet capture recorded 14 packets, with zero packets dropped by the kernel.
- Suricata generated flow events for the scanner traffic.
- Microsoft Sentinel successfully ingested 5 flow records into the `suricata_CL` table.
- No matching Suricata alert events were found.
- No Sentinel incident was created.

**Classification:** Network scanning activity observed through network flow telemetry. No corresponding Suricata alert or Sentinel incident was generated.

**Limitations:**

The exercise demonstrated successful network traffic visibility and Sentinel log ingestion but did not demonstrate alert generation or incident creation.

The baseline timestamp from the initial December 10 test was not a fresh baseline for the successful December 12 retest.
