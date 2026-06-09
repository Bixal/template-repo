# Project Title

<!-- What's this project about? Who is it for? -->
A {{ FRAMEWORK }} project for {{ AUDIENCE }} that does {{ PURPOSE }}.

<!-- 
Example: 
A Drupal 10 site for HUD (Housing and Urban Development) includes: Housing Counselor certification training, exam management, and accessible learning resources.
-->

## Accessibility

Our baseline is section 508 and WCAG AA 2.2+.

## Security

Security information and requirements.

## Getting Started

Instructions on what you need to get your project setup locally. To get a local working copy you'll need:

### Prerequisites


- Node LTS (_See .nvmrc for specific version_)
- npm or pnpm
- php@8.4
- Docker
- [Lando](https://lando.dev/) or [DDEV](https://ddev.com/)

### Setup

1. Clone the repo
    ```bash
    git clone {{ REPO }}
    ```
1. Etc.
1. Etc.

## Git Workflow

### Branch Naming Convention

Use the following naming for your git branches:

```bash
feature/{{ PROJECT_ABBREVIATION }}-{{ ISSUE_NO }}-{{ LOWER_CASE_DESCRIPTION }}
```

**Example**

```bash
feature/BSD-64-robo-validate
```

#### Commit Style

> [!NOTE]
> Needs team agreement.

```bash
BSD fixes #64: Fixed coding standards issues.
```

The following keywords are also acceptable:

- `close`, `closes`, `closed`
- `fix`, `fixes`, `fixed`
- `resolve`, `resolves`, `resolved`

**Example**

```bash
BSD closes #64: Fixed coding standards issues.
```

---

## References

- Bixal website readme: https://github.com/Bixal/bixal-site-drupal/edit/develop/README.md
- Next.js + Storybook + USWDS Starter: https://github.com/Bixal/bx-nextjs-storybook-uswds
- Best-README-Template: https://github.com/othneildrew/Best-README-Template
