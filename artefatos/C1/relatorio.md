# C1 - Commons IO

## 1. Cenario e branch

- Cenario iniciado: C1.
- Cenario concluido: C1.
- Cenarios J1 e D1: concluidos anteriormente e nao alterados nesta etapa.
- Branch criada: `refactor/c1-factory-encoding-writer`.
- Commit V1: `e3dc23c34edb6bbcd1d75114ef154acbdafc930f`.
- Tag baseline: `baseline-artigo`.
- Estado atual: branch C1 ativa, sem alteracoes nao commitadas no repositorio.

## 2. Pre-condicoes

- HEAD confirmado antes da mudanca: `df1773a26b12918f08e6017c09a0a45f6b064e4a` (`Bump github/codeql-action/init from 4.39.3 to 4.39.4`), exatamente o hash registrado no prompt.
- Tag `baseline-artigo`: criada no HEAD.
- Branch `refactor/c1-factory-encoding-writer`: criada.
- JDK usado: Eclipse Adoptium OpenJDK `21.0.13.1`.
- Maven usado: `3.9.9`.
- Nivel de linguagem do projeto: Java 8; o build compilou com `release 8`.
- Arquivos lidos antes da mudanca:
  - `AGENTS.md`;
  - `CONTRIBUTING.md`;
  - `src/main/java/org/apache/commons/io/output/FileWriterWithEncoding.java`;
  - a ficha C1 em `progresso_analise.md`.
- Passo 0 concluido: HEAD confirmado, branch criada, tag criada e `mvn clean test` baseline executado antes da refatoracao.
- A ficha C1 confirmou uma cadeia de tres ramos em `initWriter`: null/Charset, CharsetEncoder e String.

## 3. O que mudou

- Arquivo alterado:
  - `src/main/java/org/apache/commons/io/output/FileWriterWithEncoding.java`.
- Arquivos criados pela refatoracao no repositorio: nenhum.
- Abstracao interna criada:
  - `EncodingWriterFactory`.
- Implementacoes privadas internas criadas:
  - `CharsetEncodingWriterFactory`;
  - `CharsetEncoderWriterFactory`;
  - `StringEncodingWriterFactory`.
- A selecao ocorre em um unico ponto: `EncodingWriterFactory.forEncoding(Object)`.
- `initWriter(File, Object, boolean)` manteve a assinatura.
- O bloco de fechamento de stream e remocao de arquivo inexistente antes da criacao manteve o fluxo original.
- Nenhuma API publica foi alterada.
- Nenhum POM, dependencia, plugin ou configuracao de build foi alterado.
- Nao houve alteracao no `Builder`.
- Diffstat:

```text
 src/main/java/org/apache/commons/io/output/FileWriterWithEncoding.java | 45 +++++++++++++++++++---
 1 file changed, 38 insertions(+), 7 deletions(-)
```

## 4. Como os invariantes foram preservados

- `encoding == null` e `encoding instanceof Charset` continuam usando `Charsets.toCharset((Charset) encoding)`.
- `encoding instanceof CharsetEncoder` continua criando `OutputStreamWriter(outputStream, CharsetEncoder)`.
- Todo valor nao reconhecido continua tomando o ramo String e executando `(String) encoding`, preservando a excecao de cast para tipos invalidos.
- `Objects.requireNonNull(file, "file")` permaneceu no inicio.
- `file.exists()` continua determinando `fileExistedAlready`.
- `FileUtils.newOutputStream(file, append)` continua sendo chamado no mesmo ponto.
- A captura de `IOException | RuntimeException` continua fechando `outputStream` com `IOUtils.closeQuietlySuppress(outputStream, ex)`.
- Quando o arquivo nao existia antes e a criacao falhou, `FileUtils.deleteQuietly(file)` continua sendo chamado.
- A excecao original continua sendo relancada.
- O construtor da classe e o `Builder` nao foram alterados.

## 5. Testes

- JDK: Eclipse Adoptium OpenJDK `21.0.13.1`.
- Maven: `3.9.9`.
- Comando ANTES da refatoracao: `mvn clean test`.
- Resultado ANTES:
  - 7741 testes executados;
  - 0 falhas;
  - 7 erros;
  - 62 ignorados;
  - `BUILD FAILURE`, explicado por falta de privilegio de criacao de link simbolico no Windows.
- Comando ANTES focal: `mvn -Dtest=FileWriterWithEncodingTest test`.
- Resultado ANTES focal:
  - 27 testes executados;
  - 0 falhas;
  - 0 erros;
  - `BUILD SUCCESS`.
- Comando DEPOIS da refatoracao final: `mvn clean test`.
- Resultado DEPOIS:
  - 7741 testes executados;
  - 0 falhas;
  - 7 erros;
  - 62 ignorados;
  - `BUILD FAILURE`, pelos mesmos 7 erros de link simbolico.
