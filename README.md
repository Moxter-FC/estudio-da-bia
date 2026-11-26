# Estúdio da Bea

O editor onde a **Bea** desenha o site do **Peter**, o nosso satélite em forma de cubo, direto do celular e sem escrever código.

- **`index.html`**: o estúdio. Abra no celular, toque em "Adicionar", escolha blocos, mude cores, fontes e textos.
- **`exemplo.html`**: um site de exemplo gerado pelo estúdio, com os dados de uma missão simulada (o Peter sobe 1 km dentro de um foguete, é solto e desce de paraquedas).

## Como funciona

- Tudo o que a Bea faz fica salvo **no aparelho dela** (no navegador). Para mandar o design, use **Mais → Mandar o design para alguém** ou **Copiar design**.
- O design é um arquivo `.json`. É a partir dele que o app de verdade vai ser montado.
- **Mais → Abrir arquivo do Peter (.csv)** carrega os dados reais que o Peter gravou, e o site inteiro se redesenha. O estúdio reconhece colunas como `tempo`/`ms`, `altitude`, `pressao`, `temperatura`, `umidade`, `ax`/`ay`/`az`, `bateria`, `lat`/`lon`.

## Blocos

- **Estrutura:** menu, capa, título, texto, imagem, botão, divisória, espaço, rodapé.
- **Sobre o projeto:** assinatura, equipe, cartões, ficha técnica, frase em destaque, galeria, perguntas, contagem regressiva.
- **Dados do Peter:** número em destaque, gráfico de linha, barras por fase, medidor, replay da missão, fases da missão, trajetória, tabela, checklist, carregar dados.

Design do site: Bea.
