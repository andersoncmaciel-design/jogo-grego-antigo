# 🏛️ ΣΟΦΙΑ (SOPHIA) — Sabedoria Clássica: Desafio de Grego Antigo

Jogo web educacional e interativo dedicado à filosofia, literatura e língua grega clássica (**Grego Antigo Politônico**). O jogador deve reconstruir célebres citações originais de pensadores da Antiguidade a partir de suas traduções em português e de um banco de palavras embaralhadas.

---

## ✨ Funcionalidades

- **Acervo com 50 Citações Clássicas:** Frases originais em grego antigo politônico acompanhadas de tradução, nome do autor e período histórico (incluindo Sócrates, Platão, Aristóteles, Heráclito, Epicuro, Homero, Sófocles, Eurípides, Epicteto, Marco Aurélio, entre outros).
- **Mecânica de Construção de Frases:** Interface interativa baseada em *chips* de palavras clicáveis que alternam dinamicamente entre o **Banco de Palavras** embaralhado e a **Área de Resposta**, com opção de limpar a seleção a qualquer momento.
- **Acompanhamento de Desempenho em Tempo Real:** Painel superior exibindo o progresso (`Questão 1 / 50`), a pontuação acumulada (`+100` pontos por acerto) e o índice de precisão percentual.
- **Feedback Imediato e Educativo:** Validação instantânea com efeitos visuais (confetes nos acertos) e exibição da ordem original correta em grego antigo em caso de erro.
- **Sistema de Títulos Clássicos (Ranking):** Ao concluir as 50 questões, o jogador recebe um título honorífico baseado em sua precisão final:
  - `>= 95%`: 🏛️ **Σοφός τῆς Ἀθήνας** — *Sábio de Atenas*
  - `>= 80%`: 📜 **Φιλόσοφος** — *Filósofo*
  - `>= 60%`: 🎓 **Μαθητής** — *Discípulo Clássico*
  - `>= 40%`: 🏛️ **Ἀκαδημαϊκός** — *Acadêmico*
  - `< 40%`: 📜 **Ἀναγνώστης** — *Leitor dos Clássicos*

---

## 🛠️ Tecnologias e Bibliotecas

- **HTML5 & JavaScript (Vanilla ES6+):** Embaralhamento de questões e tokens (`shuffleArray` / `tokenizeGreek`), gerenciamento de estado do jogo e manipulação dinâmica do DOM.
- **[Tailwind CSS](https://tailwindcss.com/) (via CDN):** Estilização responsiva e paleta personalizada inspirada no Mar Egeu (`aegean`) e detalhes em dourado clássico (`greekGold`).
- **[Google Fonts](https://fonts.google.com/):**
  - **Tipografia Grega Politônica:** *GFS Didot* e *Noto Serif Greek* para suporte completo a acentos e espíritos do grego antigo.
  - **Tipografia Clássica e Interface:** *Cinzel Decorative*, *Cinzel* e *Raleway*.
- **[Font Awesome](https://fontawesome.com/) (`v6.4.0`):** Ícones de interface.
- **[Canvas Confetti](https://www.kirilv.com/canvas-confetti/) (`v1.6.0`):** Animações de celebração ao acertar questões e concluir o desafio.

---

## 🚀 Como Executar

Por ser uma aplicação front-end autocontida em um único arquivo HTML, não há necessidade de instalação de dependências ou servidor back-end:
