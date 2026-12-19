<script setup>
import pkgs from '../.vitepress/data/packages.json'
import PackageList from '../.vitepress/components/PackageList.vue'
</script>

# Available packages

Every package listed here can be used by name in `libs:`. See
[Packages](/guide/packages) for how names are resolved. Each name links to
its source: the `sdk-core` or `sdk-world` package directory, its own repository, or,
for ported libraries, the upstream project. A name with no link has no public source yet.
The list matches the latest release. To check your own install, use the
[MCP server](/guide/mcp)'s `search_packages` tool.

`ps2build update` keeps the `core` and `world` tiers current. Since `sdk-world` v0.2.0,
`jpeg`, `ogg`, `vorbis`, `ps2_drivers`, `ps2stuff`, `ps2gl`, `ps2glut` and `SDL2` are built in their own repositories and ship in the
`sdk-world` release, so `ps2build update` installs them too. `audsrv` is still released on its own. See
[Custom packages](/guide/custom-packages) to install it or publish your own.

## core

Kernel, drivers, filesystem, memory and networking. The permissively licensed base every project builds on.

<PackageList :items="pkgs.core" />

## world

Graphics, audio, input and everything else. `world` makes no license guarantee: each package keeps its own
license, recorded in its `package.yaml`, and some are GPL or LGPL. Several are ports of upstream
projects and link to the upstream directly. [`audsrv`](https://github.com/ps2build/audsrv) is
maintained in its own repository and released independently of `sdk-world`. See [Custom
packages](/guide/custom-packages).

<PackageList :items="pkgs.world" />
