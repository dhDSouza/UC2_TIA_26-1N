# Trabalho em Duplas — CSI: Operação Aurora

*Análise de Dados e Investigação Forense Digital com Python e Pandas*

## 1. Contextualização

**CLASSIFICAÇÃO: CONFIDENCIAL**

**Dossiê:** AUR-2026-001  
**Data do incidente:** 28/11/2026  
**Local:** Instituto de Pesquisas Aurora  
**Status:** Investigação em andamento

Na noite de 28 de novembro de 2026, o Instituto de Pesquisas Aurora sofreu um grave incidente de segurança.

Um arquivo confidencial, contendo informações sobre um projeto experimental de inteligência artificial, foi copiado indevidamente de um dos servidores da instituição.

O sistema de monitoramento identificou a operação, porém parte das informações de segurança estava incompleta.

Seis funcionários estão sendo investigados. Todos possuem registros de acesso às dependências da instituição.

A equipe de segurança conseguiu recuperar um arquivo CSV contendo os registros de acesso dos últimos dias.

Vocês foram contratados como analistas forenses digitais e deverão utilizar Python e Pandas para investigar os registros, identificar comportamentos suspeitos e apresentar uma conclusão fundamentada em evidências.

**Não basta apontar um suspeito. Vocês precisam demonstrar, através dos dados, por que chegaram a essa conclusão.**

## 2. Objetivos

- Importar e interpretar conjuntos de dados.
- Identificar e tratar informações ausentes.
- Filtrar registros utilizando múltiplas condições.
- Agrupar e ordenar informações.
- Calcular indicadores relevantes para uma investigação.
- Identificar padrões de comportamento.
- Elaborar conclusões fundamentadas em dados.
- Exportar evidências para novos arquivos CSV.

## 3. Organização do trabalho

- Modalidade: duplas.
- Linguagem: Python.
- Biblioteca: Pandas.
- Tempo sugerido: 3 horas.
- Ambiente: VS Code ou Google Colab.

## 4. Suspeitos

| Suspeito | Cargo | Credencial |
|---|---|---|
| Ana Ribeiro | Coordenadora de pesquisas | A01 |
| Bruno Costa | Analista administrativo | B02 |
| Carla Mendes | Pesquisadora | C03 |
| Diego Lima | Administrador de sistemas | D04 |
| Elisa Rocha | Engenheira de software | E05 |
| Felipe Alves | Técnico de infraestrutura | F06 |

Nenhum dos suspeitos poderá ser considerado culpado sem evidências suficientes.

## 5. Base de dados

A equipe de segurança disponibilizou o arquivo `caso_aurora.csv`.

Cada linha representa um evento registrado pelo sistema de controle de acesso da instituição.

| Coluna | Descrição |
|---|---|
| `registro_id` | Identificador do registro |
| `data` | Data do acontecimento |
| `hora` | Horário do acontecimento |
| `pessoa` | Pessoa associada à credencial utilizada |
| `credencial` | Identificação da credencial |
| `local` | Dependência da instituição |
| `evento` | Tipo de evento registrado |
| `terminal` | Terminal associado ao registro |

Os possíveis eventos são:

- Entrada autorizada.
- Acesso negado.
- Saída.

## 6. Etapa 01 — Recuperação dos registros

Antes de iniciar a investigação, a equipe deverá conhecer a base de dados disponibilizada.

Desenvolvam um programa que:

1. Importe o arquivo CSV.
2. Apresente os dez primeiros registros.
3. Informe a quantidade de registros e colunas.
4. Apresente os nomes das colunas.
5. Identifique quantas pessoas diferentes aparecem nos registros.
6. Identifique quantos locais diferentes foram monitorados.

## 7. Etapa 02 — Evidências comprometidas

O departamento de segurança informou que alguns registros foram recuperados parcialmente.

A equipe deverá:

1. Identificar a quantidade de valores ausentes em cada coluna.
2. Exibir os registros que possuem informações ausentes na coluna `terminal`.
3. Substituir esses valores pelo texto `Não identificado`.
4. Verificar se ainda existem informações ausentes.
5. Exportar os dados tratados para `registros_tratados.csv`.

**Questão investigativa:** Por que simplesmente excluir os registros incompletos poderia prejudicar a investigação?

## 8. Etapa 03 — Perfil dos suspeitos

A equipe deverá analisar o comportamento dos funcionários durante o período registrado.

Desenvolvam análises capazes de responder:

1. Qual funcionário possui a maior quantidade de registros?
2. Quantos eventos estão associados a cada funcionário?
3. Qual funcionário possui a maior quantidade de acessos negados?
4. Quantas entradas autorizadas cada funcionário possui?
5. Qual funcionário possui a maior quantidade de entradas autorizadas na sala de servidores?
6. Qual dependência da instituição possui a maior quantidade de eventos registrados?
7. Qual é a distribuição de acessos negados por local?

Os resultados dos agrupamentos deverão ser apresentados, sempre que adequado, em ordem decrescente.

**Atenção:** possuir muitos acessos negados não significa necessariamente ser responsável pelo crime.

## 9. Etapa 04 — Atividades fora do expediente

O expediente normal da instituição ocorre entre 08h00 e 20h00.

