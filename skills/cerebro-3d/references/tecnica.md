# Como o cérebro é construído

Os nomes entre crases são funções ou variáveis de `assets/cerebro-3d.html`.

## Sumário
1. Forma
2. Luz
3. Neurônios
4. Sinapses
5. Feixes entre regiões
6. Foco e regiões internas
7. Rótulos e câmera
8. Desempenho
9. Erros já cometidos
10. Portar para React ou módulos ES

## 1. Forma
Tudo é gerado por código, sem modelo 3D externo. Cada parte é uma função que recebe um ponto da esfera unitária e devolve `[x, y, z, sulco, região]`: `cortex(±1)`, `temporal(±1)`, `cereb`, `stem`. A mesma função serve para a malha e para posicionar os neurônios, por isso os pontos assentam exatamente na superfície.

- **Eixos:** x é a largura, y a altura, z o comprimento (frente positiva). O cérebro é mais comprido do que largo; inverter isso é o que mais tira a semelhança.
- **Hemisférios:** cada metade é uma esfera inteira achatada contra o plano central, o que cria a fissura. A base é mais plana do que o topo.
- **Dobras (`folds`):** ruído de gradiente 3D com a posição distorcida por outro ruído. O sulco fica onde o ruído cruza zero, o que dá linhas sinuosas e contínuas, como giros de verdade. São duas camadas: uma larga e outra fina, mais fraca. O valor vai de 0 (crista) a 1 (fundo) e afunda a superfície.
- **Regiões:** limites por posição, com um pouco de ruído para não ficarem retos, e um sulco mais fundo na divisa.
- **Lobo temporal:** é uma peça separada, encaixada embaixo. Isso forma a fissura lateral, que é o que faz ler como cérebro de perfil.
- **Cerebelo:** lâminas finas quase horizontais (seno da altura), bem diferentes das dobras do córtex.

As normais vêm de diferença finita (`normalAt`): avalie a função em dois pontos vizinhos e faça o produto vetorial. As normais automáticas perdem o detalhe dos sulcos.

## 2. Luz
`skinM` é um shader curto: cor da região bem escurecida, luz lateral, sulco escurecido, contorno (fresnel) na cor da região e brilho discreto nas cristas. A superfície precisa ser escura; se for clara, engole as sinapses. O fundo é um retângulo com degradê radial leve e um pouco de grão, que evita faixas.

## 3. Neurônios
`scatter` sorteia pontos e recusa os que caem em sulcos ou perto demais de outro. Isso distribui por igual; sorteio puro deixa buracos e amontoados. `sprinkle` põe poeira fina para dar textura. Os números usam um gerador com semente fixa, então o cérebro é sempre o mesmo.

A fração acesa é `dens = .45 + .55 * min(1, itens/8)`; troque o 8 pela quantidade que significa "região completa" nos seus dados.

## 4. Sinapses
`buildSyn` liga cada neurônio aceso a 3 vizinhos próximos e a 1 ou 2 mais distantes. Só vizinhos próximos dá aparência de malha de arame; a mistura de distâncias é o que parece tecido nervoso.

Cada ligação é uma curva de Bézier quadrática com o ponto de controle empurrado para fora pela normal e um pouco para o lado. O brilho é forte perto dos neurônios e fraco no meio. A luz que corre é calculada no shader, sem custo de CPU. `fire`, `burst` e `grow` soltam impulsos que passam de um neurônio a outro.

## 5. Feixes entre regiões
`buildTracts` lê os `con` e desenha até 6 fibras por hemisfério para cada par. São curvas cúbicas que saem na direção da normal; se um ponto cairia dentro do cérebro, é empurrado para fora do elipsoide. Sem isso, o córtex esconde o meio do feixe. Eles são discretos em repouso e acendem na região em foco.

## 6. Foco e regiões internas
Ao focar, a região clareia e as outras escurecem para cerca de um terço, sem sumir, para manter o contexto. `caloso` e `hipocampo` ficam dentro: ao abrir um deles, `uOp` vai a 0,12 e o córtex deixa de gravar profundidade. O atributo `aIn` puxa os pontos internos para a frente no teste de profundidade, então eles aparecem de leve mesmo com o córtex opaco.

## 7. Rótulos e câmera
Os rótulos são HTML sobre o canvas, com linhas em SVG. Ficam em duas colunas, com 30 px entre eles. Cada região tem um ponto de apoio por hemisfério e usa o que está virado para a câmera, com folga na troca para não piscar. As posições são suavizadas a cada quadro.

A câmera inicial fica de lado, um pouco à frente e acima, porque de frente o cérebro vira uma bola. A distância considera a largura e a altura da tela. No celular, `setViewOffset` sobe a imagem para a área livre acima do painel, sem alterar a cena.

## 8. Desempenho
São cerca de 260 mil triângulos e 7 ms por quadro em uma placa integrada Intel Iris Xe, em uma área de 720×860. Se pesar, reduza as divisões em `PARTS` (o fator `Q` já faz isso em telas pequenas) e limite o `PR`. As cores são atualizadas só quando o foco muda; o que muda por quadro é o brilho dos neurônios e os impulsos.

## 9. Erros já cometidos
- **Manchas pretas no fundo:** ligações "escondidas" pintadas de preto com mistura aditiva em canvas transparente ainda gravam alfa e escurecem a página. Use canvas opaco e tire da geometria o que não deve aparecer.
- **Só pontos, sem superfície:** vê-se a parte de trás através da frente e a forma se perde. A malha sólida resolve, porque esconde o que está atrás.
- **Linhas retas entre vizinhos:** parecem malha de arame.
- **Clique pegando neurônio de trás:** aceite só os que têm a normal voltada para a câmera.
- **Medir quadros por segundo com a aba oculta:** o navegador limita a animação e parece que a página está lenta.

## 10. Portar para React ou módulos ES
O modelo usa Three.js r128 porque ele traz `THREE` e `OrbitControls` como variáveis globais, o que permite um arquivo único. Em versões novas:
- importe `three` e `three/addons/controls/OrbitControls.js`;
- troque `PlaneBufferGeometry` e `SphereBufferGeometry` por `PlaneGeometry` e `SphereGeometry`;
- as cores hexadecimais passam a ser convertidas para espaço linear: use `THREE.ColorManagement.enabled = false` e `renderer.outputColorSpace = THREE.LinearSRGBColorSpace` para manter a aparência;
- em React, crie a cena em um `useEffect` com limpeza (`dispose`, cancelar `requestAnimationFrame`, desligar o `ResizeObserver`). Não guarde estado por quadro em `useState`.
