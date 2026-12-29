# Prompt: cérebro 3D como mapa de conhecimento

Preencha o que está entre colchetes e cole em uma conversa nova. Se possível, anexe junto o arquivo [`cerebro-3d.html`](skills/cerebro-3d/assets/cerebro-3d.html): o resultado fica bem mais próximo do original.

---

Crie uma página HTML única com um cérebro 3D interativo que funcione como mapa de conhecimento de [EMPRESA, PROJETO OU TEMA]. Use Three.js r128 e OrbitControls por CDN, sem modelo 3D externo: toda a forma deve ser gerada por código. Se eu anexei um modelo, parta dele e troque só os dados.

**Regiões**
Cada parte do cérebro é uma área, com nome, cor, resumo, lista de itens e conexões com outras áreas:
- Lobo frontal: [ex.: Estratégia]
- Lobo temporal: [ex.: Aprendizados]
- Lobo parietal: [ex.: Processos]
- Lobo occipital: [ex.: Clientes]
- Cerebelo: [ex.: Equipe]
- Tronco encefálico: [ex.: Fundamentos]
- Corpo caloso, interno: [ex.: Parcerias]
- Hipocampo, interno: [ex.: Ferramentas, que orbitam o cérebro]

Meus dados: [COLE AQUI OS ITENS E QUAIS ÁREAS SE RELACIONAM]
Não invente dados. Área sem itens deve aparecer apagada.

**Forma**
- Superfície sólida, e não nuvem de pontos: dois hemisférios com fissura central, mais compridos do que largos e com base mais plana; lobo temporal como peça separada embaixo; cerebelo com lâminas finas atrás; tronco afinando para baixo.
- Giros e sulcos com ruído de gradiente 3D distorcido por outro ruído, com o sulco onde o ruído cruza zero. Calcule as normais por diferença finita, para a luz acompanhar as dobras.
- Superfície escura na cor da região, luz lateral, sulcos sombreados e contorno luminoso discreto. Fundo quase preto com um clarão leve no centro.

**Conexões**
- Neurônios distribuídos por igual sobre as cristas, com distância mínima entre eles. Quanto mais itens a área tem, mais neurônios acendem.
- Sinapses em curvas que se arqueiam para fora: cada neurônio ligado a três vizinhos próximos e a um ou dois mais distantes. Brilho maior perto dos neurônios e luz correndo pelas fibras, calculada no shader.
- Feixes longos entre as áreas que se relacionam nos dados, contornando o cérebro por fora. Discretos em repouso e acesos na área em foco.
- Canvas opaco. Não esconda linhas pintando de preto: retire-as da geometria, senão viram manchas escuras.

**Interação e painel**
- Câmera inicial de perfil, um pouco acima, com rotação lenta e arraste.
- Rótulos com linhas-guia nas laterais, sem sobreposição, seguindo o lado visível do cérebro.
- Clicar em uma área (no cérebro, no rótulo ou na lista) aproxima a câmera, escurece as outras e abre um painel com resumo, itens e conexões clicáveis. O clique deve pegar só o que está virado para a câmera.
- Ao abrir uma área interna, o córtex fica translúcido.
- No celular, o painel sobe de baixo e o cérebro continua visível acima dele.
- Respeite a preferência do sistema por menos movimento. Esc fecha o painel.

**Antes de entregar**
Abra a página e olhe: confira a vista inicial, uma área externa, uma interna e a largura de 400 px. Corrija rótulos cortados, formas que não pareçam um cérebro e erros no console.
