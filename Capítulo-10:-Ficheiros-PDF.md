voltar ao [sumário](https://github.com/jorgeponto/a11y/wiki/)

conteúdo do capítulo:

- [Introdução](#Introdução)
- [Racional do ponto de verificação](#Racional-do-ponto-de-verificação)
- [Requisitos a cumprir](#requisitos-a-cumprir)
- [Avaliação](#avaliacao)
  - [Procedimento de teste](#Procedimento-de-teste)
  - [Ferramentas de validação][#ferramentas-de-validacao]
- [Checklist](#Checklist)

## Introdução

Criado em 1993, o PDF é o formato mais utilizado em todo o mundo. De acordo com a PDF Association, todos os dias são criados no Google Drive cerca de 73 milhões de ficheiros PDF. Na Administração Pública Portuguesa a generalidade da documentação online encontra-se em formato PDF. Falar-se em acessibilidade sem se analisar a forma como os ficheiros PDF respondem aos requisitos de acessibilidade é deixar de parte um volume considerável de conteúdos digitais.

## Racional do ponto de verificação

A preservação do texto, da imagem e da estrutura do documento são 3 aspetos essenciais para a sua acessibilidade. Sempre que possível deve garantir que estes 3 elementos são manuseáveis pelas diferentes tecnologias, nomeadamente as tecnologias de apoio usadas por pessoas com deficiência no acesso à informação digital. Na <em lang="en">checklist</em> dos 10 aspetos críticos, optámos por, no mínimo, verificar a preservação e a garantia da acessibilidade de um destes elementos: o texto.  

## Requisitos



## Avaliação

### Procedimento de teste

1. Abra o ficheiro PDF com o Adobe Acrobat Reader
2. Use a função "Selecionar tudo" e use o opção "copiar"
3. Abra o Notepad ou Editor de Texto (de preferência sem estilos ativos) e cole o conteúdo copiado em 2
4. Verifique se consegue ler o texto, se a ordem do mesmo faz sentido, se as palavras não surgem coladas e se não surgem caracteres estranhos ou apagados.

Se a situação 4 for verdadeira então o seu documento PDF vai ao encontro do requisito 10. Ficheiros PDF.

### Ferramentas

A Adobe disponibiliza um conjunto de ferramentas para validação dos ficheiros em formato PDF.

- [As "Técnicas para PDF"](https://www.w3.org/WAI/WCAG21/Techniques/#pdf) do documento <em lang="en">[Techniques for WCAG 2.1](https://www.w3.org/WAI/WCAG21/Techniques/)</em>.
- [Create and verify PDF accessibility (Acrobat Pro)](https://helpx.adobe.com/acrobat/using/create-verify-pdf-accessibility.html#make_PDFs_accessible).
- [Adobe Accessibility](https://www.adobe.com/accessibility/products/acrobat.html).

## Checklist

<table>
<caption>10. <strong>ficheiros PDF</strong></caption>
 <tr>
  <th align="left">verifique se:</th>
  <th>sim</th>
  <th>não</th>
  <th><abbr title="não aplicável">n.a</abbr></th>
 </tr>
 <tr>
  <td>a) Usando a aplicação <em lang="en">Adobe Reader</em>, é possível efetuar uma cópia do documento PDF e passar o respetivo conteúdo para um processador de texto sem perda de informação?</td>
  <td></td>
  <td></td>
  <td></td>
 </tr>
</table>