# TSKit Shared GitHub Actions

This repository contains reusable GitHub Actions workflows and configurations for the TSKit ecosystem.

## Available Workflows

### Documentation Build Template

**File:** `.github/workflows/docs-build-template.yml`

A reusable workflow for building documentation across all TSKit ecosystem repositories. This eliminates duplication of nearly identical documentation workflows.

**Usage:**
```yaml
jobs:
  docs:
    uses: tskit-dev/.github/.github/workflows/docs-build-template.yml@main
    with:
      requirements-path: requirements/CI-docs/requirements.txt  # optional
      additional-setup: sudo apt-get install -y libgsl0-dev    # optional  
      make-command: make -C python                             # optional
```

**Parameters:**
- `requirements-path`: Path to documentation requirements file (default: `requirements/CI-docs/requirements.txt`)
- `additional-setup`: Additional setup commands (system packages, special builds, etc.)
- `make-command`: Make command for building C modules before docs

**Features:**
- Standardized Python 3.11 environment with pip caching
- Automatic tskit-site rebuild trigger on main branch pushes
- Supports all current ecosystem customizations via parameters

## Migration Guide

To migrate a repository to use the shared workflow:

1. Replace the existing `.github/workflows/docs.yml` with a minimal version that calls the template
2. Map your current customizations to the appropriate input parameters
3. Test the workflow on a feature branch before merging

**Examples:**

Simple repository (tstrait, tszip):
```yaml
name: Docs
on: [push, pull_request]
jobs:
  docs:
    uses: tskit-dev/.github/.github/workflows/docs-build-template.yml@main
```

Repository with system dependencies (msprime):
```yaml
name: Docs
on: [push, pull_request]
jobs:
  docs:
    uses: tskit-dev/.github/.github/workflows/docs-build-template.yml@main
    with:
      additional-setup: sudo apt-get install -y libgsl0-dev
```

Complex repository (tskit):
```yaml
name: Docs
on: [push, pull_request]
jobs:
  docs:
    uses: tskit-dev/.github/.github/workflows/docs-build-template.yml@main
    with:
      requirements-path: python/requirements/CI-docs/requirements.txt
      additional-setup: sudo apt-get install -y libgsl0-dev doxygen
      make-command: make -C python
```