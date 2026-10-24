# Changelog

All notable changes to this project are documented in this file. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses [Semantic Versioning](https://semver.org/).

## [0.6.0] – 2026-10-24

FlineDevKit no longer bundles an in-app purchase library – apps pick their own.

### Removed
- **`FreemiumKit`** – no longer a dependency and no longer re-exported by `import FlineDevKit`. Apps that use it add `https://github.com/FlineDev/FreemiumKit.git` as their own package dependency and `import FreemiumKit` in every file that uses its API.
