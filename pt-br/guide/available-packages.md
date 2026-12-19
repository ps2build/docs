<script setup>
import pkgs from '../../.vitepress/data/packages.json'
import PackageList from '../../.vitepress/components/PackageList.vue'
</script>

# Pacotes disponíveis

Todo pacote desta lista pode ser usado pelo nome em `libs:`. Veja
[Pacotes](/pt-br/guide/packages) para entender como os nomes são resolvidos. Cada nome leva ao
seu código-fonte: o diretório de pacote do `sdk-core` ou `sdk-world`, seu próprio repositório ou,
para bibliotecas portadas, o projeto upstream. Um nome sem link ainda não tem fonte pública.
A lista corresponde à última release. Para verificar sua própria instalação, use a ferramenta
`search_packages` do [servidor MCP](/pt-br/guide/mcp).

`ps2build update` mantém os tiers `core` e `world` atualizados. Desde o `sdk-world` v0.2.0,
`jpeg`, `ogg`, `vorbis`, `ps2_drivers`, `ps2stuff`, `ps2gl`, `ps2glut` e `SDL2` são compilados em seus próprios repositórios e incluídos na
release do `sdk-world`, então o `ps2build update` também os instala. O `audsrv` continua sendo publicado separadamente. Veja [Pacotes
personalizados](/pt-br/guide/custom-packages) para instalá-lo ou publicar o seu.

## core

Kernel, drivers, sistema de arquivos, memória e rede. A base com licença permissiva sobre a qual todo projeto é construído.

<PackageList :items="pkgs.core" />

## world

Gráficos, áudio, entrada e todo o resto. `world` não oferece garantia de licença: cada pacote mantém sua
própria licença, registrada no seu `package.yaml`, e alguns são GPL ou LGPL. Vários são ports de projetos
upstream e linkam diretamente àquele upstream. O [`audsrv`](https://github.com/ps2build/audsrv) é
mantido em seu próprio repositório e publicado de forma
independente do `sdk-world`. Veja
[Pacotes personalizados](/pt-br/guide/custom-packages).

<PackageList :items="pkgs.world" />
