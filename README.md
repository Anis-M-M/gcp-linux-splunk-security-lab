# GCP Linux Hardening, DevSecOps & Splunk Detection Lab

An end-to-end cloud security engineering lab built on Google Cloud Platform (`europe-west1`), integrating CIS baseline hardening on Rocky Linux 10, containerized Splunk Enterprise SIEM telemetry, automated CI/CD container vulnerability gates, and serverless incident containment.

## Architecture Overview

```text
+-----------------------------------+        Private VPC (10.132.0.0/20)        +-----------------------------------+

|           rocky-lab-01            |           TCP Port 9997 (Splunk)          |          splunk-siem-01           |
|  - Rocky Linux 10 (CIS Hardened)  | ----------------------------------------> |  - Rocky Linux 10 (e2-medium)     |
|  - SELinux Enforcing + ACLs       |        /var/log/secure (linux_secure)     |  - Podman + Splunk Enterprise     |
|  - Splunk Universal Forwarder     |                                           |  - SPL2 Threat Hunting & Alerts   |
+-----------------------------------+                                           +-----------------------------------+
```

1. **Infrastructure & CIS Linux Hardening:** Rocky Linux 10 compute instance hardened with SELinux (`Enforcing`), SSH key-only authentication, restrictive `firewalld` (`public` zone), POSIX file ACLs (`setfacl`), and automated daily security patching (`dnf-automatic`).
2. **SIEM Telemetry & Threat Hunting:** Containerized Splunk Enterprise (`splunk-siem-01`) ingesting real-time `/var/log/secure` authentication and privilege-escalation events via Splunk Universal Forwarder (`rocky-lab-01`) over internal VPC networking (`10.132.0.5:9997`).
3. **DevSecOps CI/CD Pipeline (Planned):** Automated Docker image builds via Google Cloud Build, pushed to Artifact Registry with vulnerability scanning gates blocking `CRITICAL` CVEs prior to Cloud Run deployment.
4. **Automated Incident Response / SOAR (Planned):** Splunk webhook alerts connected to a serverless Cloud Run function to automatically block malicious source IPs in GCP VPC firewall rules.

---

## Phase 1: Cloud Provisioning & CIS Linux Hardening (`rocky-lab-01`)

Provisioned a Rocky Linux 10 VM in `europe-west1` and applied baseline OS security controls:

* **Firewall Lockdown:** Migrated the primary network interface (`eth0`) from the permissive `trusted` zone to the restrictive `public` zone:
  ```bash
  sudo firewall-cmd --zone=public --change-interface=eth0 --permanent
  sudo firewall-cmd --set-default-zone=public
  sudo firewall-cmd --reload
  sudo firewall-cmd --get-active-zones
  ```
* **Mandatory Access Control:** Verified SELinux remained active in `Enforcing` mode (`getenforce`).
* **SSH Hardening:** Confirmed root login disabled (`permitrootlogin no`) and password authentication disabled (`passwordauthentication no`) via `sudo sshd -T`.
* **Automated Security Patching:** Installed and enabled `dnf-automatic` (`apply_updates = yes`, `upgrade_type = security`) via `sudo systemctl enable --now dnf-automatic.timer`.

---

## Phase 2: Containerized Splunk SIEM & Log Ingestion (`splunk-siem-01` -> `rocky-lab-01`)

Deployed a two-node telemetry pipeline over Google Cloud's private VPC network:

* **Splunk Enterprise Deployment (`splunk-siem-01`):** Provisioned an `e2-medium` Rocky Linux 10 instance (`10.132.0.5`), configured GCP VPC ingress for Splunk Web (`TCP/8000`), and launched Splunk Enterprise via Podman:
  ```bash
  sudo dnf install -y podman
  sudo podman run -d --name splunk \
    -p 8000:8000 -p 9997:9997 \
    -e SPLUNK_GENERAL_TERMS=--accept-sgt-current-at-splunk-com \
    -e SPLUNK_START_ARGS=--accept-license \
    -e SPLUNK_PASSWORD=<REDACTED> \
    docker.io/splunk/splunk:latest
  ```
* **Least-Privilege Log Access & Forwarder (`rocky-lab-01`):** Applied a targeted POSIX ACL (`setfacl`) so the unprivileged Splunk container user (`UID 41812`) could read `/var/log/secure` without weakening file ownership:
  ```bash
  sudo dnf install -y podman acl
  sudo setfacl -m u:41812:r /var/log/secure
  ```
* **Universal Forwarder Configuration:** Configured `inputs.conf` (`[monitor:///var/log/secure]`, `sourcetype = linux_secure`) and `outputs.conf` (`server = 10.132.0.5:9997`), then validated live ingestion in Splunk Search:
  ```spl
  from main where sourcetype="linux_secure"
  ```

### Engineering Troubleshooting Notes
* **OS Stability:** Encountered a `sudo-rs` compatibility defect in bleeding-edge Ubuntu 26.x cloud images; standardized both nodes on Rocky Linux 10 to maintain consistent `sudo`, SELinux, and Podman behavior.
* **SELinux & Container Permissions:** Resolved `Permission denied` errors on `0600` root-owned `/var/log/secure` by combining `--security-opt label=disable` on the read-only volume mount with `setfacl -m u:41812:r /var/log/secure`.

---

## Lab Roadmap

* [x] **Phase 1:** Provision `rocky-lab-01` and apply CIS Linux baseline hardening
* [x] **Phase 2:** Deploy Splunk Enterprise (`splunk-siem-01`) and ingest `/var/log/secure` telemetry
* [ ] **Phase 3:** Build Cloud Build + Artifact Registry CVE scanning CI/CD pipeline
* [ ] **Phase 4:** Deploy Splunk-to-Cloud-Run automated firewall containment webhook
