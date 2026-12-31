## MODIFIED Requirements

### Requirement: Bundle Installation

The adapter bundle SHALL install successfully in a Karaf 4.5.1 OSGi container with all required dependencies resolved.

#### Scenario: Install adapter feature
- **GIVEN** a Karaf 4.5.1 container with standard features installed
- **WHEN** the `hu.blackbelt.judo.meta.expression.adapter.psm.feature` is installed
- **THEN** the bundle `hu.blackbelt.judo.meta.expression.model.adapter.psm` reaches ACTIVE state

#### Scenario: Dependency resolution
- **GIVEN** the test feature defines prerequisites (EMF, Epsilon, SLF4J, JUDO metamodels)
- **WHEN** the feature is provisioned
- **THEN** all required bundles are resolved and active
