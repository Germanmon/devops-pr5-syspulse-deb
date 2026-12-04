# syspulse-deb (MIREA DevOps PR5)

CLI utility `syspulse` (v1.2.0) written in Go (`CGO_ENABLED=0`), packaged as a `.deb` archive in GitHub Actions on a self-hosted runner, published to a Nexus 3 hosted APT repository (`syspulse`, signed with GPG), and verified via `apt-get install` in a clean `ubuntu:22.04` container using `signed-by`.

## Branch and CI/CD

- Target branch: `release`
- Workflow: `.github/workflows/publish-deb.yml` (`runs-on: self-hosted`)
- Pipeline stages:
  1. **Build**: `CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o dist/syspulse .`
  2. **Package**: extracts `Version` from `main.go`, builds `dist/syspulse_<ver>_amd64.deb` via `dpkg-deb --build --root-owner-group` inside `ubuntu:22.04`, inspects with `dpkg -I`.
  3. **Publish**: uploads `.deb` to Nexus 3 hosted APT repository `syspulse` via REST API using GitHub Secrets (`NEXUS_HOST`, `NEXUS_USER`, `NEXUS_PASSWORD`).
  4. **Verify**: installs `syspulse` from Nexus via `apt-get` in a clean `ubuntu:22.04` container with GPG keyring (`signed-by=/usr/share/keyrings/syspulse-archive-keyring.gpg`), checks `dpkg -s syspulse`, `syspulse --version`, and runs `syspulse`.
  5. **Artifact**: uploads `dist/*.deb` as `syspulse-deb` (7 days retention).

## Local build

```bash
GOOS=linux GOARCH=amd64 CGO_ENABLED=0 go build -o dist/syspulse .
```
