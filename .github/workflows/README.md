# CI/CD Workflows

This directory contains the GitHub Actions workflows for the rust-ibapi project.

## Workflows

### ci.yml
The main CI workflow that runs on every push and pull request to the main branch. It includes:

#### Test Job
- **Matrix**: Tests default async, true sync-only, and all-features configurations
- **Steps**:
  - Build the library with appropriate features
  - Run all tests
  - Build all examples to ensure they compile

#### Clippy Job
- **Matrix**: Runs clippy for default async, true sync-only, and all-features configurations
- **Steps**:
  - Runs clippy with warnings as errors (`-D warnings`)
  - Checks all targets including tests and examples

#### Format Job
- Runs once (formatting is feature-independent)
- Checks that all code is properly formatted with `cargo fmt`

#### Documentation Job
- **Matrix**: Builds docs for default async, true sync-only, and all-features configurations
- Ensures documentation compiles without errors

### coverage.yml
Runs after successful CI workflow completion:
- Generates code coverage for both `sync` and `async` features
- Uses cargo-llvm-cov for coverage measurement
- Uploads results to Coveralls in parallel
- Merges coverage from both feature sets

## Feature Testing

The main CI workflow tests these feature configurations:

1. **Default async**:
   ```bash
   cargo build
   cargo test
   cargo build --examples
   ```

2. **Sync only**:
   ```bash
   cargo build --no-default-features --features sync
   cargo test --no-default-features --features sync
   cargo build --examples --no-default-features --features sync
   ```

3. **All features**:
   ```bash
   cargo build --all-features
   cargo test --all-features
   cargo build --examples --all-features
   ```

This script runs all the same checks that CI will run.

## Caching

All workflows use GitHub Actions cache to speed up builds:
- Caches cargo registry and git dependencies
- Caches build artifacts in the target directory
- Uses separate cache keys for different features to avoid conflicts
