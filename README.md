# EF Deploy – Release Guide

## Release Process

Follow these steps to create and publish a new release.

### 1. Navigate to the Frappe Docker Directory

```bash
cd /home/caf-server/frappe_docker
```

### 2. Run the Deployment Release Script

```bash
bash ./caf-deploy-github-docker-image.sh
```

### 3. Select the Release Type

The script displays the current version and asks you to select the release type.

**Example:**

```text
==========================================
        SELECT RELEASE TYPE
==========================================

Current version: v2.0.14

1) PATCH  - Fix existing issues.
2) MINOR  - Add new features.
3) MAJOR  - Change core functionality.

Select (1/2/3):
```

Choose the appropriate release type:

| Option | Release Type | When to Use | Example |
|---|---|---|---|
| 1 | PATCH | Fix existing issues | v2.0.14 → v2.0.15 |
| 2 | MINOR | Add new features | v2.0.14 → v2.1.0 |
| 3 | MAJOR | Change core functionality | v2.0.14 → v3.0.0 |

### 4. Confirm Release Creation

After selecting the release type, the script asks for confirmation.

```text
Create and push this release? (y/N):
```

Enter:

```text
y
```

The script will proceed with the release creation and push process.

## Example: Complete Release Session

```bash
cd /home/caf-server/frappe_docker

bash ./caf-deploy-github-docker-image.sh
```

```text
Current version: v2.0.14

1) PATCH  - Fix existing issues.
2) MINOR  - Add new features.
3) MAJOR  - Change core functionality.

Select (1/2/3): 1

Create and push this release? (y/N): y
```

**Result:** A PATCH release is selected, using `v2.0.14` as the starting version.

---

## Release Versioning

This project follows Semantic Versioning:

```text
MAJOR.MINOR.PATCH
```

- **MAJOR:** Breaking or significant core functionality changes.
- **MINOR:** New features and backward-compatible enhancements.
- **PATCH:** Bug fixes and minor corrections.
