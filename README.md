# Cérebro 3D

Um cérebro 3D anatômico e interativo que funciona como mapa de conhecimento. Cada parte do cérebro é uma área, e os neurônios acesos e os feixes entre as regiões vêm dos seus dados.

É uma skill para o Claude, mas o modelo HTML também funciona sozinho.

![Cérebro 3D com oito regiões coloridas, sinapses e rótulos](docs/cerebro-3d.jpg)

## Instalar a skill

**Claude Code** (requer Node.js):

```
npx skills add dev-thiagocosta/cerebro-3d
```

**Claude no site ou aplicativo:** baixe [`cerebro-3d.skill`](cerebro-3d.skill) e envie na área de Skills das configurações. Se só for aceito .zip, renomeie o arquivo para `cerebro-3d.zip`.

Depois, peça algo como:

> Crie um cérebro 3D da minha empresa com as áreas Estratégia, Vendas, Produto e Equipe.

## Usar sem instalar

- **Com qualquer IA:** preencha e cole o [prompt](PROMPT-cerebro-3d.md), com o arquivo [`cerebro-3d.html`](skills/cerebro-3d/assets/cerebro-3d.html) anexado.
- **Sem IA:** baixe o `cerebro-3d.html`, troque os textos do bloco `DADOS`, no começo do script, e abra no navegador. É preciso ter internet, porque o Three.js e a fonte vêm de CDN.

## O que vem no modelo

- Superfície com giros, sulcos, cerebelo e tronco, gerada por código e sem modelo 3D externo
- Sinapses curvas com luz correndo e feixes entre as áreas relacionadas
- Painel com resumo, itens e conexões de cada área
- Adaptação para celular e respeito à preferência por menos movimento

Os dados de exemplo são fictícios. Para entender como a forma, a luz e as conexões são feitas, leia [tecnica.md](skills/cerebro-3d/references/tecnica.md).

## Licença

[MIT](LICENSE). Usa [Three.js](https://threejs.org), também sob licença MIT.
