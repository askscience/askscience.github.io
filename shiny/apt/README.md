# LiteAura APT repository

Signed static APT repository for the `liteaura` package.

```sh
sudo install -m 0644 liteaura-archive.gpg /usr/share/keyrings/liteaura-archive.gpg
echo 'deb [signed-by=/usr/share/keyrings/liteaura-archive.gpg] https://askscience.github.io/liteaura/apt/ liteaura main' | sudo tee /etc/apt/sources.list.d/liteaura.list
sudo apt update
sudo apt install liteaura
```

The private signing key is never stored in this repository. GitHub Actions
imports it from the `LITEAURA_GPG_PRIVATE_KEY` repository secret, builds the
signed tree and deploys it with GitHub Pages.
