# gcp-linux-splunk-security-lab
End-to-end CIS Linux hardening, DevSecOps CI/CD security pipeline, and Splunk threat detection lab on Google Cloud Platform.
# GCP Linux Hardening, DevSecOps & Splunk Detection Lab

An end-to-end cloud security engineering lab built on Google Cloud Platform (`europe-west1`), integrating CIS baseline hardening on Rocky Linux, automated CI/CD container vulnerability gates, real-time Splunk SIEM log ingestion, and serverless incident containment.

## Architecture Overview

1. **Infrastructure & CIS Linux Hardening:** Rocky Linux compute instance hardened with SELinux (`Enforcing`), SSH key-only authentication, restrictive `firewalld` (`public` zone), and automated security patching (`dnf-automatic`).
2. **DevSecOps CI/CD Pipeline:** Automated Docker image builds via Google Cloud Build, pushed to Artifact Registry with vulnerability scanning gates blocking `CRITICAL` CVEs prior to Cloud Run deployment.
3. **SIEM Telemetry & Threat Hunting:** Real-time forwarding of Linux authentication logs (`/var/log/secure`) and GCP Cloud Audit Logs into Splunk Enterprise for SPL detection and alerting.
4. **Automated Incident Response (SOAR):** Splunk webhook alerts connected to a serverless Cloud Run function to automatically block malicious source IPs in GCP VPC firewall rules.

## Lab Progress Log

* **Phase 1 (Completed):** Provisioned `rocky-lab-01` in `europe-west1`, audited default security posture, switched `firewalld` from `trusted` to `public`, verified SELinux `Enforcing`, and enabled `dnf-automatic` security updates.
* **Phase 2 (In Progress):** Configuring Splunk Enterprise ingestion for Linux `/var/log/secure` and GCP Cloud Audit Logs.
* **Phase 3 (Planned):** Building the Cloud Build + Artifact Registry CVE scanning pipeline.
* **Phase 4 (Planned):** Deploying the Splunk-to-Cloud-Run automated firewall containment webhook.
