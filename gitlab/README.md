# GitLab CI/CD — resumo prático e laboratório

> Resumo didático do capítulo sobre GitLab CI/CD, com explicações práticas, exemplos de configuração e exercícios para simulação.

## Sumário

1. [O que é GitLab CI/CD?](#1-o-que-é-gitlab-cicd)
2. [Arquitetura: GitLab, Runner e executors](#2-arquitetura-gitlab-runner-e-executors)
3. [O arquivo `.gitlab-ci.yml`](#3-o-arquivo-gitlab-ciyml)
4. [Stages e Jobs](#4-stages-e-jobs)
5. [A diretiva `needs` e DAG](#5-a-diretiva-needs-e-dag)
6. [Artifacts e Cache](#6-artifacts-e-cache)
7. [Rules](#7-rules)
8. [Outras diretivas importantes](#8-outras-diretivas-importantes)
9. [Laboratório prático](#9-laboratório-prático)
10. [Runners próprios](#10-runners-próprios)
11. [Resumo para revisão](#11-resumo-para-revisão)
12. [Roteiro sugerido](#12-roteiro-sugerido)

---

## 1. O que é GitLab CI/CD?

Imagine que desenvolveste uma aplicação e armazenaste seu código em um repositório GitLab. A cada `git push`, algumas tarefas poderiam ser executadas automaticamente:

1. Verificar se o código está correto.
2. Executar testes.
3. Compilar o programa.
4. Gerar os arquivos necessários.
5. Publicar a aplicação em um ambiente.

Essa é a finalidade do CI/CD.

| Sigla | Significado | Na prática |
|---|---|---|
| CI | Continuous Integration (Integração Contínua) | Testar e integrar alterações de código automaticamente. |
| CD | Continuous Delivery (Entrega Contínua) | Preparar automaticamente versões para publicação. |
| CD | Continuous Deployment (Implantação Contínua) | Publicar automaticamente as versões aprovadas. |

Na **entrega contínua**, a publicação em produção pode depender de aprovação humana. Na **implantação contínua**, a publicação também é automatizada.

## 2. Arquitetura: GitLab, Runner e executors

Existem três elementos principais:

- **GitLab:** recebe o código e coordena a execução do pipeline.
- **GitLab Runner:** agente que executa efetivamente os trabalhos (*jobs*).
- **Jobs:** tarefas individuais, como compilar, testar ou publicar uma aplicação.

O GitLab organiza os trabalhos e os distribui para Runners disponíveis. O Runner executa os comandos definidos na configuração.

### 2.1 Tipos de Runner

- **Instance Runner:** pode ser compartilhado por projetos de uma instância GitLab.
- **Group Runner:** associado a um grupo e disponível para seus projetos.
- **Project Runner:** associado a um projeto específico.

### 2.2 Executors

O executor define como o Runner executará os jobs.

| Executor | Como funciona |
|---|---|
| Shell | Executa comandos diretamente no sistema operacional do Runner. |
| Docker | Executa os trabalhos em contêineres. |
| Kubernetes | Cria Pods para executar os trabalhos no cluster. |
| Custom | Permite implementar mecanismos personalizados de execução. |

O executor Shell é simples para um laboratório local; Docker permite experimentar ambientes isolados.

## 3. O arquivo `.gitlab-ci.yml`

O GitLab procura, na raiz do repositório, um arquivo chamado exatamente `.gitlab-ci.yml`. Ele utiliza YAML e descreve o funcionamento do pipeline.

### 3.1 Exemplo básico

```yaml
stages:
  - build
  - test
  - deploy

compilar:
  stage: build
  script:
    - echo "Compilando a aplicação..."

testar:
  stage: test
  script:
    - echo "Executando os testes..."

publicar:
  stage: deploy
  script:
    - echo "Publicando a aplicação..."
```

- `stages`: declara os estágios e sua ordem.
- Nome do job (`compilar`, `testar`, `publicar`): identifica cada trabalho.
- `stage`: informa a qual estágio o job pertence.
- `script`: lista os comandos que serão executados.

Os comandos `echo` são exemplos didáticos: não compilam nem publicam um programa real.

## 4. Stages e Jobs

- **Stage:** uma etapa do pipeline.
- **Job:** um trabalho executado dentro de uma etapa.

A regra geral é: **stages são sequenciais; jobs de um mesmo stage podem executar em paralelo**, desde que existam Runners disponíveis.

```yaml
stages:
  - test
  - deploy

teste_unitario:
  stage: test
  script:
    - echo "Teste unitário"

teste_integracao:
  stage: test
  script:
    - echo "Teste de integração"

publicar:
  stage: deploy
  script:
    - echo "Publicação"
```

Os dois testes podem ser executados simultaneamente. `publicar` aguarda a conclusão dos jobs do estágio `test`.

Se não forem declarados estágios personalizados, os três estágios padrão são `build`, `test` e `deploy`. Se um job não declarar `stage`, será associado ao estágio `test`, desde que disponível na configuração.

## 5. A diretiva `needs` e DAG

Imagine dois jobs no estágio `build`: `compilar_aplicacao`, que demora 15 minutos, e `compilar_documentacao`, que demora 1 minuto. Um job de publicação da documentação depende apenas da documentação compilada.

Sem `needs`, ele precisaria aguardar a conclusão de todo o estágio anterior. Com `needs`:

```yaml
publicar_documentacao:
  stage: deploy
  needs:
    - compilar_documentacao
  script:
    - echo "Publicando documentação"
```

Assim, o job pode começar quando sua dependência terminar, sem esperar pela compilação da aplicação.

Isso permite construir um **DAG (Directed Acyclic Graph — Grafo Acíclico Dirigido)**, com dependências específicas entre jobs e maior flexibilidade na execução.

## 6. Artifacts e Cache

Embora os dois mecanismos armazenem arquivos, suas finalidades são diferentes.

| Característica | Artifacts | Cache |
|---|---|---|
| Finalidade | Transportar resultados de jobs | Reaproveitar arquivos para acelerar execuções |
| Exemplos | Binários compilados, relatórios | Dependências baixadas, pacotes |
| Persistência | Armazenados pelo GitLab conforme configuração e expiração | Não há garantia de disponibilidade |
| Uso típico | Passar arquivos do build para o deploy | Evitar baixar dependências novamente |

### 6.1 Artifacts

Artifacts são arquivos produzidos por um job e armazenados pelo GitLab para serem baixados ou utilizados por outros jobs.

```yaml
compilar:
  stage: build
  script:
    - mkdir -p bin
    - echo "Programa compilado" > bin/programa.txt
  artifacts:
    paths:
      - bin/
    expire_in: 1 week

testar:
  stage: test
  script:
    - cat bin/programa.txt
```

O primeiro job cria `bin/programa.txt`; o GitLab armazena o arquivo como artifact; o job seguinte recebe o artifact e consegue ler seu conteúdo.

`expire_in` define por quanto tempo o artifact deve ser mantido antes de expirar, sujeito às configurações de retenção do GitLab.

### 6.2 Cache

Cache serve para reaproveitar arquivos entre execuções, evitando trabalho repetido, como baixar dependências novamente.

```yaml
instalar_dependencias:
  stage: build
  cache:
    paths:
      - .cache/
  script:
    - mkdir -p .cache
    - echo "Dependências reutilizáveis" > .cache/deps.txt
```

**Regra para memorizar:**

- Artifacts = resultados que precisam ser preservados e compartilhados.
- Cache = arquivos reutilizáveis para acelerar o processamento.

Não se deve depender do cache como mecanismo garantido de transferência de resultados entre jobs.

## 7. Rules

Nem sempre queremos executar todos os jobs em todas as situações. `rules` controla quando um job será incluído no pipeline.

### 7.1 Condição por branch

```yaml
publicar:
  stage: deploy
  script:
    - echo "Publicando em produção"
  rules:
    - if: '$CI_COMMIT_BRANCH == "main"'
```

O job somente será incluído quando a branch for `main`.

### 7.2 Condição por arquivos alterados

```yaml
analisar_documentacao:
  stage: test
  script:
    - echo "Analisando documentação"
  rules:
    - changes:
        - docs/**/*
```

Esse job será incluído quando houver alterações nos arquivos da pasta `docs/`, conforme o contexto de avaliação das regras do pipeline.

`rules` é a abordagem moderna para controlar a inclusão de jobs. `only` e `except` são diretivas legadas que podem aparecer em materiais antigos.

## 8. Outras diretivas importantes

| Diretiva | Finalidade |
|---|---|
| `script` | Comandos principais do job |
| `before_script` | Comandos executados antes do script principal |
| `after_script` | Comandos executados depois do script principal |
| `image` | Imagem de contêiner utilizada pelo job |
| `variables` | Define variáveis de ambiente |
| `tags` | Seleciona Runners com determinadas etiquetas |
| `retry` | Configura novas tentativas em caso de falha |
| `allow_failure` | Permite que o pipeline continue mesmo com a falha daquele job |
| `needs` | Define dependências diretas entre jobs |
| `include` | Importa configurações de outros arquivos |
| `default` | Define configurações comuns herdadas pelos jobs |

### 8.1 Exemplo de tags

```yaml
compilar:
  tags:
    - linux
    - docker
  script:
    - echo "Executando"
```

O GitLab procurará um Runner que possua as etiquetas `linux` e `docker`.

Atenção: `tags` aqui não são tags de versões do Git. São etiquetas utilizadas para selecionar o Runner adequado.

### 8.2 `allow_failure`

```yaml
analise_opcional:
  stage: test
  script:
    - echo "Executando análise"
    - exit 1
  allow_failure: true
```

`exit 1` provoca uma falha proposital, mas `allow_failure: true` permite que o pipeline prossiga.

---

## 9. Laboratório prático

Uma forma simples de começar é utilizar o **GitLab.com**, sem instalar um servidor GitLab completo no Ubuntu.

- Site: https://gitlab.com/
- A plataforma possui modalidade gratuita.
- A disponibilidade de Runners compartilhados e os limites de minutos dependem do plano, da configuração do projeto e das cotas aplicáveis.

### Preparação

1. Cria uma conta no GitLab.com.
2. Cria um projeto chamado `gitlab-cicd-laboratorio`.
3. Clona o repositório no Ubuntu.
4. Cria `.gitlab-ci.yml` na raiz.
5. Faz commit e push.

```bash
git clone URL_DO_REPOSITORIO
cd gitlab-cicd-laboratorio
```

Substitui `URL_DO_REPOSITORIO` pelo endereço real do projeto.

### Exercício 1 — Primeiro pipeline

Cria `.gitlab-ci.yml` com:

```yaml
stages:
  - build
  - test
  - deploy

compilar:
  stage: build
  script:
    - echo "Iniciando compilação"
    - mkdir -p bin
    - echo "Aplicação compilada" > bin/app.txt

teste_unitario:
  stage: test
  script:
    - echo "Executando teste unitário"
    - test -f bin/app.txt

teste_integracao:
  stage: test
  script:
    - echo "Executando teste de integração"
    - sleep 5
    - echo "Integração OK"

publicar:
  stage: deploy
  script:
    - echo "Simulando publicação"
```

Faz commit e push:

```bash
git add .gitlab-ci.yml
git commit -m "Adiciona primeiro pipeline CI/CD"
git push
```

**O que observar:**

- O GitLab detectará automaticamente o arquivo.
- Um pipeline será criado.
- `compilar` será executado primeiro.
- Os dois testes poderão executar em paralelo.
- `publicar` aguardará a conclusão dos testes.

Na interface gráfica, procura **Build → Pipelines** para acompanhar a execução. A localização dos menus pode variar conforme a versão da interface.

### Exercício 2 — Provocar uma falha

Altera o job de teste unitário:

```yaml
teste_unitario:
  stage: test
  script:
    - echo "Executando teste"
    - exit 1
```

Faz outro commit e push.

**Resultado esperado:**

- O job de teste ficará vermelho.
- O pipeline será marcado como falho.
- O estágio `deploy` não será executado, pois a falha não foi tolerada.

Agora experimenta adicionar:

```yaml
allow_failure: true
```

O pipeline poderá continuar, apesar da falha do teste.

### Exercício 3 — Experimentar artifacts

Acrescenta ao job de compilação:

```yaml
artifacts:
  paths:
    - bin/
  expire_in: 1 week
```

No job de teste, utiliza:

```bash
cat bin/app.txt
```

O arquivo gerado pelo job anterior poderá ser recebido e lido pelo job seguinte por meio do artifact.

### Exercício 4 — Experimentar needs

Cria um pipeline com dois jobs no estágio `build`:

```yaml
stages:
  - build
  - test

build_lento:
  stage: build
  script:
    - echo "Início"
    - sleep 30
    - echo "Fim"

build_rapido:
  stage: build
  script:
    - echo "Compilação rápida"

teste_rapido:
  stage: test
  needs:
    - build_rapido
  script:
    - echo "Teste iniciado"
```

`teste_rapido` poderá começar assim que `build_rapido` terminar, sem aguardar os 30 segundos de `build_lento`.

> Os exercícios são simulações inofensivas. Não há publicação real em produção.

## 10. Runners próprios

O GitLab.com coordena o pipeline, mas precisa de um Runner disponível para executar os jobs.

Se o pipeline ficar parado em `pending`, verifica em **Settings → CI/CD → Runners** se há um Runner habilitado para o projeto.

Se não houver Runner compartilhado disponível, existe a possibilidade de instalar o GitLab Runner no próprio Ubuntu.

Para laboratório:

- **Shell:** executa os comandos diretamente no Ubuntu.
- **Docker:** executa os jobs em contêineres, proporcionando ambientes isolados.

A instalação de um Runner próprio pode ficar para uma segunda etapa, depois de experimentar o funcionamento básico dos pipelines no GitLab.com.

---

## 11. Resumo para revisão

| Assunto | O que lembrar |
|---|---|
| Manifesto | `.gitlab-ci.yml`, na raiz do repositório |
| YAML | Sensível a maiúsculas/minúsculas; indentação por espaços |
| `default` | Configurações globais herdadas pelos jobs |
| `include` | Importação de outros arquivos de configuração |
| Stages | Execução sequencial |
| Jobs | Podem executar em paralelo |
| Stage omitido | Padrão `test` |
| Stages omitidos | `build`, `test`, `deploy` |
| `needs` | Dependências diretas e DAG |
| Runner | Executa os comandos dos jobs |
| `tags` | Seleciona Runners |
| `artifacts` | Transporta resultados de execução |
| `cache` | Reaproveita arquivos para acelerar execuções |
| `rules` | Controla quando um job é incluído |
| `allow_failure` | Permite falha sem interromper o pipeline |

### Pegadinhas importantes

- Stages são sequenciais; jobs de um mesmo stage podem executar em paralelo.
- O GitLab coordena o pipeline, mas quem executa os comandos é o Runner.
- `artifacts` e `cache` não têm a mesma finalidade.
- `needs` permite declarar dependências específicas e construir um DAG.
- `rules` controla a inclusão de jobs no pipeline.
- `tags` seleciona Runners; não são tags de versões do Git.
- `allow_failure` permite que o pipeline prossiga mesmo quando determinado job falha.

## 12. Roteiro sugerido

Uma sequência recomendada para aprender gradualmente:

1. **Pipeline básico:** criar projeto, `.gitlab-ci.yml`, stages e jobs.
2. **Falhas e condições:** experimentar `exit 1`, `allow_failure`, `rules` e variáveis.
3. **Arquivos:** trabalhar com `artifacts`, `cache` e transferência entre jobs.
4. **Execução avançada:** estudar `needs`, DAG, paralelismo e Runners.
5. **Runner próprio:** instalar GitLab Runner no Ubuntu e experimentar Shell e Docker.

---

## Referências

- [GitLab — Documentação oficial de CI/CD](https://docs.gitlab.com/ci/)
- [GitLab — `.gitlab-ci.yml` reference](https://docs.gitlab.com/ci/yaml/)
- [GitLab — GitLab Runner](https://docs.gitlab.com/runner/)
- [GitLab.com](https://gitlab.com/)
