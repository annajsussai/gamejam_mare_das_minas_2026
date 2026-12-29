<div align="center">
  <h1>Entre Marés</h1>
  <p><strong>Jogo educativo de simulação em 2D sobre gestão costeira e cultura oceânica</strong></p>
  <p><em>O mar dá pistas, a decisão? É sua.</em></p>
</div>

<div align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E" alt="JavaScript">
  <img src="https://img.shields.io/badge/Canvas-2D-blueviolet" alt="Canvas 2D">
  <img src="https://img.shields.io/badge/Game%20Jam-Maré%20das%20Minas-1E90FF" alt="Maré das Minas Game Jam">
  <img src="https://img.shields.io/badge/Ano-2026-006400" alt="Ano 2026">
</div>

<div align="center">
  <p><a href="https://annajsussai.github.io/gamejam_mare_das_minas_2026/"><strong>🔗 Jogue agora</strong></a></p>
</div>

Em **Entre Marés**, o jogador assume a autoridade de um porto. A cada navio, com um manifesto de carga e informações incompletas, é preciso decidir quem entra e quem é recusado, observando a maré e protegendo o ecossistema costeiro. O jogo é gratuito e roda no navegador do computador. No celular também abre, mas com limitações.

<div align="center">
  <img src="./preview/capa.jpeg" alt="Capa do jogo Entre Marés com o logo da Maré das Minas Game Jam" width="100%">
</div>

<p align="center"><em>Um porto, três dias, muitas decisões.</em></p>

### Motivação

O jogo foi criado nos dias **26 e 27 de setembro de 2026**, durante a **Maré das Minas Game Jam**, no **Parque Tecnológico de Santos**. Uma game jam é uma maratona de criação em que a equipe transforma uma ideia em protótipo jogável em pouquíssimo tempo. A Maré das Minas busca incentivar pessoas historicamente deixadas de lado no desenvolvimento de jogos a criar, se arriscar e ocupar esse espaço. O tema desta edição foi a causa oceânica e a preservação da fauna e da flora marinhas.

Mais do que ensinar conceitos isolados, o Entre Marés trabalha a **cultura oceânica**: a compreensão de como o oceano influencia a nossa vida e de como as nossas escolhas influenciam o oceano. Ao decidir quem entra no porto, o jogador percebe que maré, poluição e espécies invasoras são partes de um mesmo sistema, que conecta economia e ecossistema costeiro.

### Equipe Purple Current

**Mariana, Letícia, Raíssa** e **Anna** reuniram arte, programação, roteiro, UI/UX e som, com o apoio de mentores de áreas como programação, game design e biologia.

## 📃 Funcionamento

<div align="center">
  <img src="./preview/objetivos.jpeg" alt="Tela com os objetivos do jogador" width="85%">
</div>

<p align="center"><em>Os objetivos são apresentados após a introdução narrativa.</em></p>

<div align="center">
  <table>
    <thead>
      <tr><th width="10%">Passo</th><th width="30%">Etapa</th><th width="60%">Descrição</th></tr>
    </thead>
    <tbody>
      <tr><td>1</td><td><strong>Introdução</strong></td><td>Narrativa de abertura e apresentação dos objetivos.</td></tr>
      <tr><td>2</td><td><strong>Tutorial</strong></td><td>O Gestor apresenta a maré, o manifesto e seis tipos de embarcação.</td></tr>
      <tr><td>3</td><td><strong>Inspeção</strong></td><td>Análise do manifesto de cada navio e da condição da maré.</td></tr>
      <tr><td>4</td><td><strong>Decisão</strong></td><td>Autorizar ou recusar a entrada no porto, com alertas sobre as consequências de autorizações perigosas.</td></tr>
      <tr><td>5</td><td><strong>Relatórios</strong></td><td>Balanço ao fim de cada dia e relatório final com o estado do ecossistema.</td></tr>
    </tbody>
  </table>
</div>

### Manifesto de carga

Cada embarcação informa nome, rota, carga declarada, porte e nível de toxicidade. No tutorial, o manifesto traz também o risco ambiental e observações do Gestor.

<div align="center">
  <img src="./preview/manifesto_de_carga.jpeg" alt="Manifesto de carga com os botões Autorizar e Recusar" width="85%">
</div>

<p align="center"><em>Nem toda ameaça é evidente: é preciso cruzar as informações antes de decidir.</em></p>

### A maré

Navios grandes precisam de mais profundidade. Se forem autorizados durante a **maré baixa**, podem encalhar. A régua no canto do cenário indica a condição do porto.

<div align="center">
  <img src="./preview/mare.jpeg" alt="Gestor explicando a influência da maré, com a régua destacada" width="85%">
</div>

### Aprendizado durante o jogo

Antes das decisões do tutorial, legendas e falas explicam os tipos de carga e seus riscos, como a bioinvasão associada à água de lastro.

<div align="center">
  <img src="./preview/tutorial.jpeg" alt="Explicação sobre espécies invasoras durante o tutorial" width="85%">
</div>

## 🌊 Conceitos Abordados

- **Marés e navegação:** a profundidade disponível define se um navio grande pode entrar com segurança.
- **Cargas perigosas:** resíduos e substâncias tóxicas podem contaminar o ambiente costeiro.
- **Bioinvasão:** organismos transportados na água de lastro podem competir com espécies nativas.
- **Pesca irregular:** práticas fora das regras prejudicam os recursos e o ambiente marinho.
- **Economia e conservação:** o porto precisa receber cargas essenciais sem colocar o ecossistema em risco.

## 🛠️ Tecnologias Utilizadas

<div align="center">
  <table>
    <thead>
      <tr><th width="30%">Categoria</th><th width="70%">Tecnologias</th></tr>
    </thead>
    <tbody>
      <tr><td><strong>Frontend</strong></td><td><code>HTML5</code>, <code>CSS3</code>, <code>JavaScript Vanilla</code></td></tr>
      <tr><td><strong>Renderização</strong></td><td><code>Canvas 2D</code></td></tr>
      <tr><td><strong>Estilização</strong></td><td><code>Tailwind CSS</code> (via CDN)</td></tr>
      <tr><td><strong>Áudio</strong></td><td><code>HTML5 Audio</code> (trilha, ambiente e efeitos sonoros)</td></tr>
    </tbody>
  </table>
</div>

## 🎨 Design e Experiência do Usuário

- Estética em pixel art, com cenário portuário e paleta inspirada no mar.
- Narração com efeito de digitação e tutorial guiado com destaques visuais.
- Manifesto de carga apresentado como documento da autoridade portuária.
- Trilha e efeitos sonoros que acompanham cliques, documentos, navios e o oceano.

---

<p align="center"><em>Criado pela equipe Purple Current (Anna Júlia Sussai, Letícia Sergento, Mariana Prata Leite e Raíssa Patrícia da Silva) na Maré das Minas Game Jam 2026.</em></p>
