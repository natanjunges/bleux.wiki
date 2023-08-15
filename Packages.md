bleUX provides packages and metapackages essential to its proper functioning, helping ensure proper upgrades.

## Building
To build all packages:

```shell
cd packages/
./build <target>
```

The available targets are:

| Target          | Description                    |
|-----------------|--------------------------------|
| all             | Builds all packages            |
| &lt;package&gt; | Only builds a specific package |