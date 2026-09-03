# Relatório de correções

**Nome:** Beatriz Helena
**Data:** 01 de setembro de 2026

---

## Alteração 1

**Onde estava o problema:**
A página não possuía um link para pular diretamente para o conteúdo principal.

**Por que era um problema:**
Pessoas que utilizam teclado ou leitor de tela precisavam percorrer o cabeçalho e o menu antes de chegar ao conteúdo.

**O que mudei:**
Adicionei o link **“Pular para o conteúdo principal”**, direcionando para o main.

**Critério do WCAG:** 2.4.1 – Bypass Blocks (Nível A)

---

## Alteração 2

**Onde estava o problema:**
A estrutura da página não estava suficientemente organizada para a navegação por tecnologias assistivas.

**Por que era um problema:**
Leitores de tela dependem da estrutura semântica para identificar regiões, títulos e conteúdos da página.

**O que mudei:**
Organizei a página utilizando header, nav, main, section e footer, além de utilizar títulos h1 e h2 corretamente.

**Critério do WCAG:** 1.3.1 – Info and Relationships (Nível A)

---

## Alteração 3

**Onde estava o problema:**
A tabela de preços não possuía uma estrutura semântica adequada para identificação das informações.

**Por que era um problema:**
Usuários de leitores de tela poderaim ter dificuldade para relacionar cada preço ao espetáculo e à categoria correspondente.

**O que mudei:**
Adicionei caption, cabeçalhos com th, scope="col" e scope="row", além de thead e tbody.

**Critério do WCAG:** 1.3.1 – Info and Relationships (Nível A)

---

## Alteração 4

**Onde estava o problema:**
Os elementos interativos não apresentavam um destaque visual adequado durante a navegação pelo teclado.

**Por que era um problema:**
Usuários que navegam sem mouse poderiam ter dificuldade para identificar qual elemento estava selecionado.

**O que mudei:**
Adicionei estilos:focus-visible aos links e botões, com destaque visual de foco.

**Critério do WCAG:** 2.4.7 – Focus Visible (Nível AA)

---

## Alteração 5

**Onde estava o problema:**
O menu e o rodapé apresentavam baixo destaque visual e pouca diferenciação dos elementos interativos.

**Por que era um problema:**
A falta de contraste e de difernciação poderia dificultar a percepção dos elementos por usuários com baixa visão.

**O que mudei:**
Ajustei cores, contraste, bordas espaçamento, estados de foco e estados de interação do menu e do rodapé.

**Critério do WCAG:** 1.4.3 – Contrast (Minimum) (Nível AA) / 1.4.11 – Non-text Contrast (Nível AA)

---

## Alteração 6

**Onde estava o problema:**
A página não possuía um recurso próprio para leitura do conteúdo em voz alta.

**Por que era um problema:**
A leitura em voz alta pode auxiliar usuários que possuem dificuldade para acessar ou acompanhar visualmente o conteúdo.

**O que mudei:**
Adicionei um botão **“Ler página”**, utilizando a API de síntese de voz do navegador, com opção de iniciar e interromper a leitura.

**Critério do WCAG:**
funciona como recurso adiciona de acessibilidade e não substitui o leitor de tela.

---

## Alteração 7

**Onde estava o problema:**
A página precisava ser testada quanto à navegação sem utilização do mouse.

**Por que era um problema:**
Usuários com deficiência motora ou visual podem depender do teclado para navegar e utilizar o site.

**O que mudei:**
Utilizei elementos HTML nativos, como a e button, garantindo que os elementos interativos possam ser alcançados e acionados pelo teclado.

**Critério do WCAG:** 2.1.1 – Keyboard (Nível A)

---
## Alteração 8

**Onde estava o problema:**
Algumas informações textuais do conteúdo principal estavam apresentadasapenas em imagens.

**Por que era um problema:**
Informações em imagens podem não ser acessíveis adequadamente por leitores de tela e também dificultam a ampliação e leitura do conteúdo.

**O que mudei:**
Retirei as imagens que continham informações textuais e inseri essas informações diretamente como texto no HTML da página.

**Critério do WCAG:** 1.4.5 – Imagens de Texto (Nível AA)

---

## Verificação final

**Percorri a página inteira usando apenas o teclado:**
sim

**Consegui alcançar e acionar todos os elementos interativos:**
sim

**Ouvi a página com leitor de tela do começo ao fim:**
sim

**O que o leitor de tela ainda anuncia de forma confusa, se houver:**
Não foram identificados problemas que impedissem o acesso às informações principais da página, no entanto, a leitura é vagarosa e demora a chegar aos itens corretos.

---

## Observações

