<div align="center">

# Magnet2URL

**Transforme links `magnet:?` em URLs HTTPS clicáveis para Discord, Notion e Telegram — 100% local no navegador.**

[![Acessar Online](https://img.shields.io/badge/Acessar_Online-GitHub_Pages-ff6b00?style=flat-square&logo=githubpages&logoColor=white&labelColor=0a0a0a)](https://regirako.github.io/Magnet2URL/)
[![Licença MIT](https://img.shields.io/badge/License-MIT-ff9500?style=flat-square&labelColor=0a0a0a)](./LICENSE)
[![Privacidade](https://img.shields.io/badge/Privacidade-100%25_Local-202020?style=flat-square&labelColor=0a0a0a)](https://regirako.github.io/Magnet2URL/)

<br />

<img src="./main-banner.png" alt="Demonstração do Magnet2URL" width="100%" />

[Abrir aplicação](https://regirako.github.io/Magnet2URL/) • [Como usar](#como-usar) • [Recursos](#recursos-e-privacidade) • [Compatibilidade](#compatibilidade)

</div>

---

Plataformas como **Discord**, **Notion** e **Telegram** não reconhecem o protocolo `magnet:` como link clicável. O **Magnet2URL** encapsula qualquer link magnet em uma URL HTTPS padrão que identifica os dados do arquivo e redireciona automaticamente para o cliente torrent instalado no dispositivo.

---

## Como usar

Você pode gerar o link diretamente pela página ou montar a URL manualmente:

### Pelo gerador integrado

1. Acesse **[regirako.github.io/Magnet2URL](https://regirako.github.io/Magnet2URL/)**.
2. Abra a aba **Gerador de URL** e cole o link começando por `magnet:?`.
3. Escolha entre **URL Direta** ou **Markdown (Discord / Notion)** e clique em **Copiar**.

### Montagem manual da URL

Anexe o link magnet completo após o caractere `#` no endereço base:

```text
https://regirako.github.io/Magnet2URL/#magnet:?xt=urn:btih:b0aaad320310d1d1205d509b6589352da6bf0b16&dn=linuxmint-21.1-xfce-64bit.iso&tr=udp://tracker.openbittorrent.com:6969&tr=udp://tracker.opentrackr.org:1337/announce
```

Exemplo formatado em Markdown para compartilhar no Discord ou Notion:

```markdown
[Baixar Linux Mint](https://regirako.github.io/Magnet2URL/#magnet:?xt=urn:btih:b0aaad320310d1d1205d509b6589352da6bf0b16&dn=linuxmint-21.1-xfce-64bit.iso&tr=udp://tracker.openbittorrent.com:6969&tr=udp://tracker.opentrackr.org:1337/announce)
```

> **Dica:** Links contendo hash (`xt`), nome (`dn`) e trackers (`tr`) permitem identificação mais rápida pelo cliente torrent.

---

## Recursos e privacidade

| Recurso | Como funciona |
| --- | --- |
| **Execução 100% local** | Tudo após `#` (fragmento de URL) é processado apenas no navegador e nunca é enviado a servidores externos. |
| **Leitura de metadados** | Exibe automaticamente o nome do arquivo, InfoHash e quantidade de trackers quando um magnet válido é carregado. |
| **Conversor integrado** | Gera links prontos em URL direta ou Markdown sem depender de ferramentas externas. |
| **Assistência de redirecionamento** | Caso o navegador ou sistema não abra o cliente torrent automaticamente, oferece guia passo a passo e nova tentativa. |

---

## Compatibilidade

- **Clientes torrent:** qBittorrent, Transmission, Deluge, WebTorrent e qualquer aplicação associada ao protocolo `magnet:`.
- **Navegadores:** Google Chrome, Microsoft Edge, Mozilla Firefox, Brave e navegadores modernos em desktop e mobile.
- **Arquivos `.torrent`:** Se precisar extrair um magnet link a partir de um arquivo `.torrent` local, utilize a ferramenta auxiliar [t2m](https://nutbread.github.io/t2m/) ([repositório](https://github.com/nutbread/t2m)).

---

## Licença

Distribuído sob a licença **[MIT](./LICENSE)**. Consulte o arquivo `LICENSE` para mais informações.

---

<p align="center">
  <sub>Desenvolvido por <a href="https://github.com/Regirako">@Regirako</a></sub>
</p>
