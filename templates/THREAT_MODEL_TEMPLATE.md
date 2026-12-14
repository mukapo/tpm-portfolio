# STRIDE Threat Model: [System / Product Name]

## 1. System Scope & Trust Boundaries
- **Critical Assets to Protect:** (e.g., Live ingest keys, DRM license keys, subscriber PII, MCR control APIs).
- **Trust Boundaries:**
  1. Public Internet <-> Edge / API Gateway
  2. Control Plane <-> Data/Media Plane
  3. Internal Operators <-> Privileged Admin Actions

## 2. STRIDE Threat Matrix

| Category | Threat Scenario | Attack Vector | Likelihood | Impact | Risk Level | Mitigation Control |
|---|---|---|---|---|---|---|
| **S**poofing | | | | | | |
| **T**ampering | | | | | | |
| **R**epudiation | | | | | | |
| **I**nformation Disclosure | | | | | | |
| **D**enial of Service | | | | | | |
| **E**levation of Privilege | | | | | | |

## 3. Product vs. Security Trade-off Notes
*How do we enforce these controls without breaking user experience or live operational SLAs?*
- Example: Using short-lived hardware-backed tokens instead of repeated interactive MFA prompts during live on-air emergencies.

## 4. Incident Response & Detection Playbook
- **Detection Signal:** What metric/log triggers an alert?
- **Automated Action:** Quarantine / Failover / Token Revocation.
- **Human Escalation:** Who gets paged and what is the target MTTR?
