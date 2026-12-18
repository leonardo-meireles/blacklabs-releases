# black labs · instaladores

Este repositório guarda só os instaladores (.dmg) dos apps da black labs para o Mac. O código dos apps fica em outro lugar.

Para baixar, use a página https://labsblack.com. Ela aponta para os arquivos daqui.

## Como os arquivos ficam organizados

Cada app tem uma release fixa, com o nome do app como tag, e um arquivo de nome fixo:

| app | link de download |
|---|---|
| fisga | https://github.com/leonardo-meireles/blacklabs-releases/releases/download/fisga/fisga.dmg |
| troca | https://github.com/leonardo-meireles/blacklabs-releases/releases/download/troca/troca.dmg |
| ponte | https://github.com/leonardo-meireles/blacklabs-releases/releases/download/ponte/ponte.dmg |

Numa versão nova, o arquivo da release do app é trocado (`gh release upload <app> <app>.dmg --clobber`), e o link da página não muda. Cada versão também ganha a sua release própria (`fisga-v1.0.1`), para o histórico.

Só entram aqui DMGs assinados com o Developer ID e aprovados (notarizados) pela Apple.

Dúvidas: compras@labsblack.com
