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

A cor apresenta-se nas WCAG 2.1 com duas funções essenciais:

a. como parâmetro determinante da legibilidade da informação visual e;
b. ela própria, a cor, como forma de transmissão de informação.

Começando pela última função, a qual não será alvo de detalhe no presente capítulo, cabem na transmissão de informação, situações como: 

<blockquote>
<p>“Todos os campos cujos contornos dos campos se encontram a vermelho são obrigatórios.”</p>
-----colocar exemplo de um formulário mal e outro bom-----
</blockquote>
ou

<blockquote>
O uso de legendas de texto com cores que correspondem às cores apresentadas num gráfico, transmitindo aos utilizadores o significado de cada uma das cores representadas no gráfico.
--------colocar exemplo de um gráfico mal e outro bom--------
</blockquote>

De acordo com o critério de sucesso 1.4.1 - Utilização da cor, um critério de nível A das WCAG 2.1, em ambos os exemplos anteriores, a solução passa por usar uma outra forma, também ela visual, alternativa à cor, para transmissão da informação. No primeiro exemplo, poderá ser um asterisco. No caso do gráfico pode ser um traço que liga a legenda à representação gráfica. 

Mas neste capítulo vamos dedicar-nos à cor enquanto parâmetro que afeta a legibilidade da informação. Tentaremos responder a perguntas como: porque devo ter atenção às cores da letra e do fundo? Quais são os contrastes mínimos que devo respeitar? Quais são os requisitos que devo respeitar? Como posso medir se a cor da letra que escolhi é suficientemente contrastante com o fundo que estou a usar?

## Racional do ponto de verificação

A cor é um fator determinante para quem usa a visão para ler informação escrita. A cor não só influencia a maior ou menor legibilidade do texto como pode mesmo tornar a leitura impossível. A perceção das cores não é igual para todas as pessoas e pode mesmo alterar-se com a idade ou com patologias como a diabetes, lesões oculares várias que podem afetar o globo ocular, a retina, o nervo óptico ou mesmo lesões do foro cerebral. Nas situações mais graves, quase sempre resulta numa baixa visão adquirida ou congénita com maior ou menor influência ao nível da perceção das cores. 

Embora o problema da perceção da cor afete muito mais pessoas que as pessoas com daltonismo, é vulgar ligarmos a dificuldade de perceção das cores ao daltonismo.  O daltonismo é a incapacidade ou diminuição da capacidade de ver a cor ou perceber as diferenças de cor em condições normais de iluminação. Sabe-se inclusivamente que o daltonismo afeta mais homens que mulheres - cerca de 8% dos homens e 0,5% das mulheres com ascendência na Europa do Norte têm a forma mais comum de daltonismo: o daltonismo vermelho-verde.

No requisito relativo ao contraste compilamos 3 propriedades: tamanho da letra, se a letra está ou não em negrito e, por fim, determinamos o rácio de cor entre a cor da letra e a cor do plano sobre a qual ela se apresenta. A determinação do rácio de contraste nem sempre é fácil de obter com ferramentas automáticas. É por isso que deixamos algumas ferramentas que podem ser usadas manualmente. No essencial temos dois limiares de contraste: 4.5 para 1 para letra normal e 3 para 1 para o caso da letra grande com letra em negrito.

## Requisitos WCAG 2.1 'AA' aplicáveis

Simplificando a informação disponibilizada pelas WCAG 2.1, há, no essencial, duas situações a ter em conta:

- situação A: texto em tamanho normal, isto é inferior a 18 pontos ou inferior a 14pt, se em negrito;
- situação B: texto em tamanho grande, isto é superior a 18 pontos ou superior a 14pt, se em negrito;

Assim:
- para a situação A, o rácio de contraste para o texto é de 4,5:1 (4.5 para 1).
- para a situação B, o rácio de contraste para o texto é de 3:1 (3 para 1).

Esta é a simplificação que usámos para a construção da <em lang="en">checklist</em> que apresentamos mais abaixo neste capítulo. 

As WCAG 2.1 dispõem de 3 critérios para avaliar a cor enquanto fator de legibilidade da informação. Todos eles fazem parte da Diretriz 1.4 - Distinguível, a qual tem, para o contexto da cor, a seguinte redação:  

<blockquote>
<p>“Facilite a visão (…) do conteúdo aos utilizadores incluindo a separação do plano principal do plano de fundo.” (Diretriz 1.4, Distinguível, do Princípio 1, Percetível, das WCAG 2.1)</p>
</blockquote>

O critério de sucesso 1.4.3 faz referência ao contraste a usar para a letra. O critério de sucesso 1.4.11 faz referência ao contraste a usar nas componentes da interface e nos objetos gráficos. Para o texto aplicam-se as regras referidas para a situação A e B descritas atrás. Já para as componentes da interface e para os objetos gráficos, o rácio mínimo é de 3:1. De notar que ambos os critérios pertencem ao nível de conformidade ‘AA’.

Já no nível de conformidade ‘AAA’ e para o caso do texto, encontramos ainda o critério 1.4.6, no qual se define o que significa alto contraste: um rácio de 7:1 (7 para 1).

Mas atenção, há exceções a estes rácios que se encontram enumeradas nos respetivos critérios que transcrevemos a seguir.

<blockquote>

**Critério de Sucesso 1.4.3 Contraste (Mínimo) (nível AA)**

A apresentação visual do texto e das imagens de texto têm de ter, pelo menos, um rácio de contraste de 4.5:1, excepto nos seguintes casos:

