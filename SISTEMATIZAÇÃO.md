 * Criar a página (Page) "Sistematização" (/sistematizacao) no admin do sub-site do Marco Civil da Internet.
 * Criar a página (Page) "Debate em números" (/debate-em-numeros) no admin do sub-site do Marco Civil da Internet.

***
## Form de Envio de Contribuições
Referente à issue: pensandoodireito/participacao-sitebase#97

Adicionar o plugin [Contact Form 7](https://wordpress.org/plugins/contact-form-7/) e ativá-lo na rede.

Em seguida, na **Página de Administração do Plugin** (dentro do subsite do marco civil) (http://localhost/marcocivil/wp-admin/admin.php?page=wpcf7) criar um novo formulário.

Primeiro altere o nome do formulário, clicando sobre o nome atual ("Novo Formulário" ou algo assim).

No campo "Formulário" preencha com:
> <p>Seu nome (obrigatório)<br />
>    [text* your-name] </p>
>
><p>Seu e-mail (obrigatório)<br />
>    [email* your-email] </p>
>
><p>Sua contribuição<br/>
>[file* contribuicao-minuta-pdf filetypes:pdf|txt|doc|odt limit:2mb]</p>
>
><p>[submit "Enviar"]</p>

Agora na caixa **Mail** adicione **[contribuicao-minuta-pdf]** ao campo "Arquivos Anexos".

Faça os ajustes desejados nos campos abaixo.

Por fim, copie o shortcode do formulário. Ele está no começo da página e será parecido com:
> [contact-form-7 id="416" title="Contribuição Decreto"]

e adicione-o no content da página "sistematização" pela interface admin do wordpress.
