# AWS Security & Compliance Audit

## Business Problem
Organizations operating in the cloud frequently have
security misconfigurations that go undetected due to
lack of automated monitoring and compliance checking.
A single misconfiguration can lead to a data breach,
regulatory fine, or ransomware attack. This project
demonstrates a complete security audit methodology
applied to a live AWS environment.

## Architecture
![security-audit-architecture.drawio.png](security-audit-architecture.drawio.png)

## AWS Services Used
- AWS CloudTrail
- AWS Config
- AWS Key Management Service (KMS)
- Amazon EC2
- Amazon EBS
- Amazon S3
- AWS IAM

## Scope of Work
Full security posture assessment across compute,
storage, identity, and logging layers. Evaluated
resource encryption, access controls, audit logging,
and automated compliance monitoring against industry
security frameworks including CIS AWS Foundations
Benchmark, NIST SP 800-53, PCI-DSS, ISO 27001,
and SOC 2.

## Outcomes
- Enabled multi-region CloudTrail across entire account
- Deployed AWS Config with continuous monitoring across
  603 resource types
- Identified unencrypted EBS volume violating NIST,
  PCI-DSS, ISO 27001, SOC 2, and FedRAMP requirements
- Remediated EBS encryption finding same day via
  encrypted snapshot replacement process
- Deployed 5 AWS Config security rules
- Achieved 5/5 compliant rules after remediation
- 100% same-day remediation rate on all findings

## Compliance Frameworks Covered
CIS AWS Foundations Benchmark · NIST SP 800-53 ·
PCI-DSS v4.0 · ISO 27001 · SOC 2 · FedRAMP

## AWS Skills Demonstrated
CloudTrail · AWS Config · KMS Encryption · EBS Volume
Management · IAM · S3 · Security Audit Methodology ·
Compliance Frameworks · Remediation Documentation

## Note
Full audit methodology, security report templates,
and findings documentation are maintained privately
as proprietary business assets.