- Texto Grande: Texto em tamanho grande e imagens de texto em tamanho grande têm, pelo menos, um rácio de contraste de 3:1;
- Texto em plano secundário: O texto ou as imagens de texto que são parte de uma componente de interface de utilizador inativa, que são pura decoração, que não estão visíveis a ninguém ou que são parte de uma fotografia que contém outro conteúdo visual significante, não estão sujeitos a requisitos de contraste.
- Logótipos: O texto que é parte de um logótipo ou nome de marca não está sujeito a quaisquer requisitos de contraste.

**Critério de Sucesso 1.4.11 Contraste de conteúdo não textual (Nível AA)**

A apresentação visual dos itens expressos abaixo têm um rácio de contraste de, pelo menos, 3:1 para com a(s) cor(es) adjacentes:

- Componentes da Interface de Utilizador: Informação visual necessária para identificar as componentes da interface de utilizador e dos seus estados, exceto para as componentes inativas ou onde a aparência da componente é determinada pelo agente de utilizador e não modificada pelo autor;
- Objetos Gráficos: As Partes de gráficos necessárias à compreensão do conteúdo, exceto quando é essencial uma apresentação gráfica particular para transmitir a informação.

**Critério de Sucesso 1.4.6 Contraste (Melhorado) (nível AAA)**

A apresentação visual do texto e das imagens de texto tem, pelo menos, um rácio de contraste de 7:1, exceto para o seguinte:

- Texto Grande: O texto em tamanho grande e as imagens de texto em tamanho grande têm um rácio de contraste de, pelo menos, 4.5:1;
- Texto em plano secundário: O texto ou as imagens de texto que são parte de uma componente de interface de utilizador inativa, que são pura decoração, que não estão visíveis a ninguém ou que são parte de uma fotografia que contém outro conteúdo visual significante, não estão sujeitos a requisitos de contraste.
- Logótipos: O texto que é parte de um logótipo ou nome de marca não está sujeito a quaisquer requisitos de contraste.
</blockquote>

Por último, a técnica G174 das Técnicas para as WCAG 2.0 abre uma possibilidade relevante para o cumprimento destes critérios: a disponibilização na página não conforme de um controlo com um rácio de contraste suficiente que permita aos utilizadores mudar para uma apresentação da mesma página que faça uso de rácios de contraste suficientes.

## Avaliação do requisito constante na Checklist "10 aspetos críticos de acessibilidade funcional"

### Procedimento de teste

Determine:

1. O tamanho da letra
2. Verifique se a letra está em negrito
3. Calcule o contraste da letra com o seu fundo

Os 3 procedimentos anteriores levam-no a cair numa das 3 situações abaixo.

Situação A: Letra normal

1. O texto tem um tamanho normal (i.e. inferior a 18pt)
2. O nível de contraste da letra com o seu plano de fundo é superior a 4.5:1

Se 1 e 2 forem verdadeiros então cumpre o requisito.

Situação B: Letra em negrito

1. O texto está em negrito
2. O texto tem um tamanho superior ou igual a 14pt
3. O nível de contraste da letra com o seu plano de fundo é superior a 3:1

Se 1, 2 e 3 se verificarem então cumpre o requisito.

Situação C: Letra grande

1. O texto tem um tamanho grande (i.e. superior ou igual a 18pt)
2. O nível de contraste da letra com o seu plano de fundo é superior a 3:1

Se 1 e 2 forem verdadeiros então cumpre o requisito.

### Ferramentas de validação

O Inspetor do Google Chrome permite analisar os contrastes dos vários elementos de uma página.

- [Color Contrast Analyzer](https://developer.paciellogroup.com/resources/contrastanalyser/) | para instalar em macOS ou Windows. Desenvolvido pelo Paciello Group.
- [Color Contrast Checker](https://contrastchecker.com). Permite submeter printscreen de excertos de páginas para determinar os respetivos contrastes.
- [Color Contrast Ratio Calculator](http://www.msfw.com/Services/ContrastRatioCalculator).

## Checklist "10 aspetos críticos de acessibilidade funcional"

<table>
<caption>Lista de verificação para contraste de informação</caption>
 <tr>
  <th align="left">verifique se:</th>
  <th>sim</th>
  <th>não</th>
  <th><abbr title="não aplicável">n.a</abbr></th>
 </tr>
 <tr>
  <td>6.1 No corpo de um documento, o rácio de contraste entre a cor do texto normal (menor que 18 pontos ou menor que 14 pontos negrito) e a cor do fundo é superior a 4,5:1</td>
  <td></td>
  <td></td>
  <td></td>
 </tr>
 <tr>
  <td colspan="4">
   <img width="100" alt="" src="https://selo.usabilidade.gov.pt/img/selos/prata/Prata_acessibilidade_6_Contrastes/01_contraste.svg">
   <p>Deve assegurar-se no corpo do documento que o rácio de contraste entre a cor do texto e a cor de fundo é, no mínimo, de 4,5:1, de forma a assegurar a sua legibilidade para utilizadores com deficiências da visão.</p></td>
 </tr>
 <tr>
  <td>6.2 O rácio de contraste entre a cor do texto de tamanho grande (maior ou igual que 18 pontos ou maior ou igual que 14 pontos negrito) e a cor do fundo é superior a 3:1</td>
  <td></td>
  <td></td>
  <td></td>
 </tr>
 <tr>
  <td colspan="4">
   <img width="100" alt="" src="https://selo.usabilidade.gov.pt/img/selos/prata/Prata_acessibilidade_6_Contrastes/02_contraste.svg">
   <p>Os textos de tamanho superior a 18 pontos, ou os textos de tamanho superior a 14 pontos mas a negrito, devem assegurar um rácio de contraste mínimo de 3:1 entre a cor do texto e a cor do fundo.</p>
  </td>
 </tr>
</table>

