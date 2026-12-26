# Gerador de Rótulo Postal

![Logo](assets/logo.svg)

Ferramenta web de arquivo único para montar e imprimir rótulos postais de **8,0 × 6,0 cm**, com **8 rótulos por folha A4** — sem instalar nada, sem servidor e sem dependências.

![Captura de tela do Gerador de Rótulo Postal](docs/screenshot.png)

## Por que ele existe

Criei o gerador porque a equipe tinha que preencher o rótulo manualmente, e isso às vezes fazia a gente perder tempo escrevendo. Com ele, você digita os dados uma vez, monta a folha com quantos rótulos precisar e imprime tudo de uma vez, legível e no tamanho certo.

## Funcionalidades

- Formulário com destino/centralizador, origem, espécie, peso (kg) e selo plástico — peso e selo podem ficar em branco para preencher à mão depois.
- **Adicionar à folha**: acumula rótulos diferentes na mesma folha (depois de adicionar, o destino fica selecionado para você só digitar o próximo).
- **Gerar só este(s)** e **Folha cheia (8 iguais)**: atalhos para repetir o mesmo rótulo.
- Quantidade de cópias por vez (1 a 64), com folhas A4 extras geradas automaticamente.
- Lista dos rótulos da folha: toque em um para recarregar os dados no formulário, ou remova individualmente.
- Linhas de corte tracejadas opcionais ao redor de cada rótulo.
- **Imprimir / Salvar PDF**: abre a folha em uma nova aba, só com os rótulos, pronta para imprimir ou salvar.
- Os rótulos e o rascunho do formulário ficam salvos no navegador (`localStorage`), então fechar e reabrir a página não perde o trabalho.
- Layout responsivo (funciona bem no celular) e modo escuro conforme o tema do sistema.

## Como usar

1. Abra o arquivo [`index.html`](index.html) em qualquer navegador moderno. É só isso — não há build nem instalação.
2. Preencha os dados e use **Adicionar à folha**, **Gerar só este(s)** ou **Folha cheia (8 iguais)**.
3. Toque em **Imprimir / Salvar PDF** e, na aba que abrir, use o menu do navegador (⋮ ou compartilhar) → **Imprimir**. Para salvar, escolha **“Salvar como PDF”** como destino.

### Na hora de imprimir

- Papel **A4**, orientação **retrato**.
- Escala **100%** — sem “ajustar à página”.
- Margens: **nenhuma**.
- Ative **gráficos de fundo** (para a faixa preta POSTAL sair na impressão).
- Confira o primeiro rótulo com a régua: ele deve medir **8,0 × 6,0 cm**.

## Como adaptar para a sua operação

Os códigos impressos no canto do rótulo (`00000000-0` e `FC0000 / 00`) são **códigos de exemplo**. Para usar os da sua unidade, abra o `index.html`, procure por `00000000-0` na função `labelHTML` e troque pelos seus. No mesmo lugar fica a marca genérica do rótulo (o envelope com o texto POSTAL, na variável `LOGO_SVG`), caso queira substituir pelo símbolo da sua operação.

## Tecnologias

- HTML, CSS e JavaScript puros, em **um único arquivo** (`index.html`), sem dependências e sem etapa de build.
- A geometria da folha e do rótulo é definida em milímetros no CSS, para a impressão sair no tamanho real.
- Persistência local com `localStorage`.

## Licença

Distribuído sob a licença [MIT](LICENSE).

---

Desenvolvido por [Douglas](https://www.linkedin.com/in/devdouglas97/)
