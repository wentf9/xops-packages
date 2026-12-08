# XOps CLI Linux Package Repositories

Signed APT, RPM, and Alpine APK repositories for [XOps CLI](https://github.com/wentf9/xops-cli), published via GitHub Pages at:

- **Repository URL**: https://wentf9.github.io/xops-packages/
- **GPG Public Key (APT / RPM)**: https://wentf9.github.io/xops-packages/gpg.key (Fingerprint: `DAA13390BFE7A7585C8C7E668CE24E4E777D57DB`)
- **Alpine RSA Public Key (APK)**: https://wentf9.github.io/xops-packages/xops-release.rsa.pub (DER SHA-256: `1906b2934faffa1ccb7953501ff709f0981c459db6fecbde1af89aefb222d991`)

Each package installs `xops` into `/usr/bin`. Legacy `v0.16.0` users who need the one-time `xops-migrate` migration tool can download it from [GitHub Releases](https://github.com/wentf9/xops-cli/releases).

## Debian / Ubuntu (APT — amd64, arm64)

```sh
sudo install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://wentf9.github.io/xops-packages/gpg.key | sudo gpg --yes --dearmor -o /etc/apt/keyrings/xops-archive-keyring.gpg
sudo chmod 0644 /etc/apt/keyrings/xops-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/xops-archive-keyring.gpg] https://wentf9.github.io/xops-packages/apt stable main" | sudo tee /etc/apt/sources.list.d/xops.list >/dev/null
sudo apt-get update && sudo apt-get install -y xops
```

## Fedora / RHEL / Rocky / AlmaLinux (DNF / YUM — x86_64, aarch64)

```sh
sudo curl -fsSL https://wentf9.github.io/xops-packages/rpm/xops.repo -o /etc/yum.repos.d/xops.repo
sudo dnf install -y xops
```

## Alpine Linux (APK — x86_64, aarch64)

```sh
# Run as root (or prefix with doas/sudo if installed)
wget -qO /etc/apk/keys/xops-release.rsa.pub https://wentf9.github.io/xops-packages/xops-release.rsa.pub
grep -qxF 'https://wentf9.github.io/xops-packages/apk' /etc/apk/repositories || echo 'https://wentf9.github.io/xops-packages/apk' >> /etc/apk/repositories
apk update && apk add xops
```

> Package indices and signed artifacts live on the `gh-pages` branch and are automatically updated by `wentf9/xops-cli` release workflows.
