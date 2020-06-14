voltar ao [sumário](https://github.com/jorgeponto/a11y/wiki/)

conteúdo do capítulo:

- [Introdução](#Introdução)
- [Racional do ponto de verificação](#racional-do-ponto-de-verificação)
- [Requisitos WCAG 2.1 'AA' aplicáveis](#requisitos-wcag-21-aa-aplicáveis)
- [Avaliação do requisito constante na Checklist "10 aspetos críticos de acessibilidade funcional"](#avaliação-do-requisito-constante-na-checklist-10-aspetos-cr%C3%ADticos-de-acessibilidade-funcional)
  - [Procedimento de teste](#Procedimento-de-teste)
  - [Ferramentas de validação](#ferramentas-de-validação)
- [Checklist "10 aspetos críticos de acessibilidade funcional"](#checklist-10-aspetos-cr%C3%ADticos-de-acessibilidade-funcional)

## Introdução

Exige-se às tecnologias de apoio que apresentem a informação ao utilizador de uma forma cada vez mais lógica e racional. Até meados dos anos 90, do século passado, era usual um leitor de ecrã truncar as linhas de um texto que se apresentava em 2 colunas - o leitor de ecrã lia a primeira linha da primeira coluna e a seguir a primeira linha da segunda coluna e ia assim truncado até ao final da página. Esta técnica de leitura da esquerda para a direita, de cima para baixo, cedo se revelou inapropriado. Precisávamos de dotar os leitores de ecrã de uma estratégia de leitura "mais inteligente": ler primeiro a primeira coluna integralmente e só depois passar à leitura da segunda coluna. Para que isso acontecesse era preciso colocá-lo a ler e a interpretar o código que marca os conteúdos.

A chave para esta abordagem "mais inteligente" por parte das tecnologias passa pela estrutura do documento. As tecnologias precisam de ler a estrutura e através dessa leitura responder às necessidades de navegação e leitura dos utilizadores.

Ainda hoje, Tim Berners-lee, inventor da Web, lamenta que na altura em que publicou a primeira versão de HTML (1991) não tenha também publicado a primeira versão de CSS. Uma linguagem de marcação de conteúdos digitais - HTML - com um único estilo já pré-definido, nas mãos de muitas pessoas, provocou uma distorção gigante da estrutura dos documentos por todos aqueles que queriam um estilo diferenciado - e eram quase todos que o pretendiam. Só mais tarde surge a 1ª versão das folhas de estilo (CSS) (1996) que permitia dar um estilo pessoal a um documento estruturado. Em 1999, o W3C já tinha publicado a 3ª versão (CSS3), a qual, ainda hoje, 20 anos depois, tem navegadores Web com um suporte pobre para algumas das suas funcionalidades.

Um dos casos típicos da falta de uma linguagem de estilo que permitisse posicionar os conteúdos na página é o uso do elemento `<table>` para construir tabelas layout. Não foi para isto que Tim Berners-lee inventou o elemento `<table>` mas continua a servir o propósito. Há muito que as folhas de estilo CSS têm capacidade para posicionarem conteúdos de forma muito mais eficaz que o elemento de HTML `<table>`, que nasceu para dar forma á apresentação de tabelas de dados, mas, ainda hoje, é vulgar aparecerem construções que o usam para posicionar todos os conteúdos de uma página ou de um formulário.

## Racional do ponto de verificação

O objetivo deste ponto de verificação passa pela análise da estrutura do documento. Sabe-se que a estrutura é tanto melhor quanto a mesma tem bem resolvido, isto é bem separado, estrutura e estilo. Estrutura deve ser marcada no HTML. Estilo deve ser marcado na CSS. Assim, se desativarmos a CSS aplicada a uma página HTML, vamos perceber se esta última ainda tem elementos que são estilizados por atributos de HTML - atributos considerados obsoletos desde a primeira versão de CSS.

É por isso que neste ponto dedicámos 4 verificações. O que é que acontece "quando se retira a CSS"? Quando se retira a CSS (8.1), o estilo que fica é aquele que Tim Berners-lee concebeu quando inventou o HTML - i.e. quase todos os elementos aparecem alinhados à esquerda. Dizemos "quase" porque há elementos como o `<caption>` de uma tabela que aparece centrado ou as células cabeçalho (`<th>`) de uma tabela que surgem também centradas. Títulos, parágrafos, listas, campos de edição, etc, todos se apresentam alinhados à esquerda.

Outra das características que se deve observar é a ordem linear da informação (8.2) - por exemplo, um texto em 2 colunas quando linearizado tanto pode apresentar a 1ª coluna em primeiro lugar como a 1ª coluna em segundo lugar. Há que verificar se a linearização apresenta a informação de forma lógica.

O 3º aspeto a observar (8.3) é a semântica dos elementos. Quando se retira a CSS fica visível se estamos perante um título, um parágrafo, uma lista, um seletor, um campo de edição, etc.

O 4º aspeto a analisar (8.4) apresenta um aspeto que é mais recente no uso das CSS. Na CSS deve ficar tudo aquilo que é ligado à apresentação da informação: cores, posicionamento, tamanhos de letra, tipos de letra, imagens decorativas, etc. Mas as CSS também permitem escrever informação no HTML, prática que não é recomendada mas que existe. Por exemplo:

```html
<!DOCTYPE html>
<html>
 <head>
  <style>
   p::after {
    content: "Este conteúdo só é lido quando esta CSS está ativa.";
   }
  </style>
 </head>
 <body>
  <h1>A propriedade <code>content</code></h1>
  <p></p>
 </body>
</html>
```

Por último, este ponto de verificação contempla a análise da existência de tabelas layout (8.5). Não é que as mesmas sejam determinantemente proíbidas mas recomenda-se a não usar o elemento de HTML `<table>` para efeitos de tabelas layout de páginas.

## Requisitos WCAG 2.1 'AA' aplicáveis

(a ver)

## Avaliação do requisito constante na Checklist "10 aspetos críticos de acessibilidade funcional"

### Procedimento de teste

Instale previamente a "Web Developer Toolbar" que se encontra referenciada em Ferramentas.

Para a análise do 8.1:

<img src="https://jorgeponto.github.io/a11y/img/8a.png" alt="" width="100%">
Figura 8.1a: Desativar as folhas de estilo 

1. Entra na página na qual pretendes efetuar a análise
2. Chama a Barra de ferramentas "Web Developer Toolbar" (1), seleciona a opção CSS (2) e a subopção "Disable All Styles" (3)
3. Verifica se todos os elementos HTML ficam alinhados à esquerda.

Se a condição 3 for verdadeira então a página vai ao encontro do requisito 8.1

De forma similar pode verificar a ordem (8.2), a semântica (8.3) e se, há informação que é visível quando a CSS está ativa e que agora não aparece (8.4).

Nota (ainda em aberto): Para análise das tabelas layout (8.5) as experiências com a Web Developer Toolbar não se revelou simples, uma vez que ela trata tabelas de dados e tabelas layout da mesma forma.

### Ferramentas de validação

Para a análise da Estrutura da página recomendamos que instale no seu navegador Web a <em lang="en">Web Developer Toolbar</em>: 

- [Web Developer Toolbar](https://chrispederick.com/work/web-developer/), por Chris Pederick. Inclui várias transformações rápidas das páginas úteis à observação de práticas de acessibilidade. Disponível para Chrome, Firefox e Opera.

## Checklist "10 aspetos críticos de acessibilidade funcional"

<table>
<caption>8 - Estrutura da Página</caption>
 <tr>
  <th style="width:70%">verifique se:</th>
  <th style="width:10%">sim</th>
  <th style="width:10%">não</th>
  <th style="width:10%"><abbr title="não aplicável">n.a</abbr></th>
 </tr>
 <tr>
  <td>8.1 Quando se retira a CSS, todos os elementos HTML devem alinhar à esquerda</td>
  <td></td>
  <td></td>
  <td></td>
 </tr>
 <tr>
  <td colspan="4">
   <img width="100" alt="" src="https://selo.usabilidade.gov.pt/img/selos/prata/Prata_acessibilidade_8_Estrutura_Pagina/01_estruturapagina.svg">
   <p>Quando se desativam todos os estilos visuais, o conteúdo da página é apresentado alinhado à esquerda e apresenta-se de forma linear.</p>
  </td>
 </tr>
 <tr>
  <td>8.2 Quando se retira a CSS, a informação aparece numa ordem lógica</td>
  <td></td>
  <td></td>
  <td></td>
 </tr>
 <tr>
  <td colspan="4">
   <img width="100" alt="" src="https://selo.usabilidade.gov.pt/img/selos/prata/Prata_acessibilidade_8_Estrutura_Pagina/02_estruturapagina.svg">
   <p>Tendo em conta que o posicionamento de elementos no código pode não refletir a ordem visual de leitura, deve ser assegurada a ordem correta do conteúdo quando se desativam os estilos visuais.</p>
  </td>
 </tr>
 <tr>
  <td>8.3 Quando se retira a CSS, deve ser possível reconhecer a semântica dos diversos elementos</td>
  <td></td>
  <td></td>
  <td></td>
 </tr>
 <tr>
  <td>
  <img width="100" alt="" src="https://selo.usabilidade.gov.pt/img/selos/prata/Prata_acessibilidade_8_Estrutura_Pagina/02_estruturapagina.svg">
   <p>Tendo em conta que o posicionamento de elementos no código pode não refletir a ordem visual de leitura, deve ser assegurada a ordem correta do conteúdo quando se desativam os estilos visuais.</p>
  </td>
 </tr>
 <tr>
  <td>8.4 Quando se retira a CSS, a informação relevante permanece visível</td>
  <td></td>
  <td></td>
  <td></td>
 </tr>
 <tr>
  <td colspan="4">
  <img width="100" alt="" src="https://selo.usabilidade.gov.pt/img/selos/prata/Prata_acessibilidade_8_Estrutura_Pagina/04_estruturapagina.svg"> 
  <p>Toda a informação visível deve permanecer na página sob forma textual, quando se desativam os estilos visuais.</p></td>
 </tr>
 <tr>
  <td>8.5 A maquetização da página é feita sem recorrer ao elemento &lt;table&gt;</td>
  <td></td>
  <td></td>
  <td></td>
 </tr>
 <tr>
  <td>
   <img width="100" alt="" src="https://selo.usabilidade.gov.pt/img/selos/prata/Prata_acessibilidade_8_Estrutura_Pagina/05_estruturapagina.svg">
   <p>A estrutura de composição gráfica da página não é feita recorrendo a elementos de tabela mas sim a uma maior diversidade de elementos semânticos (por ex., &lt;main&gt;) e genéricos (por ex., &lt;div&gt;), que permitem a recomposição visual para diferentes tipos e dimensões de ecrã.</p>
  </td>
 </tr>
</table>