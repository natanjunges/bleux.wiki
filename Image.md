bleUX uses Cubic to build its image from the base Ubuntu image.

## Building

```shell
cd image/
./build <target>
```

### Available targets

| Target       | Description                                                                                                                         |
|--------------|-------------------------------------------------------------------------------------------------------------------------------------|
| `all`        | Builds the bleUX image.                                                                                                             |
| `extract`    | Initializes the Cubic project and extracts the base Ubuntu image. Requires the `ISO_DIRECTORY` environment variable.                |
| `customize`  | Applies image-specific customizations before entering the chroot environment.                                                       |
| `repository` | Installs a local version of the bleUX repository in the image. **This should only be used in a development image**.                 |
| `chroot`     | Enters the chroot environment, applies distro-specific customizations and builds the bleUX image. Accepts the `UPGRADE` environment variable, which should always be present in a production image. |

### Environment variables

| Variable        | Description                                                           |
|-----------------|-----------------------------------------------------------------------|
| `ISO_DIRECTORY` | The path to the directory where the base Ubuntu image is located.     |
| `UPGRADE`       | Whether or not packages should be upgraded in the chroot environment. |