A equipe deverá investigar os eventos registrados após o encerramento do expediente.

1. Identifiquem todos os registros realizados após as 20h00.
2. Apresentem quais funcionários estiveram associados a esses eventos.
3. Identifiquem quantos registros fora do expediente cada funcionário possui.
4. Filtrem somente as entradas autorizadas fora do expediente.
5. Identifiquem quais funcionários conseguiram acessar a sala de servidores nesse período.
6. Exportem todos os registros fora do expediente para `atividades_noturnas.csv`.

## 10. Etapa 05 — Reconstrução do crime

Durante a investigação, novas informações foram disponibilizadas pela equipe de perícia digital.

**Evidência A — Horário**

O arquivo confidencial foi copiado entre 21h10 e 21h25, incluindo esses horários, no dia 28/11/2026.

**Evidência B — Localização**

A operação foi realizada dentro da sala de servidores.

**Evidência C — Controle de acesso**

Segundo a perícia, a credencial associada à operação registrou uma entrada autorizada na sala de servidores durante o intervalo informado na Evidência A.

**Evidência D — Terminal**

A operação está associada ao Terminal 03.

A partir dessas informações, a dupla deverá:

1. Filtrar os registros do dia do incidente.
2. Identificar os eventos ocorridos dentro do intervalo informado.
3. Selecionar apenas os registros da sala de servidores.
4. Identificar as entradas autorizadas que atendem às condições anteriores.
5. Cruzar os resultados com a informação do terminal.
6. Identificar a pessoa associada à credencial suspeita.
7. Recuperar todos os registros dessa pessoa durante o dia do incidente.
8. Ordenar os registros cronologicamente para reconstruir suas atividades.
9. Exportar os registros que atendem às quatro evidências para `evidencias_crime.csv`.

**Importante:** O principal suspeito deverá atender simultaneamente a todas as condições apresentadas pelas evidências.

## 11. Etapa 06 — Sistema de investigação

Organizem as funcionalidades desenvolvidas em um programa interativo executado pelo terminal.

O programa deverá possuir um menu semelhante ao seguinte:

```text
======================================
       CSI - OPERACAO AURORA
      SISTEMA DE INVESTIGACAO
======================================

[1] Consultar registros
[2] Verificar dados ausentes
[3] Analisar perfil dos suspeitos
[4] Investigar atividades noturnas
[5] Reconstruir o crime
[6] Exportar evidencias
[0] Encerrar investigacao

Selecione uma opcao:
```

O usuário deverá conseguir utilizar o sistema várias vezes sem precisar reiniciar o programa.

Utilizem os conhecimentos de Python adquiridos nas aulas anteriores, como:

- Variáveis.
- Estruturas condicionais.
- Estruturas de repetição.
- Funções.
- Entrada e saída de dados.

## 12. Etapa 07 — Relatório final da investigação

A dupla deverá elaborar um pequeno relatório contendo:

**Identificação do principal suspeito**

Qual pessoa está associada à credencial identificada pelas evidências?

**Reconstrução dos acontecimentos**

Quais atividades essa pessoa realizou durante o dia do incidente? Em quais horários?

**Evidências encontradas**

Quais registros sustentam a conclusão da equipe?

**Eliminação dos demais suspeitos**

Por que os demais funcionários não atendem simultaneamente às condições fornecidas pela perícia?

**Confiabilidade dos dados**

Existem informações ausentes ou outras limitações que poderiam prejudicar uma conclusão definitiva?

**Parecer final**

Com base nos registros analisados, apresentem uma conclusão sobre o incidente.

Lembrem-se: identificar uma credencial suspeita não comprova necessariamente quem estava utilizando essa credencial.

## 13. Desafio bônus — Consulta personalizada

Implemente uma funcionalidade adicional no menu que permita ao investigador digitar o nome de um suspeito.

O sistema deverá apresentar:

- Todos os registros associados ao suspeito.
- Quantidade total de eventos.
- Quantidade de entradas autorizadas.
- Quantidade de acessos negados.
- Quantidade de saídas.
- Registros fora do expediente.
- Locais acessados.

O sistema também deverá informar caso o suspeito pesquisado não esteja presente na base de dados.

## 14. Entregáveis

A dupla deverá entregar os seguintes arquivos:

```text
operacao_aurora/
    investigacao.py
    caso_aurora.csv
    registros_tratados.csv
    atividades_noturnas.csv
    evidencias_crime.csv
    relatorio_investigacao.md
```

## 15. Critérios de avaliação

| Critério | Peso |
|---|---:|
| Importação e exploração dos dados | 10% |
| Tratamento dos dados ausentes | 10% |
| Agrupamentos e indicadores | 20% |
| Filtragem e cruzamento das evidências | 25% |
| Funcionamento do sistema interativo | 15% |
| Exportação dos arquivos CSV | 10% |
| Relatório e argumentação | 10% |
| **Total** | **100%** |

Ambos os integrantes deverão compreender o código desenvolvido e ser capazes de explicar as decisões tomadas durante a investigação.

---

*Dados não mentem, mas uma interpretação equivocada pode condenar um inocente.*

**Boa sorte, investigadores!**
