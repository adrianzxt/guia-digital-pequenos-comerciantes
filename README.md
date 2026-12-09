# Guia Digital para Pequenos Negócios

Site em HTML e Tailwind CSS para apresentar barreiras, possíveis caminhos, ferramentas digitais e referências para pequenos negócios.

## Tecnologias

- HTML
- Tailwind CSS 4
- CLI do Tailwind para compilar o CSS

O site não usa JavaScript próprio. Os links, o menu, o botão de voltar ao topo, o compartilhamento e as perguntas expansíveis funcionam com HTML e recursos do navegador.

## Estrutura

- `src/index.html`: página inicial
- `src/pages/`: páginas do guia
- `src/input.css`: entrada do Tailwind
- `src/output.css`: CSS compilado

## Como abrir

1. Abra o terminal na pasta do projeto.
2. Instale as dependências com `npm install`.
3. Gere o CSS com `npm run build`.
4. Abra `src/index.html` no navegador ou use o Live Server.

Para recompilar automaticamente enquanto edita, use `npm run watch`.
