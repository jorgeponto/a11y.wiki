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

A informação em podcasts ou outro tipo de áudio não está disponível para as pessoas que são surdas ou que têm grande dificuldade auditiva, a não ser que seja fornecido um formato alternativo como legandas e/ou transcrições em texto. A informação visual existente nos vídeos não está disponível a pessoas que são cegas ou pessoas com baixa visão, a não ser que seja fornecido num formato alternativo em áudio ou texto. O texto pode ser lido através de leitores de ecrã ou dispositivos braille, ou ampliado e reformatado para ser usado por pessoas com baixa visão.

### Controlo do arranque inicial automático

É melhor se o áudio (incluindo o vídeo com som) não se inicie automaticamente quando a página Web abre. Todavia, se tal acontecer:

- deve ser possível parar ao fim de 3 segundos;
- existir controlos para pausar ou parar o áudio;
- existir controlos para baixar o volume.

### Legendas

Hoje em dia, todas as legendas devem ser legendas fechadas, ou seja que não estão "fundidas" no próprio vídeo. Há várias vantagens neste tipo de legendas: são possíveis de serem lidas por utilizadores de leitores de ecrã, são passíveis de serem indexadas por motores de pesquisa, podem ser alvo de tradução por parte de programas de tradução automática, podem ser ampliadas, o contraste pode ser modificado, podemos posicioná-las em diferentes partes do ecrã conforme seja mais conveniente, podemos alterar o tipo de letra das mesmas, etc - o utilizador escolhe!

Mesmo quando se trata de uma legenda em Português que corresponde a um alternativo equivalente a um áudio em português, podemos disponibilizar 2 tipos de legendas. Uma legenda que corresponde às falas dos personagens ou à narração - típico daquilo que sucede em Portugal na Televisão com 99% dos filmes estrangeiros - de notar que no caso dos filmes estrangeiros estamos a falar também de tradução. Mas, para além deste tipo de legenda, existe também uma legenda adaptada para pessoas surdas.

Para o caso das pessoas surdas a legenda tem de:

- estar sincronizada com o conteúdo falado.
- as pessoas que estão a falar têm de ser identificadas quando falam.
- os sons importantes para além dos diálogos — passos a aproximarem-se, portas a fecharem-se, telefones a tocarem, copos a partirem-se — estão incluídos.

Nota: as legendas automáticas não são uma técnica suficiente para o cumprimento dos requisitos de acessibilidade uma vez que não tem o grau de assertividade bastante.

### Transcrições

As transcrições devem ser fáceis de encontrar junto do próprio áudio/vídeo e, de preferência com hiperligações para o áudio/vídeo.

É importante verificar que as transcrições incluem toda a informação áudio, incluindo diálogos com a identificação de quem está a falar, e todo o tipo de som importante — passos a aproximarem-se, portas a fecharem-se, telefones a tocarem, copos a partirem-se, etc.

A transcrição para um vídeo deve fornecer todo o áudio e toda a informação visual importante, de forma a que dessa forma uma pessoa possa obter todo o conteúdo do vídeo através da leitura do texto da transcrição.

### Audiodescrição

A audiodescriçao, é a descrição de informação visual importante de um vídeo, de forma a tornar a mensagem visual acessível a pessoas que não podem ver a imagem. Por exemplo, ouve-se um estalo, quem bateu em quem? Uma mudança de cena anunciada com um texto "há 24 horas atrás", uma sequência histórica contada apenas com recurso a imagens.

A forma ideal de disponibilizar a áudiodescrição, à semelhança do que sucede com a legenda, seria a de disponibilizar a respetiva pista de áudio separada do vídeo original, permitindo a sua ativação por via de um botão existente no player. Contudo, hoje em dia (2020), tal prática ainda não se revela preticável pela forma inconsistente como esta funcionalidade é controlada. Assim, a forma mais eficaz é mesmo disponibilizar um 2º vídeo em que a pista de áudio seja misturada com a audiodescrição.

## Racional do ponto de verificação

No caso dos leitores multimédia selecionámos duas práticas. São os botões de controlo do player acessíveis via teclado? Está o vídeo ou o áudio disponível com legenda fechada ou uma transcrição alternativa em texto?

A primeira técnica serve utilizadores de leitores de ecrã (usados por pessoas cegas) mas também utilizadores que usam dispositivos apontadores (rato, controlo do ponteiro do rato com o olhar, etc) ou dispositivos com seleção por varrimento (utilizadores que usam manipulos controlados com um qualquer movimento voluntário do corpo, por sopro, etc).

Já a segunda técnica vai ao encontro das pessoas que, por qualquer razão, não consigam ouvir a pista de áudio, só áudio como é o caso de um podcast ou a pista de áudio de um vídeo. Esta técnica vai ao encontro de pessoas surdas mas também pode servir utilizadores que estejam, por exemplo, a ver um vídeo num lugar ruidoso ou num espaço público que esteja a passar vídeo sem áudio. *É de notar que o tipo de legenda que aqui se pretende verificar é a que é especificamente concebida para pessoas surdas, na assunção descrita na introdução deste capítulo - quer isto dizer que não basta verificar se o vídeo tem legendas; é preciso que a legenda responda aos requisitos mencionados para servir pessoas surdas.

