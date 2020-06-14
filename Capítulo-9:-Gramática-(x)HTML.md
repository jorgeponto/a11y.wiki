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

No presente capítulo apenas abordamos a validação de páginas que se apresentem em tecnologias (x)HTML. Caso utilize uma outra tecnologia de marcação para os seus conteúdos Web procure validadores que analisem a respetiva sintaxe com as respetivas especificações.

## Racional do ponto de verificação

A existência de erros provoca, não raras as vezes, problemas difíceis de determinar. Qual o real impacto de um erro HTML na apresentação da informação num navegador Web ou num leitor de ecrã? Mesmo erros, aparentemente simples, como o fechar incorreto de uma tag de HTML pode ter um impacto significativo. É bom saber que os navegadores Web fazem limpeza de código antes de apresentarem a página ao utilizador e que cada fabricante usa os seus próprios algoritmos para o fazer. Isto justifica, em parte, as diferenças de apresentação de navegador para navegador. Por favor, não se refugie na expressão muito propalada pelos fornecedores, nomeadamente de gestores de conteúdos, "não, não seguimos o padrão HTML mas isso não tem impacto". Se há uma gramática de programação a seguir, siga-se a gramática! É assim na língua portuguesa, deverá ser assim na linguagem HTML.

## Requisitos WCAG 2.1 'AA' aplicáveis

A escrita correta em conformidade para com as especificações correspondentes à versão de (x)HTML (`<!Doctype>`) contribui para que os conteúdos se apresentem mais robustos (i.e. mais interoperáveis com os diferentes dispositivos e softwares de visualização e leitura). O 4º princípio das WCAG 2.1 tem precisamente o título de *robusto*.

<blockquote>

**4. Robusto**

O conteúdo deve ser suficientemente robusto de forma a poder ser interpretado por uma ampla variedade de agentes de utilizador, incluindo as tecnologias de apoio.

</blockquote>

Dentro do princípio 4, a diretriz 4.1 refere-se explicitamente a compatibilidade.

<blockquote> 

**Diretriz 4.1 Compatível**

Maximize a compatibilidade para com os agentes de utilizador atuais e futuros, incluindo as tecnologias de apoio.

</blockquote>

E, incorporado na diretriz 4.1, está o critério de sucesso 4.1.1 que é dedicado á análise sintática de linguagens de marcação, do qual o (x)HTML faz parte.

<blockquote>

**Critério de Sucesso 4.1.1 Análise Sintática (Nível A)**

No conteúdo implementado por meio de linguagens de marcação, os elementos têm <em lang="en">tags</em> de início e fim, os elementos estão encadeados de acordo com as suas especificações, os elementos não têm atributos duplicados e qualquer ID é único, exceto onde as especificações permitam estas características.

NOTA
Um início ou fim de <em lang="en">tags</em> em que falte um caráter crítico da sua construção são consideradas não completas, como seja o caso da falta de um sinal de maior ou o uso de diferentes sinais de aspas.

</blockquote>

## Avaliação do requisito constante na Checklist "10 aspetos críticos de acessibilidade funcional"

### Procedimento de teste

A validação aqui proposta, compara a marcação usada na edição das páginas Web para com as especificações da respetiva tecnologia. É uma validação gramatical muito idêntica à validação ortográfica. 

O procedimento de teste referenciado, por exemplo na técnica G134 - Validação de páginas Web, para tecnologias HTML, é bastante simples:

1. submeta cada uma das páginas a um validador de HTML (p.e. https://validator.w3.org);
2. verifique se não existem erros de validação.

Se o passo 2 é verdadeiro, então o critério passa.

NOTA:
Relembramos que o relatório de acessibilidade do validador AccessMonitor, desenvolvido pela AMA, solicita ao validador do W3C que efetue a validação do (x)HTML da página, e incorpora o resultado no relatório.

### Ferramentas de validação

O W3C disponibiliza um validador de HTML - <em lang="en">Markup Validation Service</em> - que se encontra em: 

- [https://validator.w3.org](https://validator.w3.org).

## Checklist "10 aspetos críticos de acessibilidade funcional"

<table>
<caption>9 - Sintaxe de HTML</caption>
 <tr>
  <th>verifique se:</th>
  <th>sim</th>
  <Th>não</th>
  <th><abbr title="não aplicável">n.a</abbr></th>
 </tr>
 <tr>
  <td>9.1 A página apresenta-se sem erros de (x)HTML</td>
  <td></td>
  <td></td>
  <td></td>
 </tr>
 <tr>
  <td colspan="4">
   <img width="100" alt="" src="https://selo.usabilidade.gov.pt/img/selos/prata/Prata_acessibilidade_9_Sintaxe_HTML/01_sintaxehtml.svg">
   <p>A página não deve apresentar erros de sintaxe de (x)HTML.</p>
  </td>
 </tr>
</table>