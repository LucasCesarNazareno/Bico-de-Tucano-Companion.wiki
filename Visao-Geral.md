#  Visão Geral e Arquitetura

O aplicativo **Bico de Tucano Companion** foi estruturado para ser leve, intuitivo e organizado, facilitando a navegação do usuário entre lore, personagens e receitas culinárias.

---

##  Estrutura de Navegação

* **Tela Inicial (Hub):** Tela principal contendo o logotipo do tucano e cartões de acesso rápido para as principais seções.
* **Bottom Navigation Bar (Barra Inferior):** Permite acesso rápido e direto às abas principais:
  1. `Início`
  2. `Personagens`
  3. `Fases`
  4. `Mecânicas`
  5. `Jogo`
  6. `Athenovie`

---

##  Fonte de Dados (`assets/initia.json`)
O aplicativo faz a leitura de dados de forma assíncrona utilizando um arquivo estruturado em JSON armazenado nos assets (`assets/initia.json`). Ele carrega textos, biografias e ingredientes usando `rootBundle.loadString` e `json.decode`.