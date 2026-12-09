# Microsoft Sentinel log ingestion

## Portal implementation

1. Create a Log Analytics workspace and onboard it to Microsoft Sentinel.

2. Install Azure Monitor Agent (AMA) on the Suricata sensor VM with a system-assigned managed identity. Confirm extension provisioning and verify that the agent service is active.

3. Create a custom table `suricata_CL` with `TimeGenerated` (datetime) and `RawData` (string). Suricata EVE JSON records are stored as text and parsed at query time using KQL.

4. Create a Custom Text Logs Data Collection Rule (DCR) targeting `/var/log/suricata/eve.json` on Linux. Configure the timestamp format as ISO 8601, use `source` as the pass-through transformation, and direct the output to `suricata_CL`. A Data Collection Endpoint (DCE) was not required.

5. Associate the DCR with `vm-suricata-ids`. Verify DCR provisioning, AMA health and log collection. Generate known lab traffic and confirm that Suricata events reach the Log Analytics workspace.

## Transformation

Custom Text Logs were used instead of Custom JSON Logs because Suricata EVE records contain nested JSON objects. The original records are preserved in the `RawData` column without flattening their nested fields during ingestion.

The DCR uses the following pass-through transformation:

    source

Nested JSON fields are extracted at query time using:

    | extend Event = parse_json(RawData)

The deployed stream declaration includes `TimeGenerated`, `RawData`, `FilePath` and `Computer`. The custom table stores `TimeGenerated` and `RawData`.

## Validation

Run `log-validation.kql` to inspect collected Suricata events and compare timestamps and source/destination values with the original EVE records.

Use the following query to verify that Suricata alert events are available in Log Analytics:

    suricata_CL
    | extend Event = parse_json(RawData)
    | where tostring(Event.event_type) == "alert"
    | project
        TimeGenerated,
        SrcIP = tostring(Event.src_ip),
        DestIP = tostring(Event.dest_ip),
        Signature = tostring(Event.alert.signature),
        HTTPMethod = tostring(Event.http.http_method),
        HTTPStatus = toint(Event.http.status)
    | order by TimeGenerated desc

The HTTP HEAD request to Juice Shop successfully generated the expected Suricata alert with HTTP status `200`. Subsequent records were also received, confirming continued ingestion.

Verify that the AMA service is active and its extension provisioning state is `Succeeded`. Inspect the Suricata log rotation configuration to confirm that `eve.json` is covered. An actual post-rotation ingestion test was not performed.

The Analytics table plan was selected to support scheduled analytics compatibility.

Reference: [Custom Text Logs](https://learn.microsoft.com/en-us/azure/azure-monitor/vm/data-collection-log-text).
