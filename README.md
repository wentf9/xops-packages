# XOps CLI Linux Package Repositories

Signed APT, RPM, and Alpine APK repositories for [XOps CLI](https://github.com/wentf9/xops-cli), published via GitHub Pages at:

- **Repository URL**: https://wentf9.github.io/xops-packages/
- **GPG Public Key (APT / RPM)**: https://wentf9.github.io/xops-packages/gpg.key
- **Alpine RSA Public Key (APK)**: https://wentf9.github.io/xops-packages/xops-release.rsa.pub

## Debian / Ubuntu (APT)

```sh
curl -fsSL https://wentf9.github.io/xops-packages/gpg.key \
  | sudo gpg --dearmor -o /usr/share/keyrings/xops-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/xops-archive-keyring.gpg] https://wentf9.github.io/xops-packages/apt stable main" \
  | sudo tee /etc/apt/sources.list.d/xops.list >/dev/null
sudo apt update && sudo apt install -y xops
```

## Fedora / RHEL / Rocky / AlmaLinux (DNF / YUM)

```sh
sudo curl -fsSL https://wentf9.github.io/xops-packages/rpm/xops.repo \
  -o /etc/yum.repos.d/xops.repo
sudo dnf install -y xops
```

## Alpine Linux (APK)

```sh
sudo curl -fsSL https://wentf9.github.io/xops-packages/xops-release.rsa.pub \
  -o /etc/apk/keys/xops-release.rsa.pub
echo "https://wentf9.github.io/xops-packages/apk" | sudo tee -a /etc/apk/repositories >/dev/null
sudo apk update && sudo apk add xops
```

> Package indices and signed artifacts live on the `gh-pages` branch and are automatically updated by `wentf9/xops-cli` release workflows.
