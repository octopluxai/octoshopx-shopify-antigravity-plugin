# Contributing

Keep this bundle limited to the public connector and neutral merchant workflows. Do not add credentials, private application code, telemetry, automatic purchases, or promotional requirements to skills.

Use a branch and pull request. Describe the merchant behavior, evidence and validation. Test skill instructions on read-only examples; never exercise a merchant write without authorization. Run `agy plugin validate --strict` from this folder with a compatible Antigravity CLI. A structural check is not a substitute for that validator or an actual OAuth installation test.

Report suspected security issues privately to the repository maintainer through GitHub security reporting if enabled; do not include real tokens or merchant data in a public issue.
