<img src="https://hm-pm.com/logo.png" alt="HMPM Logo" width="350">

Welcome to the official GitHub organization of **HMPM (Heimerle Meule Precious Metals)**.

This organization is the central home for our internal applications, infrastructure as code, CI/CD pipelines, and developer platform automation across the HMPM Group.

## Organization & Contacts

**Organization Owners**

<table>
  <tr><td>Atilla &Ouml;zyurt</td><td><a href="mailto:atilla.oezyurt@hm-pm.com">atilla.oezyurt@hm-pm.com</a></td></tr>
  <tr><td>Markus Sch&auml;tzle</td><td><a href="mailto:markus.schaetzle@hm-pm.com">markus.schaetzle@hm-pm.com</a></td></tr>
  <tr><td>Andreas Unselt</td><td><a href="mailto:andreas.unselt@hm-pm.com">andreas.unselt@hm-pm.com</a></td></tr>
</table>

If you have questions about repository access, onboarding, or platform workflows, feel free to reach out.

## Access & SCIM Integration

User accounts and team memberships are synchronized automatically via **Microsoft Entra ID (SCIM)**. Access to repositories and platform tools is governed by role-based group assignments (`az-rbac-github-*` and corresponding team groups) in our Azure tenant.

If you are missing access to a repository or team, please make sure your Entra ID account is assigned to the right group or contact one of the organization owners above.

## Internal Developer Platform (Port.io)

We use **Port.io** as our central Internal Developer Portal so teams can ship and operate their services with as little friction as possible.

- **Service Catalog & Ownership:** Every service is tracked in Port with clear team ownership, live deployment status, monitoring links, and quality scorecards.
- **Self-Service on Development Clusters:** Teams can scaffold new services, deploy new image versions, adjust resources or replicas, manage configuration and encrypted secrets, provision PostgreSQL databases, and configure routing or service-to-service access directly from Port.
- **GitOps Under the Hood:** Every self-service action triggers an automated GitHub workflow rather than manual cluster changes. Changes are versioned, auditable, and rolled out automatically. Many actions also support dry runs so you can preview changes before applying them.
- **Guardrails & Approvals:** Self-service actions are scoped to each team's own services and restricted to development environments. Promotions to `TST` and `PROD`, as well as sensitive changes, always go through review and explicit approval.

## How We Work & Guidelines

- **Pull Requests & Code Review:** Direct pushes to protected branches are disabled. All changes go through pull requests and peer review.
- **CI/CD & Quality Gates:** Builds, automated tests, and SonarCloud quality checks run via GitHub Actions. Keep builds green before requesting a merge.
- **Secrets & Security:** Never commit plaintext secrets, tokens, or passwords to any repository. Use our secret management workflows in Port.io or encrypted Sealed Secrets instead.
- **Staged Rollouts:** Changes are developed and tested in `DEV`, validated in `TST`, and only then promoted to `PROD`.
- **Documentation:** Keep a clear `README.md` (and `docs/` folder where helpful) in every repository. General platform guides, onboarding instructions, and Port.io documentation are maintained in our internal Microsoft Loop workspace.

## Additional Information

This organization is part of our ongoing digital platform strategy and evolves continuously. We value clear ownership, automation, transparency, and secure engineering practices.

**Last updated:** _December 2026_
