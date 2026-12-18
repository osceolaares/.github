# Infrastructure security guidelines

Use MFA, least privilege, and short-lived federated credentials where possible. Keep PKI signing keys and secrets in approved secure systems, not Git. Review CI permissions and pin third-party actions to immutable commit SHAs. Require explicit authorization for production radio, DNS, PKI, VPN, cloud, and identity changes. Maintain restricted recovery procedures and periodically review access.
