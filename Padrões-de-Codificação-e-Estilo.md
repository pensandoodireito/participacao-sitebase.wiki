# Visão Geral

O pensando o direito é um projeto construído usando WordPress, porém os padrões de codificação recomendados pelo WordPress diferem muito dos padrões recomendados pela maior parte da comunidade PHP, através das [PSRs](http://www.php-fig.org/psr/). Desta forma, optamos por seguir com os padrões de codificação mais adotados, ou seja, as PSRs.

# Guia Geral de Estilos e Codificação

- Arquivos DEVEM usar somente as tags `<?php` e `<?=`.

- Arquivos DEVEM usar somente a codificação UTF-8 sem BOM para códigos PHP.

- Arquivos DEVERIAM *ou* declarar símbolos (classes, funções, constantes, etc.)
  *ou* causar efeitos colaterais (e.g. gerar output, modificar configurações no php.ini, etc.), mas NÃO DEVERIAM fazer ambos.

- Namespaces e classes DEVEM seguir [PSR-0](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-0.md).

- Nomes de classes DEVEM ser declaradas em `StudlyCaps`.

- Constantes de classes DEVEM ser declaradas totalmente com letras maiúsculas e separadas por underscores.

- Nomes de métodos DEVEM ser declarados em `camelCase`.

- Códigos DEVEM utilizar 4 espaços para indentação, não tabs.

- NÃO DEVE existir um limite absoluto no comprimento da linha; O limite relativo DEVE ser de 120 caracteres; As linhas DEVERIAM ter 80 caracteres ou menos.

- DEVE existir uma linha em branco após da declaração do `namespace` e DEVE existir uma linha em branco após o bloco de declarações de `use`.

- Chaves de abertura para classes DEVEM ser colocadas na linha seguinte e chaves de fechamento DEVEM ser colocadas na linha após o corpo da classe.

- Chaves de abertura para métodos DEVEM ser colocadas na linha seguinte e chaves de fechamento DEVEM ser colocadas na linha após o corpo do método.

- Visibilidade DEVE ser declarada em todas as propriedades e métodos; `abstract` e `final` DEVEM ser declarados antes da visibilidade; `static` DEVE ser declarado depois da visibilidade.

- Palavras-chave de estruturas de controle DEVEM ter um espaço depois delas; chamadas de métodos e funções NÃO DEVEM.
  
- Chaves de abertura para estruturas de controle DEVEM ser colocadas na mesma linha e chaves de fechamento DEVEM ser colocadas na linha após o corpo da estrutura de controle.

- Parenteses de abertura para estruturas de controle NÃO DEVEM ter um espaço depois delas e parenteses de fechamento para estruturas de controle NÃO DEVEM ter um espaço antes.

# Exemplos

Abaixo está um exemplo de função para simplesmente demonstrar como os padrões propostos funcionam para o carregamento automático.

```php
<?php

function autoload($className)
{
    $className = ltrim($className, '\\');
    $fileName  = '';
    $namespace = '';
    if ($lastNsPos = strrpos($className, '\\')) {
        $namespace = substr($className, 0, $lastNsPos);
        $className = substr($className, $lastNsPos + 1);
        $fileName  = str_replace('\\', DIRECTORY_SEPARATOR, $namespace) . DIRECTORY_SEPARATOR;
    }
    $fileName .= str_replace('_', DIRECTORY_SEPARATOR, $className) . '.php';

    require $fileName;
}
```

Este exemplo engloba algumas das regras abaixo como uma rápida visão geral:

```php
<?php
namespace Vendor\Package;

use FooInterface;
use BarClass as Bar;
use OtherVendor\OtherPackage\BazClass;

class Foo extends Bar implements FooInterface
{
    public function sampleFunction($a, $b = null)
    {
        if ($a === $b) {
            bar();
        } elseif ($a > $b) {
            $foo->bar($arg1);
        } else {
            BazClass::bar($arg2, $arg3);
        }
    }

    final public static function bar()
    {
        // corpo do método
    }
}
```

# Detalhes de Padrões de Codificação e Estilo

Como o intuito deste guia é seguir os padrões propostos através das PSRs, mais detalhes e exemplos dos estilos de codificação podem ser observados nas próprias PSRs.

- [PSR-0](https://github.com/php-fig/fig-standards/blob/master/accepted/pt-BR/PSR-0.md)
- [PSR-1](https://github.com/php-fig/fig-standards/blob/master/accepted/pt-BR/PSR-1-padrao-basico-de-codificacao.md)
- [PSR-2](https://github.com/php-fig/fig-standards/blob/master/accepted/pt-BR/PSR-2-guia-de-estilo-de-codificacao.md)