Recordamos que estas técnicas não são abrangentes ou definitivas. Fica de fora deste ponto de verificação técnicas como a audiodescrição ou a Língua Gestual Portuguesa (LGP). Ambas as técnicas são recomendadas e cabem naquilo que compõem os requisitos das WCAG 2.1 nível 'AA'.

## Requisitos WCAG 2.1 'AA' aplicáveis

(falta filtrar os requisitos WCAG 2.1 'AA' s/ players)

## Avaliação do requisito constante na Checklist "10 aspetos críticos de acessibilidade funcional"

### Procedimento de teste

Vamos dividir o procedimento de teste em duas partes distintas: (a) acesso via teclado; (b) existência de legendas e/ou transcrição alternativa do áudio em texto.

(a) Para verificar se os botões estão acessíveis via teclado:

<img src="https://github.com/jorgeponto/a11y/blob/master/img/7a.png" alt="">

1. Se tem rato, deixe-o de lado e use as teclas TAB e SHIFT-TAB do seu navegador Web para navegar para a frente e para trás por entre os botões de controlo.
2. Verifique se o foco do cursor consegue passar por todos os botões (executar, parar, avançar, retroceder, controlar volume, etc), e já agora, áreas de informação do player (tempo decorrido, duração, etc).
3. Verifique se a ordem de navegação faz sentido.
4. Verifique se os vários botões estão rotulados e se as diversas informações do players se encontram também identificadas.

Se as condições 2, 3 e 4 se verificarem então é porque o playser cumpre o ponto de verificação da checklist dos "10 aspetos de acessibilidade funcional". 


(b) Para verificar as legendas e a transcrição em texto

<img src="https://github.com/jorgeponto/a11y/blob/master/img/7b.png?raw=true" alt="">

1. Verifique se o seu player dispõe do botão "CC" (p.e. Youtube e Vimeo, são plataformas que contém este botão). 
2. Pressione no botão "CC" e certifique-se que a legenda não é automática
3. Caso o 2 não se verifique, analise se há alguma hiperligação para uma transcrição em texto corresponde ao vídeo ou ao áudio em análise. O texto poderá mesmo fazer parte da página onde se encontra o player.

Se a condição 2 ou a 3 se verificarem então é porque o vídeo ou o áudio cumpre o ponto de verificação da checklist dos "10 aspetos de acessibilidade funcional".


### Ferramentas de validação

O leitor de ecrã ChromeVox (extensão para o navegador Web Chrome) é uma boa ferramenta para analisar o procedimento relativo ao acesso via teclado, referenciado nos procedimentos de teste:

- [ChromeVox (extensão com um leitor de ecrã para usar no Chrome)](https://chrome.google.com/webstore/detail/chromevox-classic-extensi/kgejglhpjiefppelpmljglcjbhoiplfn).

## Checklist

<table>
<caption><em lang="en">Players</em> de vídeo ou áudio</caption>
 <tr>
  <th>verifique se:</th>
  <th>sim</th>
  <th>não</th>
  <th><abbr title="não aplicável">n.a</abbr></th>
 </tr>
 <tr>
  <td>7.1 Deve ser possível ativar os botões de controlo do leitor quer com o rato quer com o teclado</td>
  <td></td>
  <td></td>
  <td></td>
 </tr>
 <tr>
  <td colspan="4">
   <img width="100" alt="" src="https://selo.usabilidade.gov.pt/img/selos/prata/Prata_acessibilidade_7_Players/01_players.svg">
   <p>Os leitores de multimédia não devem iniciar automaticamente a reprodução dos elementos e têm de ser operáveis usando apenas um rato ou usando apenas um teclado.</p>
  </td>
 </tr>
 <tr>
  <td>7.2 O vídeo ou o áudio deve conter preferencialmente legendas fechadas sincronizadas. Caso não seja possível, no mínimo, deve disponibilizar-se uma transcrição textual</td>
  <td></td>
  <td></td>
  <td></td>
 </tr>
 <tr>
  <td colspan="4">
   <img width="100" alt="" src="https://selo.usabilidade.gov.pt/img/selos/prata/Prata_acessibilidade_7_Players/02_players.svg">
   <p>O uso de legendas fechadas destina-se essencialmente a pessoas surdas. Recomendam-se para a produção das referidas legendas técnicas de tradaptação conhecidas para o efeito bem como o enriquecimento das legendas de sons cuja mensagem não seja percetível visualmente (por ex., o toque de uma campaínha de uma porta).</p>
   <p>Para vídeos com mensagens eminentemente visuais (por ex., um vídeo com música de fundo que passa um conjunto de mensagens apenas percetíveis à visão), os mesmos devem ter uma versão equivalente alternativa com produção de audiodescrição. A audiodescrição é fundamental para que pessoas cegas ou com baixa visão possam percecionar a mensagem veiculada.</p>
  </td>
 </tr>
</table>