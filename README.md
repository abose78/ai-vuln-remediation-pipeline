# AI Vulnerability Remediation Pipeline

A working demo of a DevSecOps idea: scan every commit with **CodeQL**, raise **GitHub Advanced Security** alerts, and (next phase) let **GitHub Copilot** propose fixes as pull requests for a human to review.

The application under test is an unmodified copy of [OWASP Juice Shop](https://github.com/juice-shop/juice-shop), an intentionally insecure web app, so there are always real vulnerabilities to find.

> **Warning:** This code is deliberately vulnerable. Do not deploy it anywhere reachable from the internet.

## What happens on every commit

```mermaid
flowchart LR
    A[Push or pull request] --> B[GitHub Actions: CodeQL scan]
    B --> C[SARIF results uploaded]
    C --> D[Alerts in Security > Code scanning]
    D --> E[Next phase: Copilot Autofix -> fix PR -> human review]
```

1. Any push to any branch, or any pull request, triggers `.github/workflows/codeql.yml`.
2. CodeQL analyzes the JavaScript/TypeScript code with the `security-extended` query suite.
3. Results are uploaded to GitHub and appear as code scanning alerts under the **Security** tab, with severity, rule, file and line.
4. On pull requests, new findings are shown inline on the diff.

## Roadmap

- [x] Vendored Juice Shop as the vulnerable target
- [x] CodeQL scan on every commit and pull request
- [ ] Script that reads the alert report and calls the Copilot Autofix API
- [ ] Automatic fix PR from a chosen branch to a chosen branch
- [ ] Copilot CLI fallback for findings Autofix cannot fix
- [ ] Before/after metrics (alerts opened vs. fixed, time to fix)

## Cost

Everything here runs free: code scanning, CodeQL and classic Copilot Autofix are free on public repositories, and standard GitHub-hosted runners are free for public repos.

## Credits and license

- Application code: [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) by Bjoern Kimminich and contributors (MIT). Original README kept as [`README.juice-shop.md`](README.juice-shop.md).
- Pipeline, workflows and documentation: Arindam Bose.

Released under the [MIT License](LICENSE).
