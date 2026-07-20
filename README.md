# Data Governance Platform — MBA em Engenharia de Dados | FIAP

**Disciplina:** Data Governance Platform<br>
**Professor:** Cristian Mota<br>
**Instituição:** FIAP<br>

## Autores

Alef Anderson Fernandes <br>
Tatiane Santana da Silva <br>
Caio Ruiz de Souza <br>
Geovanna dos Santos Medeiros <br>
Luiz Francisco Feltrim Junior <br>
Victor Hugo dos Santos Carvalho <br>

---

## Visão Geral

Este repositório contém o trabalho final da disciplina de Data Governance do MBA em Engenharia de Dados da FIAP. O projeto consiste em um plano completo de implementação de Governança de Dados para uma instituição financeira de grande porte, contemplando diagnóstico de maturidade, estratégia, qualidade de dados, roadmap de execução, estrutura de papéis e responsabilidades, gestão de mudança e métricas de acompanhamento.

O contexto central do trabalho é o desafio enfrentado por bancos de grande porte no que diz respeito à fragmentação de dados cadastrais de clientes. A ausência de uma fonte única e confiável gera redundância, retrabalho operacional e insatisfação do cliente — problemas que este plano de governança se propõe a endereçar de forma estruturada.

---

## Sumário

1. [Background e Maturity Level Assessment](#1-background-e-maturity-level-assessment)
2. [Estratégia e Escopo](#2-estratégia-e-escopo)
3. [Qualidade de Dados](#3-qualidade-de-dados)
4. [Roadmap](#4-roadmap)
5. [Papéis e Responsabilidades](#5-papéis-e-responsabilidades)
6. [Change Management](#6-change-management)
7. [Métricas](#7-métricas)

---

## 1. Background e Maturity Level Assessment

### Contexto do Problema

A quantidade de dados que transitam dentro de uma instituição financeira de grande porte é imensa. Dados Mestres — como nome, RG, CPF/CNPJ, número de conta e agência — são alguns dos principais instrumentos para o funcionamento da organização. Como esses dados são solicitados ao cliente por diversas estruturas internas, o funcionamento da instituição produz dados em redundância.

O principal ponto de dor identificado é a necessidade de o cliente refornecer as mesmas informações a mais de uma estrutura da organização. A ausência de governança e de centralização desses dados acarreta em:

- Retrabalho para as equipes operacionais
- Falta de aproveitamento dos dados disponíveis
- Insatisfação do cliente na jornada de relacionamento
- Dados duplicados distribuídos ao longo de toda a instituição

### Maturity Level Assessment

Como ponto de partida, realizamos um exercício de Maturity Level Assessment para mensurar a maturidade atual da organização em relação aos dados. A avaliação cobriu cinco dimensões, todas atingindo a média de **3,0**, com meta (roofshot) de alcançar **4,0** em cada uma delas:

| Dimensão | Maturidade Atual | Meta |
|---|---|---|
| Estratégia (Strategy) | 3,0 | 4,0 |
| Pessoas (People) | 3,0 | 4,0 |
| Processos (Processes) | 3,0 | 4,0 |
| Dados (Data) | 3,0 | 4,0 |
| Tecnologia (Technology) | 3,0 | 4,0 |

O diagnóstico evidenciou que a instituição possui bases estabelecidas em todas as dimensões, mas carece de padronização, centralização e cultura de dados para atingir o nível de excelência operacional desejado.

---

## 2. Estratégia e Escopo

### Abordagem: Single Source of Truth (SSOT)

Com base no levantamento de maturidade, o plano estratégico foi desenvolvido com foco na abordagem **Single Source of Truth (SSOT)** — prática que centraliza os dados em um único canal, atualizado em tempo real, disponível para consumo por toda a organização.

Com essa abordagem, busca-se:

- Promover uma cultura organizacional compartilhada e integrada
- Assegurar os princípios de segurança, integridade, disponibilidade, interoperabilidade, responsabilidade e conformidade
- Eliminar o retrabalho das equipes e os transtornos ao cliente
- Tornar mais eficiente o processamento e o armazenamento dos dados por meio da redução de volumes redundantes

### Metricas de Sucesso

- Reducao de duplicidade de cadastros na organizacao
- Dados atualizados em tempo real
- Indice de completude dos dados mestres
- Satisfacao do cliente (NPS)
- Conformidade regulatoria (sem incidentes de dados pessoais duplicados ou inconsistentes)

### Plano Estrategico por Horizonte de Tempo

**Quick Wins (0–3 meses)**
- Rastrear as fontes e sistemas atuais que armazenam dados mestres
- Discovery de solucao para centralizacao dos dados
- Definir papeis iniciais de Data Steward e Data Owner

**Curto Prazo (3–6 meses)**
- Implementar um processo padronizado de solicitacao e atualizacao de dados mestres
- Criar um repositorio central de dados mestres (hub MDM ou base intermediaria)
- Desenvolver dashboards de qualidade dos dados com indicadores de duplicidade, completude e atualizacao
- Promover workshops e treinamentos corporativos sobre governanca de dados

**Medio Prazo (6–12 meses)**
- Integrar os principais sistemas da instituicao ao hub de dados mestres
- Automatizar a validacao de dados com regras de negocio e APIs de consulta
- Estabelecer comites de governanca de dados com representantes das areas criticas (TI, negocios, risco, juridico)

**Longo Prazo (12–24 meses)**
- Ser referencia no mercado em governanca de dados (processos consolidados e otimizados)
- Incorporar inteligencia analitica sobre dados mestres
- Garantir sustentabilidade e melhoria continua dos processos de governanca

### Escopo por Dimensão

| Dimensão | Detalhamento |
|---|---|
| **Processos** | Solicitacao de criacao/atualizacao via portal interno; validacao automatica de duplicidade; revisao por Data Steward e aprovacao por Data Owner; publicacao no repositorio central MDM; distribuicao automatica aos sistemas dependentes (CRM, ERP, core bancario) |
| **Pessoas** | Estrutura composta por CDO, Data Owner, Data Steward, Data Custodian (TI) e Data Consumers; capacitacao de analistas e gestores alinhada ao PDI |
| **Tecnologia** | Hub MDM (plataforma central); ferramenta de Data Quality; integracoes via API/ETL com sistemas legados; dashboards BI; Catalogo de Dados para rastreabilidade e documentacao |

---

## 3. Qualidade de Dados

### Escopo dos Dados

O escopo abrange os dados do dominio de **Clientes Pessoa Fisica (PF)** e **Clientes Pessoa Juridica (PJ)** — o conjunto de dados que identifica, caracteriza e gerencia os individuos que mantem relacionamento com o banco em qualquer canal ou produto. Esses dados apresentam alto volume de duplicidades, originadas por multiplas fontes de entrada e consumidas por diversas operacoes.

O sistema mestre (Single Source of Truth) do dominio sera o **Atlan (Hub MDM)**, concentrando o dado consolidado com integracao automatica com os demais sistemas core do ecossistema bancario.

### Ferramentas de Data Quality

- **Atlan DQM (Data Quality Management):** definicao e aplicacao de regras de qualidade, monitoramento continuo de conformidade com as metricas estabelecidas
- **Power BI (Microsoft):** dashboard de visualizacao do monitoramento, transformando os resultados das verificacoes em insights claros e acionaveis

### Dimensoes de Qualidade

| Dimensão | Descrição | Indicador |
|---|---|---|
| **Completeness** | Verificar se campos obrigatorios foram preenchidos | % de registros com todos os campos essenciais preenchidos |
| **Consistency** | Garantir coerencia entre sistemas e relacionamento entre atributos | % de registros sem divergencias entre sistemas ou dominios de negocio |
| **Accuracy** | Validar dados de fontes externas (ex.: Receita Federal, Serpro) | % de registros validados com fontes externas confiaveis |
| **Uniqueness** | Prevenir registros duplicados de clientes | % de duplicatas detectadas / indice de duplicidade |
| **Timeliness** | Atualizacao dos dados em tempo real | Data da ultima atualizacao |

### Atributos Principais — Cliente PF

| Categoria | Atributo | Descrição |
|---|---|---|
| Identificacao | `cpf`, `nome_completo`, `data_nascimento`, `nome_mae` | Dados de identificacao civil |
| Documento | `tipo_documento`, `numero_documento`, `orgao_emissor` | Documento de identificacao |
| Contato | `email`, `telefone_celular`, `telefone_residencial` | Meios de contato |
| Endereco | `logradouro`, `numero`, `bairro`, `cidade`, `uf`, `cep` | Endereco principal |
| Status | `situacao_cadastral`, `data_atualizacao_cadastro` | Controle cadastral |
| Relacionamento | `id_cliente_mestre`, `id_conta`, `id_agencia_origem` | Identificadores internos |
| Metadados | `fonte_dado`, `data_atualizacao`, `data_criacao` | Rastreabilidade operacional |

### Atributos Principais — Cliente PJ

| Categoria | Atributo | Descrição |
|---|---|---|
| Identificacao | `cnpj`, `razao_social`, `nome_fantasia`, `natureza_juridica`, `porte_empresa` | Dados de identificacao juridica |
| Contato | `email`, `telefone_comercial` | Meios de contato |
| Endereco | `logradouro`, `numero`, `bairro`, `cidade`, `uf`, `cep` | Endereco principal |
| Status | `situacao_cadastral`, `data_atualizacao_cadastro` | Controle cadastral |
| Relacionamento | `id_cliente_mestre`, `segmento_cliente`, `gerente_conta` | Identificadores internos |
| Metadados | `fonte_dado`, `data_atualizacao`, `data_criacao` | Rastreabilidade operacional |

### Standards e Naming Conventions

**Formatos de dados padronizados:**

| Objeto | Formato |
|---|---|
| Data/Hora | `yyyy-MM-dd HH:mm:ss` (ISO 8601) |
| ID Cliente Mestre | Chave composta (CPF + Nome + Data de Nascimento) |
| Genero | `M`, `F`, `O` (Outros), `N` (Nao informado) |
| Nome do Cliente | Nome completo sem abreviacoes |
| CPF | 11 digitos, sem pontos e tracoes |
| CNPJ | 14 digitos, sem pontos e tracoes |
| UF | 2 letras maiusculas (ex.: `SP`, `RJ`) |
| CEP | 8 digitos, sem traco |
| Booleanos | `0` ou `1` |
| Controle | Sempre incluir `data_criacao`, `data_atualizacao` e `fonte_dado` |

**Convencoes de nomenclatura:**

| Objeto | Padrão | Exemplo |
|---|---|---|
| Tabelas | Prefixo do dominio + entidade no singular | `mdm_cliente_pf` |
| Colunas | `snake_case`, sem acento, descritivo | `nome_mae`, `data_nascimento` |
| Chave Primaria | `"id_"` + entidade | `id_cliente_pf` |
| Chave Estrangeira | Mesmo nome da chave de referencia | `id_agencia_origem` |
| Views | `"vw_"` + finalidade | `vw_clientes_ativos` |

---

## 4. Roadmap

| Fase | Período | Objetivo Principal | Entregas-Chave |
|---|---|---|---|
| **1. Quick Wins** | 0–3 meses | Identificar fontes e papeis | Aprovar estrategia de Governanca e SSOT; definir funcoes de CDO, Data Owner e Data Steward; rastrear fontes e sistemas que armazenam dados mestres; realizar o Discovery da solucao para centralizacao (Hub MDM) |
| **2. Curto Prazo** | 3–6 meses | Padronizar e centralizar dados | Criar o repositorio central de dados mestres (Hub MDM); implementar processo padronizado de solicitacao e atualizacao; desenvolver dashboards de qualidade (duplicidade, completude, atualizacao); realizar workshops e treinamentos |
| **3. Medio Prazo** | 6–12 meses | Integrar e automatizar | Integrar os principais sistemas ao Hub MDM; automatizar validacao de dados com regras de negocio e APIs; estabelecer comites de governanca com representantes de TI, negocios, risco e juridico |
| **4. Longo Prazo** | 12–24 meses | Consolidar e evoluir | Incorporar inteligencia analitica sobre dados mestres; garantir sustentabilidade e melhoria continua; tornar-se referencia de mercado em governanca de dados |

---

## 5. Papéis e Responsabilidades

### Estrutura Organizacional

| Papel | Recursos (FTE) | Responsabilidade |
|---|---|---|
| **Chief Data Officer (CDO)** | 1 | Responsavel por manter o time direcionado as estrategias da instituicao que dependem do uso de dados |
| **Estrutura de Negocios** | 1 | Representado por um diretor que garante a comunicacao entre os times de negocios e dados, mantendo metricas e produtos alinhados a estrategia |
| **Business Team (Data Consumers)** | 5–10 | Representado por um gerente que traduz as demandas dos consumidores de dados para a diretoria e garante alinhamento estrategico |
| **Estrutura Central de MDM** | 1 | Diretor que garante o alinhamento a estrategia de dados e traduz para a execucao tecnica e governamental |
| **Data Owner** | 1 | Responsavel final por garantir a qualidade e integridade dos dados mestres |
| **Data Steward** | 1 | Responsavel por garantir que os processos de criacao e manutencao dos dados mestres sigam as regras definidas |
| **Data Team** | 5–10 | Engenheiros de Dados, Analistas de Qualidade e Data Custodian (TI) que colocam em pratica a estrategia |
| **Partners** | 5–10 | Comite de Governanca de Dados; criam politicas e padroes para gestao de dados mestres; formado por representantes de negocios, TI, risco e compliance |

### Matriz RASCI

A tabela abaixo apresenta a distribuicao de responsabilidades por atividade, utilizando o framework **RASCI**:

- **R — Responsible:** quem executa a atividade
- **A — Accountable:** quem responde pelo resultado (autoridade de decisao)
- **S — Support:** quem apoia a execucao
- **C — Consulted:** quem e consultado (oferece insumos e validacoes)
- **I — Informed:** quem e informado (acompanha o progresso)

| Atividade | CDO | Data Owner | Data Steward | Data Custodian (TI) | Partners | Data Consumers |
|---|---|---|---|---|---|---|
| Rastrear fontes e sistemas que armazenam dados mestres | I | A | R | S | C | I |
| Discovery de solucao para centralizacao dos dados (hub MDM) | C | A | S | R | S | I |
| Definir papeis iniciais de Data Steward e Data Owner | A/R | C | I | I | S | I |
| Implementar processo padronizado de solicitacao e atualizacao | I | A | R | S | C | I |
| Criar repositorio central de dados mestres (hub MDM) | I | C | S | R | A | I |
| Desenvolver dashboards de qualidade dos dados | I | A | R | S | C | I |
| Promover workshops/treinamentos sobre governanca de dados | A/R | S | S | I | S | I |
| Integrar os principais sistemas ao hub de dados mestres | I | A | S | R | C | I |
| Automatizar validacao de dados com regras de negocio e APIs | I | A | S | R | C | I |
| Estabelecer comites de governanca de dados | A/R | C | I | I | S | I |
| Incorporar inteligencia analitica sobre dados mestres | A | S | S | R | C | I |
| Garantir sustentabilidade e melhoria continua da governanca | A/R | S | R | S | C | I |

---

## 6. Change Management

### Publico-Alvo

O plano de gestao da mudanca e voltado para os colaboradores diretamente envolvidos na Governanca de Dados: CDO, Data Owners, Data Stewards, equipes de Tecnologia e Negocios. O foco e atingir os times que criam, consomem ou validam dados criticos da instituicao.

### Abordagem: Super Usuarios

A estrategia de adocao esta estruturada com base no conceito de **Super Usuarios**, nomeados em cada diretoria para atuar como multiplicadores do novo modelo. Eles serao responsaveis por:

- Apoiar o time na adocao das novas praticas
- Servir como ponto de contato local para duvidas e suporte
- Sustentar o engajamento por meio de treinamentos praticos e sessoes de acompanhamento semanais

### Conteudo dos Treinamentos

- Conceitos e principios de Governanca de Dados
- Estrutura de papeis e responsabilidades (CDO, Steward, Owner, Custodian)
- Boas praticas de qualidade e padronizacao de dados
- Uso do hub MDM e ferramentas de Data Quality
- Beneficios da abordagem Single Source of Truth (SSOT) para a instituicao

### Meios de Comunicacao e Treinamento

- Workshops presenciais e online
- Materiais de apoio e guias rapidos na intranet corporativa
- Comunicacoes periodicas via e-mail e newsletters internas
- Dashboard no Power BI para monitoramento da adesao e participacao dos times

### Calendario de Implantacao

| Periodo | Acao |
|---|---|
| Semanas 1–2 | Comunicacao inicial sobre o programa e sensibilizacao |
| Semanas 3–4 | Realizacao dos treinamentos com Super Usuarios e lideres das areas |
| Semanas 5–6 | Suporte ativo e acompanhamento da aplicacao das praticas |
| A partir da Semana 7 | Reforco continuo e acompanhamento dos indicadores de adocao |

---

## 7. Métricas

| Categoria | Acao Estrategica | Descricao / Entregavel | Metrica de Sucesso | Prazo |
|---|---|---|---|---|
| **Estrategia e Escopo** | Definir estrategia de Governanca e SSOT | Centralizar dados em uma fonte unica e confivel | Estrategia aprovada e comunicada | Quick Wins |
| **Estrategia e Escopo** | Definir funcoes (CDO, Owner, Steward, Custodian, Consumers) | Formalizar papeis e responsabilidades | Estrutura e papeis definidos | Quick Wins |
| **Estrategia e Escopo** | Selecionar solucao para centralizacao (hub MDM) | Escolher tecnologia para consolidar dados mestres em tempo real | Solucao validada | Quick Wins |
| **Processos e Padroes** | Padronizar solicitacao e atualizacao de dados | Criar fluxos unicos para evitar redundancia | Reducao de retrabalho e erros | Curto Prazo |
| **Processos e Padroes** | Criar repositorio central (hub MDM) | Consolidar dados mestres em uma base unica | Centralizacao concluida | Curto Prazo |
| **Processos e Padroes** | Desenvolver dashboards de qualidade | Monitorar duplicidade, completude e atualizacao | Duplicidades < 5%, completude > 95% | Curto Prazo |
| **Processos e Padroes** | Realizar workshops e treinamentos | Promover cultura de governanca e boas praticas | Participacao > 80%, maturidade ampliada | Curto Prazo |
| **Integracao e Automacao** | Integrar sistemas ao hub MDM | Garantir interoperabilidade entre sistemas legados e novos | % de sistemas integrados | Medio Prazo |
| **Integracao e Automacao** | Automatizar validacao de dados | Implementar regras e APIs para validacao automatica | Reducao de erros manuais | Medio Prazo |
| **Integracao e Automacao** | Criar comite de governanca | Reunir areas criticas (TI, Negocios, Risco, Juridico) | Comite ativo e planos de acao em andamento | Medio Prazo |
| **Sustentabilidade e Melhoria Continua** | Aplicar inteligencia analitica | Usar dados mestres para gerar insights e otimizar decisoes | Modelos analiticos implementados | Longo Prazo |
| **Sustentabilidade e Melhoria Continua** | Melhorar continuamente processos de governanca | Ajustar politicas e fluxos periodicamente | Reducao de nao conformidades | Longo Prazo |
| **Sustentabilidade e Melhoria Continua** | Consolidar cultura de governanca | Tornar-se referencia interna e externa em gestao de dados | Reconhecimento organizacional | Longo Prazo |
| **Indicadores e Resultados** | Medir impacto do programa | Acompanhar KPIs de duplicidade, NPS e qualidade de dados | Duplicidades < 5%, NPS > 75 | Permanente |
| **Indicadores e Resultados** | Garantir conformidade regulatoria | Assegurar aderencia a LGPD e politicas de seguranca | Zero incidentes de compliance | Permanente |

---

## Stack Tecnologica

| Componente | Tecnologia |
|---|---|
| Hub MDM (Single Source of Truth) | Atlan |
| Data Quality Management | Atlan DQM |
| Visualizacao e Monitoramento | Power BI (Microsoft) |
| Integracao com sistemas legados | APIs REST / ETL |
| Catalogo de Dados | Atlan Data Catalog |
| Sistemas consumidores | CRM, ERP, Core Bancario |

---

## Considerações Finais

O plano de implementacao de Governanca de Dados apresentado neste trabalho e construido sobre um diagnótico real de um problema recorrente em instituições financeiras de grande porte: a fragmentação de dados cadastrais e a ausencia de uma fonte de verdade única. A abordagem proposta — centrada em MDM, SSOT e uma estrutura clara de papéis — visa transformar a maturidade organizacional de 3,0 para 4,0 em todas as dimensões avaliadas, entregando qualidade de dados mensurável, conformidade regulatória e maior satisfação do cliente ao longo de um horizonte de 24 meses.
