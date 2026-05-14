# ESTRUTURA GERAL DO WEBSITE

## OBJETIVO
Gerar dois imagem PNG mostrando layout da home de um novo website:
- Versão desktop. Largura da imagem = 1350px


## ESTRUTURA DO WEBSITE & DIMENSÕES
O HTML do <body> a ser renderiazado vai serguir a estrutura mínima abaixo.  
É importante entender a estrutura do HTML porque ela vai definir algumas dimensões importantes que vão variar entre as versões desktop e mobile.

Estrutura mínima do <body> do HTML do website:
<body>
    <header><section></section></header>
    <main>
        <section><div class="content"></div></section>
    </main>
    <footer><section></section></footer>
</body>

Os únicos filhos do <body> são o <header>, <main> e <footer> e cada um desses filhos sempre vão ter uma ou mais tags <section>.

- O <section> centraliza na tela o conteúdo principal daquela camada.
    - Na versão desktop o section terá 1150px de largura.
    - Na versão mobile o section terá 100% de largura, com 15px de margem em cada lateral.
- As tags <section> podem ou não estar envelopadas por uma <div>.  Se for envelopada por uma <div>, muito provavelmente ela terá um id ou uma classe que o CSS utilizará para adiconar cor ou imagem de fundo que extendem infinitamente para as laterais do <section>..
Exemplo:
-   <div id="news"><section><div class="content"></div></section></div>

A <div class="content"> não é obrigatória nos 3 filhos do <body>.
- A <div class="content"> vai criar paddings laterais, acima e abaixo, evitando que o conteúdo de uma camada toque verticalmente no conteúdo da outra camada.

### Header
O header normalmente abriga o logo e nome da organização, uma tag <nav> para o menu principal, ícones de botões sociais, botões para fazer doações (quando se trata de layout de igreja), quicklinks, etc...

O menu principal de navegação é apresentado da seguinte forma:
-   Desktop: horizontalmente, com os links/botões mostrndo as opções de primeiro nível. 
-   Mobile: Um ícone sandwich deve esconder o menu num dos cantos superiores do webiste.  Ao clicar no ícone, o menu abre verticalmente mostranso o primeiro nível de opção do menu.  Os outros níves também abrirão verticalmente ao clicar no item parente.

Quanto existir subníveis para uma determinada oção de menu, será usada uma seta ou triângulo apontando para baixo, na extremidade direita da tag <li> indicando a existência de sub-menus.

### MAIN
Deverá conter pelo menos uma camada com a estrutura mínima <section><div class="content"></div></section>.
Outras camadas podem compor o <main>, dando uma variação de visual à página, usando diferentes cores de background e distribuição do conteúdo.

### FOOTER
Deverá conter o endereço da organização.
Outros elementos opcionais são:
- Um retângulo pequeno contendo o Google Map com a localização da organização
- Formulário para "Subscribe to our Mailing List"
- Ícones para as mídias sociais (Facebood, Instagram, YouTube, etc...)









O layout deve ser dividido em layers horizontais, cada um representando uma sessão/assunto
O HTML que montará esse website terá a seguinte estrutura básica:

No primeiro layout, considerado o header do website, deve haver o logo à esquerda ou centro, o primeiro nível do menu horizontal conforme listado abaixo, e os botões de mídia social e botão "Online Giving com um certo destaque.
Home
Our Parish
Masses & Devotions (indicando que há opções de submenu)
Sacraments (indicando que há opções de submenu)
Ministries

Faith Formation
News & Events (indicando que há opções de submenu)
No segundo layer uma foto da igreja com horário das missas e botão para Request Mass Intention
No terceiro layer o slide show com as news, seguindo as epecificações abaixo:
3 ou 4 imgens tamanho tal
setas de indicação 
O quarto layer divide a página em duas metades:
Na metade da esquerda botões para highights da igreja:
Calendar of Events - mostrando as atividades do dia
rotator com sponsor, com botão para "Become a sponsor"
No último layer, o footer bla bla bla
O layout deverá ter as seguintes cores:
primaria = #??????
complementar = #??????
alternativa = #????????