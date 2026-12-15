# Security Policy

## Our Commitment

Systems Lab takes the security of its projects, infrastructure, and users seriously.

We encourage responsible security research and appreciate reports that help identify and resolve vulnerabilities.

This policy establishes how security issues should be reported and handled across Systems Lab repositories.

Individual repositories may provide additional security requirements or supported versions.

## Supported Projects

Security reports are accepted for actively maintained Systems Lab projects.

The scope and maintenance status of each project should be determined by its repository documentation.

## Reporting a Vulnerability

**Please do not disclose security vulnerabilities through public GitHub Issues, Discussions, pull requests, or other public channels.**

Use GitHub's private vulnerability reporting feature through the affected repository's Security tab, if it is enabled.

If private vulnerability reporting is unavailable, contact the Systems Lab maintainers privately through an appropriate GitHub communication channel.

Do not publish exploit details or sensitive technical information before maintainers have had a reasonable opportunity to investigate.

## What to Include in a Report

When reporting a vulnerability, provide as much of the following information as possible:

- A clear description of the vulnerability.
- The affected repository, component, and version.
- Steps to reproduce the issue.
- The potential security impact.
- Relevant logs, screenshots, or proof-of-concept material, when safe to share.
- Any suggested mitigation or remediation.

Never include real credentials, API keys, private keys, wallet seed phrases, or personal information in a report.

Use sanitized examples and test environments whenever possible.

## Scope of Security Reports

Examples of issues worth reporting include:

- Unauthorized access or privilege escalation.
- Exposure of secrets, credentials, or sensitive information.
- Authentication and authorization weaknesses.
- Insecure API integrations.
- Remote code execution or injection vulnerabilities.
- Unsafe handling of user input or external data.
- Dependency vulnerabilities with a relevant impact.
- Insecure infrastructure, deployment, or configuration practices.

Reports should describe a demonstrable security concern rather than general software bugs or feature requests.

## Response and Disclosure

Systems Lab maintainers will review incoming reports and assess their validity, severity, and potential impact.

Where reasonably possible, maintainers will:

1. Acknowledge receipt of the report.
2. Investigate and reproduce the issue.
3. Determine affected components and potential impact.
4. Develop and validate an appropriate remediation.
5. Coordinate disclosure when the issue has been addressed.

Response times may vary depending on the severity, complexity, and available maintenance resources.

Please allow maintainers reasonable time to investigate before publicly disclosing a vulnerability.

## Security Responsibilities

Contributors and maintainers must:

- Never commit credentials or sensitive production data.
- Use environment variables or approved secret-management mechanisms for sensitive configuration.
- Avoid exposing internal infrastructure details unnecessarily.
- Test security-related changes before merging them.
- Review dependencies and third-party integrations carefully.
- Avoid weakening authentication, authorization, or risk controls without appropriate review.

For projects involving financial operations, automated trading, or blockchain transactions, additional operational safeguards may apply.

## Responsible Disclosure

Systems Lab supports responsible disclosure and good-faith security research.

We ask researchers to:

- Avoid accessing or modifying data that does not belong to them.
- Avoid disrupting services or production infrastructure.
- Avoid exploiting vulnerabilities beyond what is necessary to demonstrate the issue.
- Protect confidential information discovered during research.
- Report findings privately and provide maintainers reasonable time to respond.

## Acknowledgment

We appreciate everyone who helps improve the security and reliability of Systems Lab projects through responsible reporting and collaboration.

**Systems Lab — Engineering · Automation · Intelligent Systems**
