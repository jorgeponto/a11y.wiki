voltar ao [sumário](https://github.com/jorgeponto/a11y/wiki/)

conteúdo do capítulo:

- [Introdução](#Introdução)
- [Racional do ponto de verificação](#Racional-do-ponto-de-verificação)
- [Requisitos a cumprir](#Requisitos-a-cumprir)
- [Avaliação](#Avaliação)
  - [Procedimento de teste](#Procedimento-de-teste)
  - [Ferramentas de validação](#Ferramentas-de-validação)
- [Checklist](#Checklist)

## Introdução

Análises levadas a cabo pela Unidade ACESSO da UMIC, efetuados em 2009, constataram que das 100 páginas mais procuradas no Google em sítios Web da Administração Pública Portuguesa, cerca de 90 eram documentos em formato PDF. Falar-se em acessibilidade sem se analisar a forma como os ficheiros PDF respondem aos requisitos de acessibilidade é deixar de parte um volume considerável de conteúdos que, ainda por cima, são dos mais apetecíveis pela procura dos utilizadores. 

## Racional

É geralmente em PDF que os organismos da Administração Pública colocam os mais diversos tipos de documentos. O formato HTML é, ainda hoje, usado como meio de chegar aos documentos e não como forma de formatar os próprios documentos. A metáfora da página A4, típica do formato analógico, prevalece ainda no digital.

## Requisitos a cumprir

[Consulte "Técnicas para PDF"](https://www.w3.org/WAI/WCAG21/Techniques/#pdf) do documento <em lang="en">[Techniques for WCAG 2.1](https://www.w3.org/WAI/WCAG21/Techniques/)</em>.

## Avaliação

### Procedimento de teste

1. Abra o ficheiro PDF com o Adobe Acrobat Reader ou outra aplicação compatível (p.e. o Preview do macOS);
2. Use a função "Selecionar tudo" e use o comando "copiar";
3. Abra o Notepad ou Editor de Texto (de preferência sem estilos ativos) e cole o conteúdo copiado em 2;
4. Se conseguir ler o texto, se a ordem do mesmo fizer sentido, se o mesmo não surgir com palavras coladas e se os carateres não surgirem apagados ou com carateres estranhos.

Se a situação 4 ocorrer então é porque o seu PDF, pelo menos, consegue interoperar texto. Aconselhamos a [consultar "Técnicas para PDF"](https://www.w3.org/WAI/WCAG21/Techniques/#pdf) do documento <em lang="en">[Techniques for WCAG 2.1](https://www.w3.org/WAI/WCAG21/Techniques/)</em>.

## Checklist

<table>
<caption>Lista de verificação para <strong>ficheiros PDF</strong></caption>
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