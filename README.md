<div align="center">

# Magnet2URL

**Converta links `magnet:?` em URLs HTTPS clicáveis com privacidade total no navegador.**

[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-ff6b00?style=flat-square&logo=githubpages&logoColor=white&labelColor=0a0a0a)](https://regirako.github.io/Magnet2URL/)
[![License: MIT](https://img.shields.io/badge/License-MIT-ff9500?style=flat-square&labelColor=0a0a0a)](./LICENSE)
[![Privacy](https://img.shields.io/badge/Processamento-100%25_Local-202020?style=flat-square&labelColor=0a0a0a)](https://regirako.github.io/Magnet2URL/)

</div>

---

Plataformas como **Discord**, **Notion**, **Telegram** e diversos editores de texto não reconhecem o protocolo `magnet:` como link clicável. O **Magnet2URL** resolve esse problema encapsulando qualquer magnet link em uma URL HTTPS padrão que redireciona automaticamente para o cliente torrent instalado no dispositivo do usuário.

---

## Demonstração

<p align="center">
  <img src="./main-banner.png" alt="Demonstração da interface do Magnet2URL" width="100%" />
</p>

> Acesse a aplicação publicada em **[regirako.github.io/Magnet2URL](https://regirako.github.io/Magnet2URL/)**.

---

## Como usar

Você pode montar o link diretamente pelo **Gerador de URL** na própria página ou seguir o formato abaixo:

1. Utilize a URL base da aplicação seguida do caractere `#`:

   ```text
   https://regirako.github.io/Magnet2URL/#
   ```

2. Cole o link magnet completo logo após `#`:

   ```text
   https://regirako.github.io/Magnet2URL/#magnet:?xt=urn:btih:b0aaad320310d1d1205d509b6589352da6bf0b16&dn=linuxmint-21.1-xfce-64bit.iso&tr=udp://tracker.openbittorrent.com:6969&tr=udp://tracker.opentrackr.org:1337/announce
   ```

3. Compartilhe normalmente como um link padrão ou formatado em Markdown (Discord, Notion, documentação, etc.):

   ```markdown
   [Baixar Linux Mint](https://regirako.github.io/Magnet2URL/#magnet:?xt=urn:btih:b0aaad320310d1d1205d509b6589352da6bf0b16&dn=linuxmint-21.1-xfce-64bit.iso&tr=udp://tracker.openbittorrent.com:6969&tr=udp://tracker.opentrackr.org:1337/announce)
   ```

> **Dica:** Links magnet completos — contendo hash (`xt`), nome de exibição (`dn`) e trackers (`tr`) — garantem identificação imediata pelo cliente torrent.

---

## Privacidade e compatibilidade

- **Execução local e sem rastreamento** — Todo o conteúdo após `#` (fragmento de URL) é processado exclusivamente no navegador do usuário e nunca é enviado a servidores externos.
- **Redirecionamento assistido** — Caso o sistema não abra o cliente torrent automaticamente, a página exibe um guia prático de configuração e um botão de nova tentativa.
- **Clientes compatíveis** — qBittorrent, Transmission, Deluge, WebTorrent e qualquer aplicação associada ao protocolo `magnet:`.
- **Navegadores suportados** — Google Chrome, Microsoft Edge, Mozilla Firefox, Brave e navegadores modernos em desktop e mobile.

### Precisa extrair o magnet de um arquivo `.torrent`?

Para converter arquivos `.torrent` locais em links `magnet:?` antes de compartilhá-los via Magnet2URL, você pode usar a ferramenta auxiliar [t2m](https://nutbread.github.io/t2m/) ([repositório](https://github.com/nutbread/t2m)).

---

## Licença

Distribuído sob a licença **[MIT](./LICENSE)**. Consulte o arquivo `LICENSE` para mais detalhes.

---

<p align="center">
  <sub>Desenvolvido por <a href="https://github.com/Regirako">@Regirako</a></sub>
</p>
