# PhpStorm

PhpStorm suporta nativamente os estilos de codificação do Wordpress, a partir da versão 8. 

Para efetuar a configuração na sua IDE siga os seguintes passos:

1. Abra `Project Settings` > `Code Style` > `PHP`.
2. Selecione `Set From...` (canto direito da janela) > `Predefined Style` > `WordPress`.

Agora sua IDE já está configurada para utilizar os padrões de codificação do Wordpress.

Todo o código do **Pensando o Direito** (temas e plugins) já segue os padrões de codificação dessa forma. 

É recomentado que antes de qualquer commit ou pull request você aplique a formatação no código-fonte do que você alterou, dessa forma, evita-se que o código-fonte fique fora do padrão com o passar do tempo.

Para aplicar a formatação do código-fonte siga os seguintes passos:

1. Abra o menu `Code` > `Reformat Code`.
2. Na janela que irá aparecer selecione `Run`.

Você pode aplicar a reformatação do código tanto em um trecho de código selecionado no arquivo que você estiver editando atualmente, no arquivo completo ou em vários arquivos, diretórios e subdiretórios caso você os selecione a partir da aba `Project` na lateral esquerda da IDE.

# Exceções

São consideradas exceções às regras de formatação as bibliotecas de terceiros e forks de projetos que são utilizados no projeto, por exemplo o plugin Delibera.

Também devem se evitar as formatações nos arquivos JavaScript e CSS que foram "minificados", como os arquivos contendo jQuery e Bootstrap