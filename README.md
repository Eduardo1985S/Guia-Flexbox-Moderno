# Guia Flexbox Moderno

Aprenda CSS Flexbox na prática, com exemplos que você mexe. Versão modernizada do [Guia-Completo-Flexbox](https://github.com/Eduardo1985S/Guia-Completo-Flexbox), de Eduardo Correia.

A demo original continua no ar como referência: https://guia-completo-flexbox.vercel.app/

## O que é

Um guia interativo em português, em um único arquivo `index.html` com uma folha de estilo em `css/styles.css`. Nada para instalar: é só abrir o arquivo no navegador.

O guia cobre as 12 propriedades do Flexbox — do container e dos itens — com demonstrações visuais e controles interativos (botões, sliders e seletores) que aplicam cada valor ao vivo. Além disso, esta versão traz o que faltava no original:

- **Gap** — o espaçamento moderno, com teste interativo (0, 8, 16 e 32px)
- **Flex ou Grid?** — quando usar cada um, com tabela de decisão
- **Padrões de verdade** — navbar, grade de cards, centralizar e rodapé no fim da página, com código pronto para copiar
- **Armadilhas comuns** — `min-width: auto` estourando o container, esquecer o `flex-wrap`, confundir `align-content` com `align-items` e `flex: 1` vs `flex: auto`
- **Suporte nos navegadores** — o que funciona em todo lugar e o que pede atenção
- **Botão de copiar** em todos os trechos de código

## O que mudou no visual

O original tinha a cara de template pronto: gradiente roxo e azul, cards arredondados com sombra, emoji em todos os títulos. A versão moderna foi refeita com identidade própria, no estilo editorial de código:

- Papel quente, tinta preta e uma única cor de destaque
- Tipografia com personalidade: serifada nos títulos, mono no código
- Cantos retos, bordas marcadas, numeração das seções (00 a 16)
- Diagramas e demos feitos só com CSS puro, sem imagens
- Sem gradiente, sem vidro, sem sombra fofa

## Como usar

### Local (recomendado)

1. Baixe os arquivos do repositório
2. Abra o arquivo `index.html` no navegador, mantendo a pasta `css` junto dele
3. Explore as seções e mexa nos controles

Funciona em qualquer navegador moderno, no desktop e no celular.

### Hospedagem

Faça upload dos arquivos para o seu servidor ou plataforma de deploy estático (Vercel, Netlify, GitHub Pages) e compartilhe o link.

## Conteúdo

**Parte 01 — O container**

| Nº | Seção | O que você aprende |
|----|-------|--------------------|
| 00 | Conceitos básicos | O que é Flexbox, container vs item, eixos |
| 01 | Justify Content | Alinhamento no eixo principal |
| 02 | Flex Direction | Direção e ordem dos itens |
| 03 | Flex Wrap | Quebra de linha |
| 04 | Align Items | Alinhamento no eixo transversal |
| 05 | Align Self | Alinhamento de um item só |
| 06 | Align Content | Alinhamento de várias linhas |

**Parte 02 — Os itens**

| Nº | Seção | O que você aprende |
|----|-------|--------------------|
| 07 | Flex Grow | Como os itens crescem |
| 08 | Flex Shrink | Como os itens encolhem |
| 09 | Flex Basis | Tamanho inicial do item |
| 10 | Flex Shorthand | `flex: grow shrink basis` |
| 11 | Order | Ordem visual sem mexer no HTML |

**Extras (novo nesta versão)**

| Nº | Seção | O que você aprende |
|----|-------|--------------------|
| 12 | Gap | Espaçamento entre itens, sem gambiarra de margem |
| 13 | Flex ou Grid? | Quando usar cada um |
| 14 | Padrões de verdade | Navbar, cards, centralizar, rodapé no fim |
| 15 | Armadilhas comuns | Os erros que quebram o layout |
| 16 | Suporte nos navegadores | Versões mínimas por navegador |

## Dúvidas comuns

**Quando usar Flexbox e quando usar Grid?**
Flexbox para uma dimensão (uma linha ou uma coluna). Grid para duas dimensões (linhas e colunas ao mesmo tempo). Os dois convivem: Grid por fora, Flexbox dentro de cada célula.

**Por que meus itens não centralizam?**
Na horizontal, `justify-content: center`. Na vertical, `align-items: center`. Os dois juntos centralizam de verdade.

**Como fazer itens com o mesmo tamanho?**
`flex: 1` em todos os itens. Se o conteúdo tem tamanhos muito diferentes e você quer respeitá-lo, use `flex: auto`.

**Por que meu item não encolhe?**
Todo item flex nasce com `min-width: auto` e não fica menor que o conteúdo. Resolva com `min-width: 0` (ou `overflow: hidden`) no item.

## Estrutura do projeto

```
Guia-Flexbox-Moderno/
├── index.html          # Página principal com todas as demonstrações
├── css/
│   └── styles.css      # Folha de estilo (sem dependências)
└── README.md           # Este arquivo
```

## Tecnologias

- HTML5 semântico
- CSS3 puro (Flexbox, custom properties, sem frameworks)
- JavaScript puro, sem dependências — 12 funções de interatividade, navegação suave e botão de copiar

## Compatibilidade

- Chrome / Edge 84+ (gap em Flexbox a partir do 84)
- Firefox 63+
- Safari 14.1+
- Não funciona no Internet Explorer

## Para quem é

- Iniciantes aprendendo CSS
- Desenvolvedores revisando Flexbox antes de usar
- Professores usando como material de aula
- Estudantes de cursos de programação

## Origem

Este repositório é a versão modernizada do [Guia-Completo-Flexbox](https://github.com/Eduardo1985S/Guia-Completo-Flexbox). O conteúdo pedagógico original foi preservado — demos, controles e dicas — e o visual e o conteúdo foram atualizados para os padrões atuais de CSS. A demo do guia original segue disponível em https://guia-completo-flexbox.vercel.app/ como referência.

## Contribuindo

1. Faça um fork do repositório
2. Crie uma branch para a sua mudança
3. Mantenha a progressão do básico ao avançado e o estilo visual estabelecido
4. Teste a interatividade no desktop e no celular
5. Abra um pull request descrevendo a mudança

---

Feito com HTML e CSS puros. Se o guia ajudou você, deixe uma estrela no repositório.
