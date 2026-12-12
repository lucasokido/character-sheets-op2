<p align="center">
  <a href="https://lucasokido.github.io/character-sheets-op2/">
    <img src=".github\assets\banner.png" alt="Ordem Paranormal 2 — Gerador de Fichas de Personagem" width="100%">
  </a>
</p>

<p align="center">
  <a href="https://lucasokido.github.io/character-sheets-op2/"><img alt="Abrir o Gerador" src="https://img.shields.io/badge/%E2%9C%A8%20Abrir%20Gerador-d93829?style=for-the-badge&labelColor=0b0b0c"></a>
  <a href="https://github.com/lucasokido/character-sheets-op2"><img alt="Dar uma estrela no GitHub" src="https://img.shields.io/github/stars/lucasokido/character-sheets-op2?style=for-the-badge&logo=github&label=Estrela&labelColor=0b0b0c&color=529e38"></a>
  <a href="#-como-usar-na-prática"><img alt="Guia Rápido" src="https://img.shields.io/badge/Guia%20de%20Uso-2c7bb6?style=for-the-badge&labelColor=0b0b0c"></a>
  <a href="https://github.com/lucasokido/character-sheets-op2/fork"><img alt="Fazer um Fork" src="https://img.shields.io/badge/Rode%20o%20seu-fa%C3%A7a%20um%20fork-f0b45e?style=for-the-badge&logo=github&labelColor=0b0b0c"></a>
</p>

<p align="center">
  <img alt="Sistema" src="https://img.shields.io/badge/Sistema-Ordem%20Paranormal%202-d93829?style=flat-square">
  <img alt="Arquitetura" src="https://img.shields.io/badge/Arquitetura-Single--File%20HTML-529e38?style=flat-square">
  <img alt="Armazenamento" src="https://img.shields.io/badge/Dados-100%25%20Local%20(JSON)-2c7bb6?style=flat-square">
</p>

<p align="center">
  <b>Crie, personalize e gerencie fichas completas de agentes para <i>Ordem Paranormal 2</i><br>
  diretamente no navegador — com cálculos automáticos, visual fiel às fichas oficiais e exportação em JSON.</b>
</p>

<p align="center">
  <img src=".github\assets\character-sheet.gif" alt="Demonstração interativa do gerador de fichas: distribuição de atributos, perícias, troca de classe, recursos e habilidades personalizadas" width="92%">
</p>

---

## Por que usar este gerador?

Montar e atualizar fichas durante uma campanha exige controlar pools de pontos diferentes, recalcular PV/PD a cada subida de nível e acompanhar cargas de habilidades em tempo real. Este projeto reúne tudo em uma **página única, leve e sem necessidade de cadastro ou servidor**.

| | |
|---|---|
| 🎨 **Identidade Visual Fiel & Temática** | Interface inspirada diretamente no layout das fichas de referência: fundo texturizado escuro, bordas ornamentais, faixas inclinadas, ícones geométricos distintos para cada dado (`d4`, `d6`, `d8`, `d10`, `d12`) e paleta dinâmica que muda conforme a classe (**Executor** em vermelho, **Vigilante** em verde e **Analista** em azul). |
| 🎲 **Compra de Atributos (5 Pontos)** | Distribua **5 pontos** entre **Físico**, **Mente** e **Emoção** seguindo a tabela progressiva (`d4: 0`, `d6: 1`, `d8: 2`, `d10: 3`, `d12: 4`), com bloqueio automático caso o limite seja atingido. |
| 📚 **20 Perícias com Cálculo Dinâmico** | Navegue com setas `<` e `>` em cada uma das 20 perícias até `d12`. O orçamento de pontos atualiza automaticamente conforme **`Mente (valor cheio) + (2 × Nível)`**, pulando degraus que ultrapassem o saldo disponível. |
| ❤️ **PV, PD e Pontos de Recurso (`4 × Nível`)** | Cálculo em tempo real de **PV Máximo** (`Físico + Nível + Recurso PV`) e **PD Máximo** (`Emoção + Nível + Recurso PD`), com alocação rápida via setas `<` e `>`, marcadores clicáveis para controle durante a sessão e *tooltips* explicativos ao pausar o cursor por 1 segundo. |
| 🛡️ **Classes e Rastreadores Interativos** | Escolha entre **Executor** (*Ímpeto* com barra de 3 espaços clicáveis), **Analista** (*Avaliação* com controle de até `2d4` acumulados) e **Vigilante** (*Prontidão* com ativação de turno extra). |
| ✍️ **Criador de Habilidades Customizadas** | Adicione poderes, rituais ou habilidades de origem com título, editor de texto formatado (**negrito** na cor da classe e listas em pontos), notas e barras personalizáveis com texto configurável para estados ativo e inativo. |
| 💾 **Exportação e Importação em JSON** | Exporte toda a ficha (incluindo pontos gastos, estado atual de PV/PD, cargas e habilidades criadas) para um arquivo `.json` e importe novamente a qualquer momento. |

