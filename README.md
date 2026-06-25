# Security PoC: workflow_run Artifact Poisoning

Demonstrates the vulnerability in `microsoft/fluentui` where an unprivileged
fork PR can poison an artifact that a privileged `workflow_run` workflow deploys
to Microsoft Azure Blob Storage with OIDC credentials.
