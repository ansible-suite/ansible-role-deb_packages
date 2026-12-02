# deb_packages

1. [Overview](#overview)
1. [Role workflow](#role-workflow)
1. [Example `requirements.yml` for Ansible site](#example-requirementsyml-for-ansible-site)
1. [Example defaults](#example-defaults)
1. [Example playbook](#example-playbook)
1. [Default variables](#default-variables)
1. [Development](#development)
1. [License](#license)
1. [Reference](#reference)

# Role: ansible-suite.deb_packages

## Overview

The dictionary key must be the package name reported by `dpkg`. `url` points
to the `.deb` file, while `checksum` and `version` are optional. Packages are
downloaded once on the controller, copied to each target host, and installed
there. A package is installed only when it is missing or its requested
`version` differs from the installed version. If installation fails, the role
fixes broken dependencies and retries the installation.

## Role workflow

```mermaid
graph TD
    A[Start Role] --> B{deb_packages empty?}
    B -- Yes --> Z[End]
    B -- No --> C[Gather Package Facts]
    C --> D{deb_packages_download_dir configured?}
    D -- Yes --> E[Create configured cache directory on localhost]
    D -- No --> F[Create temporary directory on localhost]
    E --> G[Loop through deb_packages]
    F --> G
    
    subgraph Package Installation
        G --> H{Package missing or version mismatch?}
        H -- No --> I[Skip Package]
        H -- Yes --> J[Create temporary directory on target]
        J --> K[Download .deb on localhost]
        K --> L[Copy .deb from localhost to target]
        L --> M[Install .deb via apt]
        M --> N{Installation successful?}
        N -- Yes --> O[Remove temp directory on target]
        N -- No --> P[Fix broken package dependencies]
        P --> Q[Retry installing .deb via apt]
        Q --> O
    end

    I --> R{More packages?}
    O --> R
    R -- Yes --> G
    R -- No --> S{Temporary dir created on localhost & deb_packages_cleanup?}
    S -- Yes --> T[Remove temporary directory on localhost]
    S -- No --> Z
    T --> Z
```

## Example `requirements.yml` for Ansible site

```yaml
roles:
  - name: ansible-suite.deb_packages
    src: git+https://github.com/ansible-suite/ansible-role-deb_packages.git
```

## Example defaults

```yaml
---
deb_packages:
  myapp:
    url: https://releases.example.com/myapp/myapp_2.5.0_amd64.deb
    checksum: sha256:a1b2c3d4e5f6789...
    version: '2.5.0'
  otherapp:
    url: https://downloads.example.com/otherapp_1.4.2_amd64.deb

# Use a persistent directory to reuse downloaded packages between playbook runs.
deb_packages_download_dir: /var/cache/ansible/deb_packages

# Set to true only when the automatically created temporary directory should be removed.
deb_packages_cleanup: false
```

## Example playbook

```yaml
---
- hosts: all
  become: true
  roles:
    - role: ansible-suite.deb_packages
      vars:
        deb_packages:
          example:
            url: https://example.com/example_1.0.0_amd64.deb
            checksum: sha256:a1b2c3d4e5f6789...
            version: '1.0.0'
        deb_packages_download_dir: /var/cache/ansible/deb_packages
        deb_packages_cleanup: false
```


## Default variables

#### deb_packages
**Dictionary**. Dictionary keyed by package name; values support `url`, optional `checksum`, and optional `version`.

``` yml
deb_packages: {}
```

#### deb_packages_download_dir
**String**. Directory on the controller used for downloaded packages. An empty value creates a temporary directory.

``` yml
deb_packages_download_dir: ''
```

#### deb_packages_cleanup
**Boolean**. Removes the automatically created controller temporary directory after installation.
A configured download directory is never removed.

``` yml
deb_packages_cleanup: false
```


## Development

README.md is **not generated manually**. It is assembled from `docs/*.md` and
comments in `defaults/main.yml` (and `vars/*.yml`):

```bash
make        # help
make doc    # regenerate README.md
make lint   # ansible-lint + yamllint
```

The following rules apply to `defaults/main.yml` and `vars/`:
- Code comments must be in English.
- Use the syntax described in the file header, the easiest approach is to copy
  an existing variable block.
- Write documentation in the comment above the variable. Manually maintained
  sections of the README are in `docs/` (`00`–`02`, `70`–`80`).

## License

[MIT](LICENSE)

## Reference

- [chaosmail: install-deb-packages-in-ansible](https://chaosmail.github.io/programming/2015/03/04/install-deb-packages-in-ansible/)
- [OneUptime: How to use Ansible to install packages from local .deb files](https://oneuptime.com/blog/post/2026-02-21-how-to-use-ansible-to-install-packages-from-local-deb-files/view)

