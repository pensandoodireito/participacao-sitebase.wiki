## Changelog
[Lista de issues fechadas nessa sprint](https://github.com/pensandoodireito/participacao-sitebase/issues?utf8=%E2%9C%93&q=is%3Aclosed+is%3Aissue+milestone%3A%22Sprint+Abril02%22+)

## Atualizar base de dados
Foi subida uma nova versão da base de dados de desenvolvimento do projeto no repositório **participacao-sitebase**. É preciso substituir a base local no ambiente de desenvolvimento pela base nova.
O arquivo está em "participacao-sitebase/db" e está compactado.

Sugere-se fazer um backup da sua base local antes da substituição apenas para poder "voltar" caso haja alguma necessidade.

Se possível ler o exposto em:
https://github.com/pensandoodireito/participacao-sitebase/issues/11


## Todos elementos necessários para a sprint funcionar
### Contact-Form
#### Instalação manual
* Baixar o plugin (__contact-form-plugin__) em https://wordpress.org/plugins/contact-form-plugin/
* Extrair em src/wp-content/plugins
* Ativar o plugin na "rede" do wordpress em: http://localhost/wp-admin/network/plugins.php
* Configurar o form de contato em: http://localhost/wp-admin/admin.php?page=contact_form.php&action=additional  (Corrigir o campo **FROM**)
* Se não houver, criar uma nova página chamada "Contato".
* Adicionar o shortcode do formulário de contato no corpo página: [contact_form] 