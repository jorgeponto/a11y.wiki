voltar ao [sumário](https://github.com/jorgeponto/a11y/wiki/)

conteúdo do capítulo:

- [Introdução](#Introdução)
- [Racional do ponto de verificação](#racional-do-ponto-de-verificação)
- [Requisitos WCAG 2.1 aplicáveis](#requisitos-wcag-21-aplicáveis)
- [Avaliação do requisito constante na Checklist "10 aspetos críticos de acessibilidade funcional"](#avaliação-do-requisito-constante-na-checklist-10-aspetos-cr%C3%ADticos-de-acessibilidade-funcional)
  - [Procedimento de teste](#Procedimento-de-teste)
  - [Ferramentas de validação](#ferramentas-de-validação)
- [Checklist "10 aspetos críticos de acessibilidade funcional"](#checklist-10-aspetos-cr%C3%ADticos-de-acessibilidade-funcional)

## Introdução

## Racional do ponto de verificação

<p>Muitas pessoas com deficiência visual ou deficiência motora interagem com a <em>Web</em> (incluindo formulários) usando primeiramente um teclado em vez do rato. Como resultado, as suas interacções tendem a ser sequenciais pela ordem, amplamente controlada, como a página fora desenhada.</p>
<p>As etiquetas, o acesso por teclado, as instruções claras, e o manuseamento eficaz de erros são importantes para a acessibilidade de formulários.</p>
<p> Um formulário pode ser uma única caixa de texto, tal como o campo de Pesquisa, ou pode ser um formulário complexo com campos de texto, radio buttons, checkboxes, listas drop-down, e botões.</p>  
<p>Os campos de formulário e outros controlos de formulário têm normalmente etiquetas visiveis, por exemplo &quot;Endereço de E-mail:&quot; como etiqueta para um campo de texto</br>
<img src="http://www.w3.org/WAI/content-images/preliminary/form-label-text.png" width="242" height="29" alt="" class="imgbreathe" /><br />
<p>Quando estas etiquetas são marcadas corretamente, os utilizadores conseguem interagir utilizando apenas o teclado, o input de voz, e o leitor de ecrã. De igual forma, a própria etiqueta torna-se clicável, aumentando a área alvo e tornando mais fácil selecionar os pequenos <em>radio buttons</em> ou as <em>checkboxes</em>. Quando a marcação não é feita devidamente, e apenas tem em conta a ordem visual, uma pessoa cega pode facilmente perder-se no formulário. </p>

<p>Um outro aspeto importante é também a indicação dos campos de preenchimento obrigatório, que não devem ser assinalados apenas com a diferenciação de cor, pois pessoas que não vêem ou não distinguem cores, não conseguirão identificar esses campos. Ao utilizar asteriscos para fazer essa indicação, devem ser inseridos igualmente na marcação do campo da etiqueta para caixas de texto e listas drop-down, ou nas legendas para os radio buttons e checkboxes.</p>

<p>Não menos importante são os avisos de erro depois da submissão do formulário, pois se não se conseguir aceder a estes, não se finalizará a tarefa. Para testar o retorno de um erro de um formulário, basta preencher o campo com informação incorreta, ou deixar o campo em branco, e verificar onde e se aparece o aviso de erro.</p>

## Checklist

<table>
<caption>Lista de verificação para <strong>formulários</strong></caption>
 <tr>
  <th align="left">verifique se:</th>
  <th>sim</th>
  <th>não</th>
  <th><abbr title="não aplicável">n.a</abbr></th>
 </tr>
 <tr>
  <td>a) ao clicar com o rato na etiqueta, o cursor aparece no campo de edição?</td>
  <td></td>
  <td></td>
  <td></td>
 </tr>
 <tr>
  <td>b) é possível identificar os campos de preenchimento obrigatório quando usa apenas um leitor de ecrã?</td>
  <td></td>
  <td></td>
  <td></td>
 </tr>
 <tr>
  <td>c) é possível ler facilmente as mensagens de erro usando apenas um leitor de ecrã?</td>
  <td></td>
  <td></td>
  <td></td>
 </tr>
</table>