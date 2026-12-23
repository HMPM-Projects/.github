<img src="https://hm-pm.com/logo.png" alt="HMPM Logo" width="350">
https://github.com/HMPM-Projects/.github/blob/main/profile/README.md
Welcome to the official GitHub organization of **HMPM (Heimerle Meule Precious Metals)**.

This organization is the central home for our internal applications, infrastructure as code, and developer platform automation across the HMPM Group.

## Organization & Contacts

**Organization Owners**

<table>
  <tr><td>Atilla &Ouml;zyurt</td><td><a href="mailto:atilla.oezyurt@hm-pm.com">atilla.oezyurt@hm-pm.com</a></td></tr>
  <tr><td>Markus Sch&auml;tzle</td><td><a href="mailto:markus.schaetzle@hm-pm.com">markus.schaetzle@hm-pm.com</a></td></tr>
  <tr><td>Andreas Unselt</td><td><a href="mailto:andreas.unselt@hm-pm.com">andreas.unselt@hm-pm.com</a></td></tr>
</table>

If you have questions about repository access, onboarding, or platform workflows, feel free to reach out.

## Access & SCIM Integration

User accounts and team memberships are synchronized automatically via **Microsoft Entra ID (SCIM)**. Access is governed by role-based group assignments (`az-rbac-github-*`) in our Azure tenant.

Make sure your Entra ID account is assigned to the right team or application group to access the repositories you need.

## Developer Platform & GitOps

New services and routine day-2 operations on our development clusters run through our **Internal Developer Portal (Port.io)** instead of manual deployment work.

- **Self-Service (Port.io):** Scaffold new services, deploy to development clusters, manage secrets, provision PostgreSQL databases, and run day-2 operations directly from the portal.
- **GitOps Delivery:** Changes are built via GitHub Actions and rolled out continuously across `DEV`, `TST`, and `PROD` environments.

## Guidelines

- **Access Control:** All permissions are managed through Microsoft Entra ID groups.
- **Pull Requests & Reviews:** Direct pushes to protected branches are disabled; pull requests and reviews are required for all changes.
- **Code Quality & Security:** Automated checks and SonarCloud quality gates run via GitHub Actions. Never commit plaintext secrets to any repository; use Sealed Secrets or the Port.io secret workflow.
- **Environments:** Changes are validated in `DEV` and `TST` before promoting to `PROD`.
- **Documentation:** Check the `README.md` or `docs/` folder inside each repository, as well as our internal platform documentation in Microsoft Loop.

## Additional Information

This organization is part of our ongoing digital platform strategy. We value clear ownership, automation, and secure engineering practices.

**Last updated:** _December 2026_