- Comando DEPOIS focal: `mvn -Dtest=FileWriterWithEncodingTest test`.
- Resultado DEPOIS focal:
  - 27 testes executados;
  - 0 falhas;
  - 0 erros;
  - `BUILD SUCCESS`.
- A lista exata dos 7 erros antes e depois foi idêntica:
  1. `org.apache.commons.io.file.PathUtilsCopyTest.testCopyDirectoryTargetInsideSourceWithCopyOptions`;
  2. `org.apache.commons.io.file.PathUtilsCopyTest.testCopyDirectoryPreservesSymlinks(Path)`;
  3. `org.apache.commons.io.file.PathUtilsCopyTest.testCopyDirectoryWithNoFollowLinksPreservesAbsoluteSymbolicLinkToFile`;
  4. `org.apache.commons.io.file.PathUtilsCopyTest.testCopyDirectoryWithNoFollowLinksPreservesRelativeSymbolicLinkToFile`;
  5. `org.apache.commons.io.FileUtilsTest.testCopyDirectory_SymbolicLinkExternalFile`;
  6. `org.apache.commons.io.FileUtilsTest.testCopyDirectory_brokenSymbolicLink`;
  7. `org.apache.commons.io.FileUtilsTest.testCopyDirectory_SymbolicLink`.
- Todos os 7 falham com `java.nio.file.FileSystemException`: `O cliente não tem o privilégio necessário` ao criar/copiar links simbolicos no Windows.
- Diferenca no conjunto de erros: nenhuma.

## 6. Checagens do projeto

- Foram executadas depois da refatoracao final:
  - `mvn apache-rat:check checkstyle:check spotbugs:check pmd:check`.
- Resultado:
  - Apache RAT: `No issues found`;
  - Checkstyle: `0 Checkstyle violations`;
  - SpotBugs: `BugInstance size is 0`, `No errors/warnings found`;
  - PMD: `BUILD SUCCESS`.
- A primeira execucao das checagens encontrou 3 violacoes PMD novas nas implementacoes internas, pois classes privadas sem subclasses poderiam ser `final`. As tres classes foram tornadas `final`; a execucao final passou.
- Nao foi possivel comparar com baseline separado dessas checagens, pois nao foram executadas antes da mudanca. O baseline da suite Maven ja inclui RAT e executou `No issues found`.
- `japicmp:cmp` nao foi executado nesta etapa.
- Nenhum resultado de japicmp foi usado para afirmar mudanca ou ausencia de mudanca de API.

## 7. Lacunas e riscos

- O ambiente Windows nao concede privilegio de criacao de links simbolicos, portanto os mesmos 7 testes nao podem passar nesta maquina.
- A cobertura direta de C1 continua sendo o teste focal `FileWriterWithEncodingTest`, executado com 27 testes antes e depois.
- O parametro aceita `Object` e tipos fora dos tres ramos conhecidos continuam sujeitos ao cast existente para `String`; isso foi preservado no codigo.
- A lista exata de erros foi comparada pelos nomes das classes/metodos e pelos XMLs Surefire, nao apenas pelo total.
- Nenhuma afirmacao foi feita sobre melhoria ou piora de acoplamento, coesao, complexidade ou manutenibilidade.

## 8. Desvios do prompt

- Nao houve alteracao de testes.
- Nao houve adicao de testes.
- Nenhum POM ou configuracao de build foi alterado.
- Nenhuma API publica ou protegida foi alterada.
- Nenhum arquivo fora de `FileWriterWithEncoding.java` foi alterado no repositorio.
- Nenhuma parte fora de C1 foi refatorada.
- O suite baseline teve exatamente os 7 erros conhecidos de links simbolicos no Windows e prosseguiu como linha de base explicada.
- Foi feita uma correção necessaria de estilo (`final`) encontrada por PMD nas novas classes; ela nao altera comportamento.
- `japicmp:cmp` nao foi executado.
- Nenhum push, PR ou alteracao de historico anterior foi feito.
- Nenhum SonarQube ou CK foi instalado ou executado.

## 9. Classificacao do padrao

- Resultado real: **fabrica simples com elementos de Strategy**, mais proximo de uma fabrica simples interna.
- Motivo: `forEncoding` seleciona uma unica implementacao entre tres formas de criacao e delega a construcao de `OutputStreamWriter`.
- Existe uma interface comum e implementacoes separadas, mas o objetivo central desta unidade continua sendo selecionar/encapsular a criacao de um objeto, nao alterar um algoritmo de alto nivel em tempo de execucao.
- Portanto, o resultado esta mais proximo de **fabrica simples** do que de uma Strategy completa; nao representa Factory Method classico, pois nao existe um metodo de fabrica sobrescrito em subclasses.
