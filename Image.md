bleUX uses Cubic to build its image from the base Ubuntu image.

## Building
```shell
cd image/
./build <target>
```

The available targets are:

| Target     | Description                                                                                                                         |
|------------|-------------------------------------------------------------------------------------------------------------------------------------|
| all        | Builds the bleUX image.                                                                                                             |
| extract    | Initializes the Cubic project and extracts the base Ubuntu image. Requires the `ISO_DIRECTORY` environment variable.                |
| customize  | Applies image-specific customizations before entering the chroot environment.                                                       |
| repository | Installs a local version of the bleUX repository in the image. This should only be used in a development image.                     |
| chroot     | Enters the chroot environment, applies distro-specific customizations and builds the bleUX image. Accepts the `UPGRADE` environment variable, which should always be present in a production image. |