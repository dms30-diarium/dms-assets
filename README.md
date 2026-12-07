Language: [English](README.md) | [Svenska](README_sv_SE.md)


# DMS Assets

DMS Assets is a Maven-based, multi-module repository in the [DMS 3.0 Diarium](https://github.com/dms30-diarium) organization. It separates core resources from packaging-related content.

> **Project status:** This README documents the repository structure visible on GitHub. Runtime requirements, deployment targets, and release procedures should be confirmed against the module POM files and project maintainers before production use.

## Repository structure

```text
dms-assets/
├── pom.xml                  # Parent Maven project
├── dms-assets-core/         # Core resources and module configuration
│   ├── pom.xml
│   └── src/main/resources/
└── dms-assets-package/      # Packaging module
    ├── pom.xml
    └── src/main/
```

- **`dms-assets-core`** contains the project's core resource tree.
- **`dms-assets-package`** contains the packaging module.
- **Root `pom.xml`** defines the parent Maven build.

## Prerequisites

- Git
- A JDK compatible with the version and compiler settings specified in `pom.xml`
- Apache Maven compatible with the project's Maven plugins
- Access to any artifact repositories referenced by the POM files

Check the POM files for exact version requirements and additional build prerequisites.

## Getting started

Clone the repository:

```bash
git clone https://github.com/dms30-diarium/dms-assets.git
cd dms-assets
```

Build the modules from the repository root:

```bash
mvn clean verify
```

To install the built artifacts into your local Maven repository:

```bash
mvn clean install
```

To build a specific module and its required reactor dependencies:

```bash
mvn -pl dms-assets-core -am verify
```

These are standard Maven commands. Build success depends on the project's configured dependencies, plugins, and environment.

## Development

1. Create a branch from `main`.
2. Make focused changes in the appropriate module.
3. Run `mvn clean verify` and any relevant project-specific checks.
4. Review generated artifacts and avoid committing build outputs or secrets.
5. Open a pull request describing the change, its motivation, and how it was validated.

Keep resource changes and packaging changes aligned. If a change affects consumers or distribution, document the impact in the pull request.

## Testing

Run the Maven verification lifecycle:

```bash
mvn verify
```

This executes checks configured in the Maven project. It does not imply that a particular test suite or coverage threshold is present. Add or update tests when changing behavior, and document any manual verification required for packaged assets.

## Configuration and packaging

- Review `pom.xml` and each module's `pom.xml` for build properties, profiles, dependencies, and packaging settings.
- Keep environment-specific values and credentials outside version control.
- Inspect generated outputs under module `target/` directories after a successful build.
- Follow the consuming application's deployment instructions when integrating produced artifacts.

## Contributing

Contributions are welcome through GitHub issues and pull requests, subject to the maintainers' review.

Before submitting a pull request:

- Describe the problem and the proposed solution.
- Keep changes small and clearly scoped.
- Include tests or verification notes where applicable.
- Update documentation for user-visible or build-related changes.
- Ensure no credentials, personal data, or generated build artifacts are included.

For bugs and feature requests, use the repository's [Issues](https://github.com/dms30-diarium/dms-assets/issues) page. For code contributions, use [Pull requests](https://github.com/dms30-diarium/dms-assets/pulls).

## Security

Do not include secrets or sensitive data in issues or pull requests. For suspected vulnerabilities, contact the repository maintainers privately through an approved channel rather than publishing exploit details in a public issue.

## License

No license terms are asserted by this README. Consult the repository for an applicable `LICENSE` file or contact the maintainers before reusing or redistributing the code or assets. A public GitHub repository does not by itself grant an open-source license.

## Project links

- [Repository](https://github.com/dms30-diarium/dms-assets)
- [Issues](https://github.com/dms30-diarium/dms-assets/issues)
- [Pull requests](https://github.com/dms30-diarium/dms-assets/pulls)
