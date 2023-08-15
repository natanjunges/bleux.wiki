bleUX's repository is used to provide packages and metapackages essential to its proper functioning, helping ensure proper upgrades. It is bootstrapped by the `bleux-repository` package, and is currently hosted by GitHub Releases.

## Generating keyring
```shell
gpg --full-generate-key
```

Select `RSA (sign only)`, enter `4096`, select `key does not expire`, confirm, fill in your data, confirm and enter a passphrase.

### Exporting keyring
```shell
gpg --output packages/bleux-repository/bleux-archive-keyring.gpg --export <keyring>
```

## Building
It will also build the packages as needed.

```shell
cd repository/
./build
```

Then upload the `*.deb` files, `InRelease`, `Packages` and `Packages.xz` to a web server.