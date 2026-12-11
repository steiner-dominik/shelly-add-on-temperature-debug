# Changelog

All notable changes to this project. Versions follow CalVer `YYYY.M.N`
(earlier releases used `YYYY.MM.DD.N`; see the GitHub releases for them).

## Unreleased

### Changed
- Releases are no longer cut on every push to `main`: **Actions → Release → Run
  workflow** cuts the next CalVer version `YYYY.M.N` (the first one will be
  `2026.12.12`, above the old `2026.12.11.1`). Releases still carry the image,
  the Linux binaries and the quick-start compose files.

### Security
- Built with Go 1.27.5: fixes GO-2026-7052 (excessive CPU in the HTTP/2 stack,
  reachable through the web server and the Shelly client), found by the new govulncheck step.

### Added
- CI: `go test -race`, govulncheck, multi-arch image build and gitleaks on every PR;
  Conventional-Commit PR titles; Dependabot patch/minor auto-merge after green CI;
  OpenSSF Scorecard; monthly GHCR cleanup (dry run).
