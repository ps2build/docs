<script setup>
import pkgs from '../../.vitepress/data/packages.json'
import PackageList from '../../.vitepress/components/PackageList.vue'
</script>

# Paquetes disponibles

Todos los paquetes de esta lista se pueden usar por nombre en `libs:`. Consulta
[Paquetes](/es/guide/packages) para saber cómo se resuelven los nombres. Cada nombre enlaza a
su código fuente: el directorio de paquete de `sdk-core` o `sdk-world`, su propio repositorio o,
para las bibliotecas portadas, el proyecto upstream. Un nombre sin enlace aún no tiene fuente pública.
La lista corresponde a la última versión. Para revisar tu propia instalación, usa la herramienta
`search_packages` del [servidor MCP](/es/guide/mcp).

`ps2build update` mantiene actualizados los tiers `core` y `world`. Desde `sdk-world` v0.2.0,
`jpeg`, `ogg`, `vorbis`, `ps2_drivers`, `ps2stuff`, `ps2gl`, `ps2glut` y `SDL2` se compilan en sus propios repositorios y se incluyen en el
release de `sdk-world`, así que `ps2build update` también los instala. `audsrv` sigue publicándose por separado. Consulta [Paquetes
personalizados](/es/guide/custom-packages) para instalarlo o publicar el tuyo.

## core

Kernel, drivers, sistema de archivos, memoria y redes. La base con licencia permisiva sobre la que se construye todo proyecto.

<PackageList :items="pkgs.core" />

## world

Gráficos, audio, entrada y todo lo demás. `world` no garantiza ninguna licencia: cada paquete conserva su
propia licencia, indicada en su `package.yaml`, y algunos son GPL o LGPL. Varios son ports de proyectos
upstream y enlazan directamente a ese upstream. [`audsrv`](https://github.com/ps2build/audsrv) se
mantiene en su propio repositorio y se publica de forma
independiente de `sdk-world`. Consulta
[Paquetes personalizados](/es/guide/custom-packages).

<PackageList :items="pkgs.world" />
