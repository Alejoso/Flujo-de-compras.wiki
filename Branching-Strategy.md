The project follows a branching strategy based on two main branches and feature branches.  

---

# Main Branches

## main

The `main` branch contains the stable version of the project.

Rules for this branch:

- The branch must not be modified directly.
- Direct commits to `main` are not allowed.
- A rule set has been created in the repository to protect this branch.
- Changes can only be integrated through a Pull Request.

The `main` branch is used for:

- Stable versions of the system
- Project deliveries
- Official releases

---

## develop

The `develop` branch is the main integration branch where new features are combined.

Characteristics of this branch:

- Developers merge their completed features into `develop`.
- It contains the most recent version of the system under development.
- It is used to test and integrate multiple features before releasing a new version.

---

# Feature Branches

All new implementations must be developed in feature branches.

Feature branches are created from the `develop` branch.

Naming convention:

```
feature/feature-name
```

Examples:

```
feature/product-crud
feature/user-authentication
feature-shopping-cart
feature/order-history
```

---

# Development Workflow

The development process follows these steps:

1. Create a new branch from `develop`.

```
git checkout develop
git checkout -b feature/feature-name
```

2. Implement the new feature in the feature branch.

3. Commit changes following the commit guidelines defined in the project.

4. Push the branch to the remote repository.

```
git push origin feature/feature-name
```

5. Create a Pull Request to merge the feature branch into `develop`.

6. After review and testing, the feature is merged into `develop`.

---

# Release Process

When the team decides to create a stable version or make a project delivery:

1. A Pull Request is created from `develop` to `main`.
2. The changes are reviewed.
3. Once approved, `develop` is merged into `main`.