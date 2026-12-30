# Project NUSA security policy

## Reporting a vulnerability

Report suspected vulnerabilities to the maintainers of the affected repository.
If private vulnerability reporting is available, open the repository's
**Security** tab and select **Report a vulnerability**. Otherwise, use the
private security contact documented by that repository, if provided.

Keep vulnerability details out of public issues, discussions and pull requests.
Private reports are welcome even where external pull requests are closed.

Include the following where possible:

- The affected repository, commit or version, component, and relevant configuration.
- Steps to reproduce the issue, preferably with a minimal example using synthetic data.
- The expected behaviour, actual behaviour, and potential security impact.
- Any access or permissions needed to reproduce the issue.
- Sanitised logs or screenshots that help explain the problem.

Leave out live credentials and personal or confidential data. Test only in
environments you own or have permission to assess. If you used automated tools,
verify the result and explain how it can be reproduced.

## Version scope and report handling

Check the affected repository for its supported versions and maintenance
guidance. Include the affected revision and whether the issue also occurs on the
current default branch, if known.

Maintainers may request additional information and will coordinate disclosure
where possible. Please allow time for assessment and remediation before
publishing technical details. Response and fix times depend on the affected
project. Send general questions and ordinary bug reports through the repository's
documented feedback channel.
