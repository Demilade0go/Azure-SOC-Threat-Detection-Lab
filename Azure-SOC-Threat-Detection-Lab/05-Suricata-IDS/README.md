# Suricata IDS

## Purpose
Suricata passively analyses mirrored traffic and emits alerts, flows and protocol metadata. Unlike an inline IPS, this sensor does not prevent attacks.

## Installation and configuration
On the sensor: `sudo apt update && sudo apt install -y suricata jq tcpdump`. Record `suricata --build-info`. Run `sudo suricata-update` to obtain rules. Back up `/etc/suricata/suricata.yaml`, then merge the relevant settings from `suricata-settings.example.yaml` into the existing configuration (not a full replacement). Set HOME_NET to your actual monitored subnet. Configure the packaged service to capture on `vxlan0` after the interface exists. Inspect `systemctl cat suricata` and any distribution-specific defaults; ensure the actual service invocation selects the intended capture mode/interface.

Validate configuration: `sudo suricata -T -c /etc/suricata/suricata.yaml`. Restart the service after successful validation. Check `sudo systemctl status suricata` and `sudo journalctl -u suricata -n 50`.

## Evidence
Inspect `sudo tail -n 30 /var/log/suricata/eve.json | jq -c 'select(.event_type=="alert")'`. Verify traffic/flow events even when no alert fires. Record rule version, signature IDs, capture interface and actual observed results.

**Implementation results:**
- Suricata version: 6.0.4.
- Rule source: Emerging Threats; 53,540 enabled rules.
- Capture interface: `vxlan0`.
- HOME_NET: `10.0.1.0/24`.
- Custom HTTP detection successfully generated an alert using signature ID `1000001`.
- HTTP traffic inspection and flow logging were verified in EVE JSON.
- Suricata service confirmed active after configuration validation.