---

## Veja na prática

<p align="center">
  <img src=".github\assets\character-sheet.png" alt="Visão geral da ficha preenchida mostrando atributos, lista de perícias à esquerda e status de classe, PV/PD e habilidades à direita" width="92%">
</p>

Funciona diretamente no navegador, sem instalações. **[Acessar o Gerador →](https://lucasokido.github.io/character-sheets-op2/)**

---

## Como usar na prática

### 1. Configuração Básica e Nível
* Preencha o **Nome do Agente** no topo esquerdo.
* Selecione a **Classe** (**Executor**, **Analista** ou **Vigilante**) e o **Nível** (`1` a `20`). A cor de destaque da ficha e a habilidade principal mudam instantaneamente.

### 2. Distribuição de Atributos, Perícias e Recursos
Na barra superior, você acompanha em tempo real os três saldos disponíveis:
* **Pontos de Atributo (`5` fixos):** Use `-` e `+` ao lado de *Físico*, *Mente* e *Emoção*.
* **Pontos de Perícia (`Mente + 2 × Nível`):** Use `<` e `>` ao lado esquerdo de cada perícia para definir o dado de treinamento (`d4` a `d12`).
* **Pontos de Recurso (`4 × Nível`):** Use `<` e `>` logo acima dos quadradinhos de **PV** e **PD** para converter pontos de recurso em vida ou determinação máxima.

> 💡 **Dica:** Pare o mouse por **1 segundo** sobre os blocos coloridos de **PV**, **PD** ou sobre os contadores da barra superior para visualizar a fórmula exata aplicada ao seu personagem.

<p align="center">
  <img src=".github\assets\interactive-rescource.gif" alt="Detalhe dos controles de PV, PD, Pontos de Recurso e tooltips explicativos" width="80%">
</p>

### 3. Criando Habilidades Personalizadas
1. Clique em **`+ Nova Habilidade`** abaixo da habilidade da sua classe.
2. Defina o **Título** e escreva a **Descrição** usando a barra de formatação (`Negrito` aplica automaticamente a cor temática da classe; `• Lista` cria tópicos).
3. Configure opcionalmente o **Nome da Barra**, a **Quantidade de Barras** (`0` a `20`), **Notas** laterais e textos internos para quando cada barra estiver inativa ou ativada.
4. Clique em **Salvar Habilidade**. Você pode editar ou excluir qualquer habilidade customizada posteriormente.

<p align="center">
  <img src=".github\assets\interactive-skill.gif" alt="Painel de criação e edição de habilidades personalizadas com barras configuráveis" width="80%">
</p>

### 4. Salvando e Carregando Fichas (`.json`)
* Clique em **Exportar JSON** na barra superior para baixar um arquivo `<nome>_op2.json` contendo todo o estado atual da ficha.
* Para continuar jogando depois ou compartilhar com o mestre, clique em **Importar JSON** e selecione o arquivo salvo.

---

## Regras Implementadas (Resumo Rápido)

| Mecânica | Fórmula / Regra no Sistema |
| :--- | :--- |
| **Custo por Passo de Dado** | `d4 = 0 pt` · `d6 = 1 pt` · `d8 = 2 pts` · `d10 = 3 pts` · `d12 = 4 pts` |
| **Pontos de Atributo** | `5 pontos` totais distribuídos entre Físico, Mente e Emoção |
| **Pontos de Perícia** | `Valor cheio do dado de Mente + (2 × Nível)` (máximo `d12` por perícia) |
| **Pontos de Recurso** | `4 × Nível` (distribuíveis livremente entre PV e PD) |
| **PV Máximo** | `Valor cheio de Físico + Nível + Pontos de Recurso em PV` |
| **PD Máximo** | `Valor cheio de Emoção + Nível + Pontos de Recurso em PD` |

---

## Como rodar localmente ou fazer seu fork

Todo o código da aplicação está contido em um único arquivo (`index.html`), sem dependências de build ou servidores externos.

1. **[Faça um fork deste repositório](https://github.com/lucasokido/character-sheets-op2/fork)** ou clone-o na sua máquina:
   ```bash
   git clone https://github.com/lucasokido/character-sheets-op2.git
   cd character-sheets-op2
   ```
2. Abra o arquivo `index.html` diretamente em qualquer navegador moderno (Chrome, Firefox, Edge, Safari) ou inicie um servidor local simples:
   ```bash
   python -m http.server 8000
   # Acesse http://localhost:8000
   ```
3. Para publicar sua própria versão no **GitHub Pages**, ative em **Settings → Pages → Deploy from a branch → `main` / `/ (root)`**.

---

<p align="center">
  Se este gerador ajudou na sua mesa, considere <b>dar uma estrela ⭐ no repositório</b>!
</p>

<p align="center">
  <img src=".github\assets\selo-licenca-ordem.png" alt="Conteúdo não-oficial de Ordem Paranormal" width="30%">
</p>