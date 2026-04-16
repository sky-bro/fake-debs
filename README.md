# Fake Deb Package Generator

Use GitHub Action to automatically generate fake `.deb` packages via [equivs](https://github.com/Yanik39/Equivs). Fake packages are useful for satisfying dpkg/apt dependency requirements when you have custom-built software that doesn't come from Debian/Ubuntu repositories.

## Usage

### 1. Configure Packages

Edit `packages.yaml` to define the fake packages you want:

```yaml
packages:
  - name: fake-python3
    version: "3.9.0"
    provides: python3, python3-minimal
    architecture: all
    description: "Fake python3 package to satisfy dependencies"
```

**Fields:**

| Field        | Required | Default                                      |
| ------------ | -------- | -------------------------------------------- |
| `name`       | Yes      | N/A (package name)                           |
| `version`    | No       | `1.0`                                        |
| `provides`   | No       | (empty)                                      |
| `architecture`| No      | `all`                                        |
| `section`    | No       | `misc`                                       |
| `priority`   | No       | `optional`                                   |
| `description`| No       | `Fake package to satisfy dependencies`       |

### 2. Trigger Build

Go to **Actions** → **Generate Fake Deb Packages** → **Run workflow** → **Run workflow**.

Optionally, you can paste custom YAML in the `packages_yaml` input to override `packages.yaml` without committing changes.

### 3. Download Artifacts

After the workflow completes, download the `.deb` files from the **Artifacts** section of the workflow run.

### 4. Install

```bash
sudo dpkg -i fake-python3_1.0_all.deb
```

## Project Structure

```
├── .github/workflows/generate-debs.yml  # GitHub Action workflow
├── packages.yaml                        # Default package definitions
└── README.md
```
