---
name: cerebro-3d
description: Cria um cérebro 3D anatômico e interativo em Three.js (giros e sulcos, cerebelo, tronco, sinapses curvas com luz correndo, feixes entre regiões, painel lateral) que funciona como mapa de conhecimento. Use sempre que a pessoa pedir "segundo cérebro" visual, cérebro 3D, mapa neural, rede de neurônios, central de conhecimento ou visualização de áreas de uma empresa em forma de cérebro, e também para melhorar um cérebro 3D que ficou com cara de nuvem de pontos ou malha de arame.
---

# Cérebro 3D como mapa de conhecimento

O resultado é uma página HTML única em que cada parte do cérebro é uma área de conhecimento. A quantidade de neurônios acesos e os feixes entre regiões vêm dos dados, não são enfeite.

## Comece pelo modelo

`assets/cerebro-3d.html` já funciona. Copie e adapte em vez de escrever do zero: as proporções, os limiares do ruído e o shader levaram várias rodadas de ajuste visual, e é difícil chegar neles de novo às cegas.

1. Copie o arquivo para a pasta do projeto.
2. Descubra as áreas da pessoa. Se ela já deu documentos ou uma lista, extraia dali. Se só deu um tema, proponha 8 áreas e siga.
3. Edite apenas o bloco `DADOS`, no início do script: `TITULO` e `AREAS`.
4. Abra no navegador e confira (lista no fim).

## Dados

São 8 regiões fixas, porque a forma depende dos `id`. Associe cada área à parte que combina com ela:

| id | Parte | Combina com |
|---|---|---|
| `frontal` | Lobo frontal (a maior) | decisões, estratégia |
| `temporal` | Lobo temporal | memória, aprendizados |
| `parietal` | Lobo parietal | processos, operação |
| `occipital` | Lobo occipital | clientes, mercado |
| `cerebelo` | Cerebelo | pessoas, coordenação |
| `tronco` | Tronco encefálico | fundamentos, identidade |
| `caloso` | Corpo caloso (interno) | parcerias, pontes |
| `hipocampo` | Hipocampo (interno) | sistemas, arquivos |

Cada região tem `nome`, `anat`, `col`, `resumo`, `itens` (textos), `con` (`[{id, t}]`) e, opcionalmente, `alerta: true`. O hipocampo aceita `orbita: [{n, p, ativo}]`, que põe itens girando em volta do cérebro.

- Declare cada conexão uma vez só; o painel mostra os dois sentidos.
- Uma região com `itens: []` fica acinzentada e com poucos neurônios. Isso é útil, porque mostra a lacuna. Não invente itens para preencher.
- Com menos de 8 áreas, deixe as restantes vazias, com um nome honesto como "A definir". Com mais, agrupe.
- Para acender neurônios ao vivo, faça `AREAS[i].itens.push(...)`, depois `grow()` e `render()`.

## Mudar a aparência

Leia `references/tecnica.md` antes de mexer na forma, nas luzes, nas conexões ou na câmera, ou ao portar para React/React Three Fiber. Ele explica por que cada parte é como é e quais erros já foram cometidos.

O tema é escuro porque as sinapses usam mistura aditiva, que some em fundo claro. Se pedirem tema claro, troque a mistura das linhas e pontos para a normal e escureça as cores.

## Conferir antes de entregar

Olhe a tela de verdade; quase todos os defeitos daqui são visuais e não aparecem no console.

- De lado, dá para reconhecer um cérebro: lobo temporal separado, cerebelo atrás, tronco embaixo.
- Clicar no 3D abre a região visível, não uma que está atrás.
- Ao abrir `caloso` ou `hipocampo`, o córtex fica translúcido.
- Nenhum rótulo cortado ou sobreposto, em 1440 px e em 400 px de largura.
- No celular, o cérebro continua visível acima do painel.
- Com "reduzir movimento" ativado no sistema, nada gira nem pisca.
- Para medir desempenho, a aba precisa estar visível: em segundo plano o navegador limita os quadros e o número engana.
