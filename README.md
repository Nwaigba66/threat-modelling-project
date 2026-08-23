# Hardware/Software Threat Model

![Docs Quality Check](https://github.com/Nwaigba66/threat-modelling-project/actions/workflows/ci.yml/badge.svg?branch=master)
[![IEC 62443-4-1 Supply Chain & SCA](https://github.com/Nwaigba66/threat-modelling-project/actions/workflows/security-ci.yml/badge.svg?branch=master)](https://github.com/Nwaigba66/threat-modelling-project/actions/workflows/security-ci.yml)

This repository demonstrates a **Docs-as-Code** approach to threat modeling for embedded hardware targets. It models the **congatec COM-HPC Mini** ecosystem across four core trust boundaries.

## System Threat Model Diagram

![congatec COM-HPC Mini Threat Model](./docs/security/dfd-diagram.png)

---

## Threat Matrix & Compliance Framework

For the complete STRIDE threat analysis mapped against **OWASP ASVS**, **NIST SP 800-53/161**, **ISO/IEC 27001**, and **IEC 62443**, view the full document:
[`docs/security/stride-matrix.md`](./docs/security/stride-matrix.md)

---

## 🛡️ DevSecOps & Supply Chain Governance (EU CRA / NIST SP 800-161 / IEC 62443)

| Control | Framework Standard | Implementation / Tooling | Verification Status | Artifact Link |
| :--- | :--- | :--- | :--- | :--- |
| **Software Composition Analysis (SCA)** | **IEC 62443-4-1** (Vulnerability Mgmt) | Trivy Vulnerability Scanner | `Passing (SARIF Uploaded)` | [GitHub Security Tab](../../security/code-scanning) |
| **Software Bill of Materials (SBOM)** | **EU Cyber Resilience Act (Art. 10)**<br>NIST SP 800-161 (SR-3) | CycloneDX v1.5 JSON via Trivy | `Passing (Automated)` | [CI Build Artifacts](../../actions/workflows/security-ci.yml) |
| **Vulnerability Attestation (VEX)** | **EU Cyber Resilience Act (Art. 11)**<br>IEC 62443-4-1 (SM-4) | OpenVEX Schema v0.2.0 | `Applied (Trivy Filter)` | [`docs/security/cgos-vex.openvex.json`](./docs/security/cgos-vex.openvex.json) |
| **Hardware DMA Isolation** | **IEC 62443-4-2 (CR 1.1)**<br>NIST SP 800-53 (AC-3/SC-7) | Intel VT-d / Hardware IOMMU | `Mitigated (THR-01)` | [`docs/security/stride-matrix.md`](./docs/security/stride-matrix.md) |

---

## CI/CD Validation

This repository includes automated GitHub Actions workflows:

* **`.github/workflows/ci.yml`**: Validates Markdown quality/syntax and executes local acceptance test scripts located in `src/`.
* **`.github/workflows/security-ci.yml`**: Runs Trivy Software Composition Analysis (SCA), generates CycloneDX SBOMs, applies OpenVEX mitigation statements, and uploads SARIF security alerts under **EU Cyber Resilience Act**, **IEC 62443-4-1**, and **NIST SP 800-161** guidelines.

---

## Local Execution

You can run the driver permission test script locally on Linux:

```bash
chmod +x src/cgos_access_check.sh
./src/cgos_access_check.sh
