# Compliance Strategy — Code-Based Automation

**Scope:** Python automations across TechFlow’s business units handling operational data and limited personal data.

---

## 1) Regulatory Landscape (context-aware)

- **NIST SP 800-53 Rev. 5**: control catalog for security/privacy (U.S. federal baseline; widely adopted). (NIST, 2020)
- **ISO/IEC 27001:2022**: ISMS requirements for continual improvement and risk management. (ISO, 2022)
- **GDPR**: principles (Art. 5) and security of processing (Art. 32) when EU personal data is involved. (GDPR, 2016/2018)
- **NHS DSP Toolkit** (if processing NHS data or working with UK health orgs): assurance against the National Data Guardian standards. (NHS, n.d.)

---

## 2) Privacy-by-Design Telemetry

- **Data minimization:** log only what is necessary for operability (Art. 5(1)(c)).  
- **Integrity & confidentiality:** encrypt at rest/in transit; access scoped per role (Art. 5(1)(f), Art. 32).  
- **Pseudonymization:** store hashes/tokens instead of identifiers in logs; maintain mapping in a restricted vault (Art. 32).  
- **Retention limits:** rotate and expire logs per policy; default 90–180 days unless legal hold (Art. 5(1)(e)).

---

## 3) Risk → Mitigation → Evidence Mapping

| Risk | Mitigation | Evidence / How to Prove |
|---|---|---|
| Secrets exposure in code | Use vault; prohibit plaintext secrets; pre-commit scanning | Repo history clean; CI scan reports; vault access logs |
| PII in logs | Redaction at source; schema requires `pii_redacted=true`; hashing | Sample logs; unit tests for redaction; lint rules |
| Unapproved production change | Protected branches, CODEOWNERS, required checks | PR review records; branch protection settings |
| Incomplete audit trail | Append-only logs; centralized storage; time sync | Log retention config; SIEM snapshots |
| Weak access controls | Principle of least privilege; periodic access reviews | IAM policies; quarterly review sign-offs |
| Dependency vulnerabilities | `pip-audit` in CI; pinned versions; timely upgrades | CI reports; changelog entries |
| Failed recovery/DR | Documented RPO/RTO; regular restore tests | DR test reports; runbook links |
| Monitoring gaps | Golden signals; SLOs; alert tests | Grafana dashboards; alert test screenshots |

---

## 4) Process Controls

- **Change control:** PR approvals by code owners; emergency change log with post-approval.  
- **Secure SDLC:** threat modeling for new workflows; security checklist in PR template.  
- **Incident response:** classify severity; 72-hour breach notification workflow for jurisdictions that require it.  
- **Training & awareness:** annual secure coding + data handling for all contributors.  

---

## 5) Evidence Collection & Retention

- **Structured logs:** JSON with run IDs and redaction flags.  
- **Git & CI:** immutable history (signed commits/tags), CI run artifacts.  
- **Config snapshots:** IaC state and environment config hashes per release.  
- **Audits:** quarterly control testing and risk register updates.

---

## 6) Implementation Steps

1. Approve policies: logging schema, secrets, retention, access reviews.  
2. Configure GitHub protections and CODEOWNERS; enable required checks.  
3. Add redaction utilities; unit tests asserting no PII in logs.  
4. Wire Prometheus metrics; define SLOs and alerts; create runbooks.  
5. Stand up vault; rotate secrets and document process.  
6. Establish evidence store and quarterly audit cadence.  

---

## References

- GDPR. (2016/2018). *General Data Protection Regulation — Articles 5 & 32*. https://gdpr-info.eu/  
- ISO. (2022). *ISO/IEC 27001:2022 — Information security management systems*. https://www.iso.org/standard/27001  
- NHS. (n.d.). *Data Security and Protection Toolkit*. https://www.dsptoolkit.nhs.uk/  
- NIST. (2020). *Security and Privacy Controls for Information Systems and Organizations (SP 800-53 Rev. 5)*. https://doi.org/10.6028/NIST.SP.800-53r5
