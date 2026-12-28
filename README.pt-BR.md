# Esta é a versão 3.16.0 alpha 3+dev do Python

[![Status da build do CPython](https://github.com/python/cpython/actions/workflows/build.yml/badge.svg?branch=main&event=push)](https://github.com/python/cpython/actions)
[![Status da build do Azure DevOps](https://dev.azure.com/python/cpython/_apis/build/status/Azure%20Pipelines%20CI?branchName=main)](https://dev.azure.com/python/cpython/_build/latest?definitionId=4&branchName=main)
[![Discourse](https://img.shields.io/badge/discourse-join_chat-brightgreen.svg)](https://discuss.python.org/)

Copyright © 2001 Python Software Foundation. Todos os direitos reservados.

Consulte o fim deste arquivo para obter informações adicionais sobre
copyright e licença.

## Informações gerais

- Website: https://www.python.org
- Código-fonte: https://github.com/python/cpython
- Rastreador de issues: https://github.com/python/cpython/issues
- Documentação: https://docs.python.org
- Guia do desenvolvedor: https://devguide.python.org/

## Contribuindo com o CPython

Para obter instruções mais completas sobre como contribuir com o
desenvolvimento do CPython, consulte o
[Guia do desenvolvedor](https://devguide.python.org/).

## Usando o Python

Pacotes instaláveis do Python e outras informações estão disponíveis em
[python.org](https://www.python.org/).

## Instruções de compilação

No Unix, Linux, BSD, macOS e Cygwin:

```sh
./configure
make
make test
sudo make install
```

Isso instalará o Python como `python3`.

Você pode passar várias opções para o script de compilação executando
`./configure --help` para saber mais. No macOS, em sistemas de arquivos
que diferenciam maiúsculas de minúsculas, o executável é chamado
`python.exe`; em outros sistemas, ele se chama `python`.

A compilação de uma instalação completa do Python exige o uso de várias
bibliotecas adicionais de terceiros, dependendo da plataforma. Nem todos os
módulos da biblioteca padrão podem ser compilados ou utilizados em todos os
ambientes. Consulte a seção
[Dependências de compilação](https://devguide.python.org/getting-started/setup-building.html#build-dependencies)
do [Guia do desenvolvedor](https://devguide.python.org/) para obter
informações atualizadas sobre dependências das diferentes distribuições Linux.

No macOS, há opções adicionais de compilação relacionadas ao framework macOS
e a builds universais. Consulte
[Mac/README.rst](https://github.com/python/cpython/blob/main/Mac/README.rst).

No Windows, consulte
[Platforms/Windows/readme.txt](https://github.com/python/cpython/blob/main/Platforms/Windows/readme.txt).

Para compilar pacotes do Windows, consulte
[Platforms/Windows/layout/README.md](https://github.com/python/cpython/blob/main/Platforms/Windows/layout/README.md).

Se desejar, você pode criar um subdiretório e executar o configure a partir
dele. Por exemplo:

```sh
mkdir debug
cd debug
../configure --with-pydebug
make
make test
```

Isso falhará se você também tiver compilado no diretório raiz. Nesse caso,
execute primeiro `make clean`.

Para obter uma build otimizada, execute
`configure --enable-optimizations` antes de executar `make`. Essa opção
ativa a Otimização Guiada por Perfil (PGO). Para habilitar a Otimização
de Tempo de Link (LTO), use `--with-lto`. Para mais detalhes, consulte as
seções abaixo.

### Otimização Guiada por Perfil

O PGO aproveita os compiladores GCC ou Clang recentes. Quando utilizado,
por meio de `configure --enable-optimizations` ou de
`make profile-opt`, independentemente das opções do configure, todo o
diretório do Python é limpo de artefatos de compilação anteriores.

Uma versão instrumentada do interpretador é criada. Essa versão intermediária
contém instruções de profiling embutidas e não é adequada para cargas de
trabalho reais.

Depois que a versão instrumentada é construída, o Makefile executa uma carga
de trabalho de treinamento. Esse passo é necessário para coletar dados de
perfil. Os resultados dessa etapa também são suprimidos na saída padrão.

O passo final utiliza as informações coletadas para produzir o executável
final, adequado para distribuição e uso em ambientes de produção.

### Otimização de Tempo de Link

Habilitada com a opção `--with-lto` do configure, o LTO aproveita as
capacidades dos compiladores modernos para otimizar os limites arbitrários
entre os arquivos `.o`, proporcionando ganhos de desempenho em alguns
sistemas.

## Novidades

Consulte o documento
[Novidades do Python 3.16](https://docs.python.org/3.16/whatsnew/3.16.html)
para uma visão geral abrangente das mudanças. Para um registro de alterações
mais detalhado, consulte
[Misc/NEWS](https://github.com/python/cpython/tree/main/Misc/NEWS.d), mas
uma apresentação completa das mudanças só pode ser obtida pelo
[histórico de commits](https://github.com/python/cpython/commits/main).

Se quiser instalar várias versões, consulte a seção
"Instalando várias versões".

## Documentação

A
[documentação do Python 3.16](https://docs.python.org/3.16/)
está disponível online e é atualizada diariamente.

Ela também pode ser baixada em diversos formatos para acesso mais rápido.
A documentação está disponível em HTML, EPUB e reStructuredText; este último
formato é destinado principalmente a autores de documentação, tradutores e
pessoas que precisam de recursos específicos de formatação.

Para informações sobre como compilar a documentação do Python, consulte
[Doc/README.rst](https://github.com/python/cpython/blob/main/Doc/README.rst).

## Testes

Para testar o interpretador, execute `make test` no diretório raiz. O conjunto
de testes produz uma saída que geralmente pode ser ignorada quando se refere a
testes ignorados por recursos opcionais que não podem ser importados. Se uma
mensagem indicar falha em um teste ou aparecer uma descrição de traceback ou
core dump, alguma coisa está errada.

Por padrão, os testes são impedidos de consumir recursos excessivos, como
espaço em disco e memória. Para executar os testes mais completos, use
`make buildbottest`.

Se algum teste falhar, execute novamente os testes problemáticos em modo
detalhado. Por exemplo, se `test_os` e `test_gdb` falharem:

```sh
make test TESTOPTS="-v test_os test_gdb"
```

Se a falha persistir, isso pode indicar um problema no Python ou no ambiente.
Nesse caso,
[registre um relatório de bug](https://github.com/python/cpython/issues)
incluindo os detalhes relevantes.

Consulte
[Executando e escrevendo testes](https://devguide.python.org/testing/run-write-tests.html)
no Guia do desenvolvedor.

## Instalando várias versões

No Unix e no macOS, se você pretende usar vários prefixes de instalação,
deverá cuidar para que o executável principal do Python não seja sobrescrito
por uma versão diferente. Todos os arquivos e diretórios criados pelo
`make altinstall` contêm o número da versão principal e podem coexistir.
O `make install` cria `${prefix}/bin/python3`, que aponta para a versão
principal.

Por exemplo, para instalar Python 2.7, 3.6 e 3.15, sendo o 3.15 a versão
principal, execute o configure e os comandos make instalando o 3.15 no diretório
de construção correspondente e use `make altinstall` nos demais.

## Cronograma de versões

Consulte o
[PEP 826](https://peps.python.org/pep-0826/)
para obter detalhes sobre o cronograma da versão Python 3.16.

## Copyright e informações de licença

Copyright © 2001 Python Software Foundation. Todos os direitos reservados.

Copyright © 2000 BeOpen.com. Todos os direitos reservados.

Copyright © 1995-2001 Corporation for National Research Initiatives.
Todos os direitos reservados.

Copyright © 1991-1995 Stichting Mathematisch Centrum.
Todos os direitos reservados.

Consulte a [LICENÇA](https://github.com/python/cpython/blob/main/LICENSE)
para obter informações sobre o histórico deste software, os termos e
condições de uso e a RENÚNCIA A TODAS AS GARANTIAS.

Esta distribuição do Python não contém código da GNU General Public License
(GPL), portanto pode ser utilizada em projetos proprietários. Existem
interfaces para algum código GNU, mas elas são totalmente opcionais.

Todas as marcas comerciais mencionadas neste documento pertencem a seus
respectivos proprietários.
