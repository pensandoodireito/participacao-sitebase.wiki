Relativo à Issue #41
### Modificações necessárias via painel de admin
* Criar os menus:
Ir em Aparência > Menus > Criar um novo menu 
 - Opção "Nome do Menu": use "principal" ou "secundário" de acordo com o menu que está criando: 
    * Primário (será o menu com as principais opções do site)
    * Secundário (será o menu que fica logo abaixo da barra "Brasil")
 - Após criar o menu aparecerá um box em que uma das opções é "Configurações do menu", neste box faça o seguinte:
    - na opção "Posições no Tema" selecione Menu Primário ou Menu Secundário (de acordo com o menu que está criando)
 - No menu lateral esquerdo (Páginas) vá em Links* e use para URL o endereço /nomedapagina (ex.: /publicacoes) e em Texto do Link use o nome do item que deve ser exibido no menu (ex: Publicações). Clique em Adicionar ao Menu. Faça este passo para todos os itens deste menu.

== INSTRUÇÕES ESPECÍFICAS PARA A PERSONALIZAÇÃO DO MENU PRINCIPAL: ==
Para que o menu PRINCIPAL fique com o layout correto é necessário habilitar a **classe** e a **descrição** dos itens do menu. Para fazer isto, vá em "Opções de Tela", no topo superior direito da tela de edição do menu e habilite as opções:
  - Em "Mostrar propriedades avançadas de menu" selecione "Classes CSS" e "Descrição".
Após ter feito esta habilitação será possível fazer a seguinte alteração:
  - em "Estrutura do Menu" (na mesma página que está), você verá uma lista com os itens de menu que criou para o menu PRIMARIO;
  - Clique na setinha que é exibida ao lado de cada item e faça a seguinte alteração:
    * Em "Classes de CSS (opcional)" insira "navegacao-destaque-item col-xs-6 col-md-4" (sem aspas) e em "Descrição" utilize o texto defino pela equipe de comunicação para o projeto; Lembre-se de repetir esta alteração em cada um dos itens deste menu.

No menu SECUNDÁRIO não é necessário utilizar nenhuma classe extra.
--------------*



* ATENÇÃO: Cuidado ao criar os menus nos subsites, provavelmente você deverá utilizar a opção "Link" para conseguir fazer com que os itens dos menus sejam vinculados ao "root site" e não ao subsite. Por exemplo: "marcocivil/o-que-e/" ao invés de "/o-que-e/"
