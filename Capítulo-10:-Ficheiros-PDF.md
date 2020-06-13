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

Criado em 1993, o PDF é o formato mais utilizado em todo o mundo. De acordo com a PDF Association, todos os dias são criados no Google Drive cerca de 73 milhões de ficheiros PDF. Na Administração Pública Portuguesa a generalidade da documentação online encontra-se em formato PDF. Falar-se em acessibilidade sem se analisar a forma como os ficheiros PDF respondem aos requisitos de acessibilidade é deixar de parte um volume considerável de conteúdos digitais.

## Racional do ponto de verificação

A preservação do texto, da imagem e da estrutura do documento são 3 aspetos essenciais para a sua acessibilidade. Sempre que possível deve garantir que estes 3 elementos são manuseáveis pelas diferentes tecnologias, nomeadamente as tecnologias de apoio usadas por pessoas com deficiência no acesso à informação digital. Na <em lang="en">checklist</em> dos 10 aspetos críticos, optámos por, no mínimo, verificar a preservação e a garantia da acessibilidade de um destes elementos: o texto.  

## Requisitos WCAG 2.1 aplicáveis

As Diretrizes de Acessibilidade para Conteúdo Web (WCAG 2.1) aplicam-se a qualquer tipo de tecnologia de edição de conteúdos digitais, mesmo que não sejam tecnologias desenvolvidas pelo W3C. É o caso do PDF da Adobe.

O documento das [Técnicas para as WCAG 2.1 lista 23 técnicas para o PDF](https://www.w3.org/WAI/WCAG21/Techniques/#pdf).

A própria Adobe disponibiliza um [mapeamento entre o seu padrão para o PDF - o PDF/UA, que consta da Norma ISO 14289-1 - e as WCAG 2.1](https://helpx.adobe.com/acrobat/using/create-verify-pdf-accessibility.html#WCAGmappingtoPDFUA).

O conjunto das 23 técnicas e respetivos procedimentos de teste disponíveis no documento das Técnicas para as WCAG 2.1, do W3C, parecem-nos mais fáceis de seguir.

## Avaliação do requisito constante na Checklist "10 aspetos críticos de acessibilidade funcional"

### Procedimento de teste

1. Abra o ficheiro PDF com o Adobe Acrobat Reader
2. Use a função "Selecionar tudo" e use o opção "copiar"
3. Abra o Notepad ou Editor de Texto (de preferência sem estilos ativos) e cole o conteúdo copiado em 2
4. Verifique se consegue ler o texto, se a ordem do mesmo faz sentido, se as palavras não surgem coladas e se não surgem caracteres estranhos ou apagados.

Se a condição 4 for verdadeira então o seu documento PDF vai ao encontro dos requisitos constantes da Checklist dos 10 aspetos críticos de acessibilidade funcional.

### Ferramentas de validação

A Adobe disponibiliza um conjunto de ferramentas para validação dos ficheiros em formato PDF.

- <em lang="en">[Create and verify PDF accessibility (Acrobat Pro)](https://helpx.adobe.com/acrobat/using/create-verify-pdf-accessibility.html#make_PDFs_accessible)</em>.
- <em lang="en">[Check Accessibility of PDFs](https://helpx.adobe.com/acrobat/using/create-verify-pdf-accessibility.html#check_accessibility_of_PDFs)</em>.
- <em lang="en">[Adobe Accessibility](https://www.adobe.com/accessibility/products/acrobat.html)</em>.

## Checklist "10 aspetos críticos de acessibilidade funcional"

<table>
<caption>10. Ficheiros PDF</caption>
 <tr>
  <th>Verifique se:</th>
  <th>sim</th>
  <th>não</th>
  <th><abbr title="não aplicável">n.a</abbr></th>
 </tr>
 <tr>
  <td>10.1 Nos ficheiros PDF é possível, no mínimo, extrair o conteúdo textual para formato TXT</td>
  <td></td>
  <td></td>
  <td></td>
</tr>
<tr>
<td colspan="4"><img width="100" style="float:left;" alt="" src="https://selo.usabilidade.gov.pt/img/selos/prata/Prata_acessibilidade_10_Ficheiros_PDF/01_ficheirospdf.svg">
<p>Os ficheiros PDF devem ter o seu texto inteiramente extraível para que se possa passar o respetivo conteúdo para um processador de texto sem perda de informação.</p></td>
<td></td>
<td></td>
</tr>
</table>