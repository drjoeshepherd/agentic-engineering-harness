# Dependency Rules

- apps may depend on published interfaces from services, not direct database access
- services may depend on domain libraries and adapters, not on app-layer code
- infrastructure modules should be composable and environment-aware
- data-pipeline code must respect data contracts
