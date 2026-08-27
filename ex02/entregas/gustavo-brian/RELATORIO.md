# Relatório de correções

**Nome:** Brian Gustavo de Oliveira Brandão
**Data:** 27/08/2026

---

## Alteração 1

**Onde estava o problema:** Na tag `<html>` do arquivo `ingressos.html`.

**Por que era um problema:** Faltava a indicação do idioma da página; leitores de tela utilizam essa informação para carregar o sintetizador de voz e as regras de pronúncia corretas.

**O que mudei:** Adicionei o atributo `lang="pt-BR"` na tag `<html>`.

**Critério do WCAG:** 3.1.1 — Idioma da Página (nível A)

---

## Alteração 2

**Onde estava o problema:** Na estrutura geral do HTML (`ingressos.html`), onde `div`s genéricas eram usadas para denotar topo, menu, conteúdo e rodapé.

**Por que era um problema:** Impedia que usuários de leitor de tela usassem atalhos de navegação por marcos (landmarks) para saltar diretamente às seções principais da página.

**O que mudei:** Substituí as `div`s genéricas pelas tags semânticas `<header>`, `<nav>`, `<main>` e `<footer>`.

**Critérios do WCAG:** 1.3.1 — Informações e Relações (nível A); 2.4.1 — Redirecionar Blocos (nível A)

---

## Alteração 3

**Onde estava o problema:** No menu de navegação (`<div class="menu-portal">`).

**Por que era um problema:** Os links usavam `javascript:location.href` sem URLs válidas e o texto visual/anunciado era apenas um ponto (`.`), tornando-os ininteligíveis para leitores de tela (além de inacessíveis, caso o JavaScript esteja inativo).

**O que mudei:** Substituí os `javascript:` por `href`s normais (`inicio.html`, `ingressos.html`, `contato.html`), e também troquei os pontos pelos nomes visíveis das páginas. Além disso, adicionei `aria-current="page"` à página atual.

**Critérios do WCAG:** 2.4.4 — Finalidade do Link (em Contexto) (nível A); 4.1.2 — Nome, Função, Valor (nível A)

---

## Alteração 4

**Onde estava o problema:** Uso das imagens `titulo-precos.png` e `telefone.png` em vez de texto HTML.

**Por que era um problema:** Textos incorporados em imagens perdem qualidade ao receber zoom e não respeitam as configurações de fonte/cor personalizadas por usuários com baixa visão ou dislexia.

**O que mudei:** Substituí `titulo-precos.png` pela tag de título `<h1>Tabela de preços</h1>`; fiz o mesmo com `telefone.png`, inserindo em seu lugar um parágrafo `<p class="telefone-contato">` contendo o número correspondente.

**Critério do WCAG:** 1.4.5 — Imagens de Texto (nível AA)

---

## Alteração 5

**Onde estava o problema:** Na estrutura da tabela de preços (`<table class="tabela-precos">`).

**Por que era um problema:** Células de cabeçalho usavam `<td>` genérico, impedindo que leitores de tela associassem as linhas e colunas aos dados durante a leitura. Além disso, siglas como INT, MEI, EST e IDO não possuíam explicação textual imediata.

**O que mudei:** Adicionei `<caption>`, `<thead>` e `<tbody>`, utilizei `<th>` com `scope="col"` e `scope="row"`, adicionei `colspan="5"` na linha de seção e envolvi as siglas na tag `<abbr title="...">`.

**Critério do WCAG:** 1.3.1 — Informações e Relações (nível A); 3.1.4 — Abreviações (nível AAA).

---

## Alteração 6

**Onde estava o problema:** Em `<div class="botao-falso">` e `<div class="titulo-falso">`.

**Por que era um problema:** `div` não é um elemento interativo nem de cabeçalho. O botão não recebia foco por teclado (tecla Tab) nem respondia às teclas Enter/Espaço, e o título não era reconhecido na estrutura de navegação do leitor de tela.

**O que mudei:** Substituí a `div` de título por `<h2>Compra por telefone</h2>`, e a `div` do botão pelo elemento nativo `<button type="button" class="botao-falso">`.

**Critério do WCAG:** 2.1.1 — Teclado (nível A); 4.1.2 — Nome, Função, Valor (nível A)

---

## Alteração 7

**Onde estava o problema:** No arquivo `css/estilo.css`, a regra `outline: none;` removia a indicação de foco visual.

**Por que era um problema:** Usuários que navegam exclusivamente pelo teclado não conseguem ver qual elemento (link ou botão) está selecionado no momento.

**O que mudei:** Removi a anulação do outline e defini um estilo visível de foco (`outline: 3px solid #0f3c78; outline-offset: 2px;`).

**Critério do WCAG:** 2.4.7 — Foco Visível (nível AA)

---

## Alteração 8

**Onde estava o problema:** Nas cores das classes `.texto-apoio` e `.rodape-portal` (`#a8b0bb`), em relação ao texto do menu `.menu-portal a` (`#5a7aa3`).

**Por que era um problema:** O contraste entre a cor do texto e o fundo do elemento era inferior a 4.5:1, dificultando a leitura para pessoas com baixa visão.

**O que mudei:** Alterei as cores dos textos de apoio e rodapé para `#595959` e do menu para `#ffffff`, atingindo a taxa de contraste mínima exigida.

**Critério do WCAG:** 1.4.3 — Contraste (Mínimo) (nível AA)

---

## Alteração 9

**Onde estava o problema:** Ausência do recurso de tradução para Libras na página `ingressos.html`.

**Por que era um problema:** Isso cria uma barreira de comunicação para pessoas surdas que dependem da Língua Brasileira de Sinais.

**O que mudei:** Adicionei a estrutura de código e o script do widget do VLibras ao final do `body`.

**Critério do WCAG:** 1.2.6 — Linguagem de Sinais (nível AAA); além disso, também faz parte das Diretrizes de Acessibilidade do Governo Digital (eMAG)

---

## Verificação final

**Percorri a página inteira usando apenas o teclado:**
(X) sim   ( ) não

**Consegui alcançar e acionar todos os elementos interativos:**
(X) sim   ( ) não

**Ouvi a página com leitor de tela do começo ao fim:**
(X) sim   ( ) não

**O que o leitor de tela ainda anuncia de forma confusa, se houver:**
Pessoalmente não consegui observar nenhum problema ao fazer o teste com leitor de tela; todos os elementos estão sendo narrados como deveriam, de forma simples de entender.

---

## Observações

N/A