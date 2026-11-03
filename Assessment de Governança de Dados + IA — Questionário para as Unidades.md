# Assessment de Governança de Dados + IA — Questionário para as Unidades

Oct 27, 2026 · @Gabriella Adorno

Questionário para medir o nível de cada unidade antes de iniciar a frente de Governança de Dados + IA: 49 perguntas nos 11 pilares DAMA, um diagnóstico regulatório por país e um bloco de barreiras. A coluna Perfil indica quem deve responder; 32 das 49 perguntas dos pilares pedem conhecimento técnico.

## Como responder

Toda resposta positiva precisa de evidência. Sem evidência, a prática conta no máximo como nível 2 (Inicial).

- **Situação:** para cada pergunta, marque Realizado, Em execução, Planejado ou Não previsto (escala usada por Bassi, 2025).
- **Evidência:** anexe ou indique o documento, lista, ata ou tela que comprova a resposta.
- **Perfil:** indica quem deve responder. Quando a pergunta é Técnico, a unidade deve envolver Engenharia de Dados, Arquitetura, Segurança da Informação ou Ciência de Dados, e esse perfil deve estar na entrevista de validação.
- **\[IA\]:** perguntas que alimentam a nota de prontidão para IA.
- **(novo):** itens acrescentados a partir da dissertação de Bassi.

| Perfil | Quem responde |
| --- | --- |
| Técnico | Engenharia de Dados, Arquitetura, Segurança da Informação, Ciência de Dados |
| Negócio | Owners de dados e áreas usuárias |
| Técnico + Negócio | Resposta conjunta: o negócio define, a área técnica comprova |
| Jurídico / DPO | Jurídico, Compliance ou encarregado de dados |
| Gestão | Responsável pela unidade ou pela governança local |

Antes de enviar o questionário, faça um kick-off de 1h com cada unidade para alinhar conceitos como owner, dado crítico e classificação. Sem isso, as respostas dos países deixam de ser comparáveis.

## Bloco 0 — Perfil da unidade

Contexto para comparar as unidades; não entra na nota.

| Nº | Pergunta | Perfil |
| --- | --- | --- |
| 0.1 | País, segmento e órgãos reguladores que supervisionam a unidade | Gestão |
| 0.2 | Nº de colaboradores e tamanho do time de dados (engenharia, analytics, ciência de dados) | Gestão |
| 0.3 | Existe área ou pessoa responsável por governança? Com qual dedicação (% do tempo)? | Gestão |
| 0.4 | Estágio em governança: não iniciou, planejando, em implementação ou implementada. Há quanto tempo? (novo) | Gestão |
| 0.5 | Principais plataformas de dados (cloud, data lake, BI, catálogo) e nº aproximado de sistemas de origem | Técnico |
| 0.6 | Quantos casos de IA ou agentes estão em produção ou piloto (estimativa)? | Técnico + Negócio |

## Pilar 1 — Governança de Dados

O centro da roda: quem decide, com quais regras e como se cobra.

| Nº | Pergunta | Evidência esperada | Perfil |
| --- | --- | --- | --- |
| 1 | Existe política ou mandato de governança aprovado por sponsor executivo? | Documento aprovado | Gestão |
| 2 | Quem responde formalmente por governança na unidade, e com quanto tempo dedicado? | Nomeação ou organograma | Gestão |
| 3 | Existe comitê de decisão com cadência definida? Quando foi a última reunião? | Ata da última reunião | Gestão |
| 4 | Os dados críticos têm owner de negócio nomeado individualmente e steward técnico com substituto? | Lista ou RACI com nomes | Negócio |
| 5 | Existe critério escrito para definir dado crítico? Quantos são hoje? | Critério + lista de críticos | Negócio |
| 6 | Existem indicadores de governança acompanhados periodicamente? (novo) | Painel ou relatório | Gestão |
| 7 | Houve comunicação ou capacitação em governança no último ano? (novo) | Material, lista de presença | Gestão |
| 8 | **\[IA\]** Existe política de uso de IA e inventário de modelos e agentes (incluindo Copilot e terceiros), cada um com owner? | Política + inventário | Gestão |

## Pilar 2 — Arquitetura de Dados

| Nº | Pergunta | Evidência esperada | Perfil |
| --- | --- | --- | --- |
| 9 | Existe arquitetura de referência documentada (fontes, camadas, plataformas)? | Diagrama atualizado | Técnico |
| 10 | Existem padrões para novas soluções de dados, e alguém revisa se são seguidos? | Padrão + registro de revisão | Técnico |
| 11 | A unidade sabe onde existem silos e cópias paralelas dos mesmos dados? | Mapeamento dos silos | Técnico |
| 12 | **\[IA\]** Os modelos e agentes rodam em plataforma aprovada ou em soluções isoladas de cada área? | Inventário com a plataforma de cada um | Técnico |

## Pilar 3 — Modelagem e Design

| Nº | Pergunta | Evidência esperada | Perfil |
| --- | --- | --- | --- |
| 13 | Existem padrões de nomenclatura e modelagem documentados? | Guia de padrões | Técnico |
| 14 | Os modelos de dados das tabelas críticas estão documentados e atualizados? | Modelo publicado | Técnico |
| 15 | Existe revisão de modelagem antes de publicar uma nova tabela? | Checklist ou registro de revisão | Técnico |

## Pilar 4 — Armazenamento e Operações

| Nº | Pergunta | Evidência esperada | Perfil |
| --- | --- | --- | --- |
| 16 | Existe política de retenção e descarte de dados alinhada à regulação local? | Política aprovada | Jurídico / DPO |
| 17 | Existem backup e recuperação testados para os dados críticos? Qual foi o último teste? | Registro do teste | Técnico |
| 18 | Existe processo para depreciar tabelas sem uso (staging, temporárias, obsoletas)? | Processo + lista de depreciadas | Técnico |
| 19 | O volume armazenado e a taxa de crescimento são conhecidos? (novo) | Relatório de volume | Técnico |
| 20 | **\[IA\]** O custo de armazenamento e processamento, inclusive de IA, é acompanhado por área? | Relatório de custos | Técnico |

## Pilar 5 — Segurança de Dados

As perguntas de regulação saíram deste pilar e foram detalhadas no Bloco R; as respostas de lá servem de evidência aqui.

| Nº | Pergunta | Evidência esperada | Perfil |
| --- | --- | --- | --- |
| 21 | Existe critério de classificação de sensibilidade (público, interno, confidencial, pessoal sensível) validado com Jurídico/DPO? | Critério aprovado | Jurídico / DPO |
| 22 | Qual percentual dos dados críticos já está classificado? | Extração do catálogo | Técnico + Negócio |
| 23 | O acesso é concedido com base na classificação e revisado periodicamente? | Última revisão de acessos | Técnico |
| 24 | Incidentes de segurança ou vazamento de dados dos últimos 12 meses foram registrados e tratados? (novo) | Registro de incidentes | Técnico |
| 25 | **\[IA\]** Existe controle sobre quais dados sensíveis os agentes de IA podem acessar ou enviar a terceiros? | Regra de acesso dos agentes | Técnico |

## Pilar 6 — Integração e Interoperabilidade

| Nº | Pergunta | Evidência esperada | Perfil |
| --- | --- | --- | --- |
| 26 | As integrações entre sistemas estão mapeadas e documentadas? | Mapa de integrações | Técnico |
| 27 | Existem acordos formais de compartilhamento de dados entre áreas ou com terceiros? | Acordos ou contratos | Negócio |
| 28 | Mudanças em colunas ou regras passam por análise de impacto e comunicação prévia aos consumidores? | Registro de análise de impacto | Técnico |
| 29 | Planilhas ou extrações manuais ainda alimentam dados críticos? (novo) | Lista dos fluxos manuais | Técnico + Negócio |

## Pilar 7 — Documentos e Conteúdo

| Nº | Pergunta | Evidência esperada | Perfil |
| --- | --- | --- | --- |
| 30 | Existe gestão de documentos não estruturados (contratos, PDFs, e-mails) com classificação e retenção? | Política ou repositório oficial | Negócio |
| 31 | A unidade sabe onde estão os documentos com dados pessoais ou sigilosos? | Mapeamento dos repositórios | Técnico + Negócio |
| 32 | **\[IA\]** Que conteúdos alimentam os agentes de IA (bases de conhecimento, RAG), e quem aprova o que entra? | Lista de fontes + aprovador | Técnico |

## Pilar 8 — Dados Mestres e de Referência

| Nº | Pergunta | Evidência esperada | Perfil |
| --- | --- | --- | --- |
| 33 | Existe definição única de cliente, produto e demais entidades-chave? | Glossário ou modelo mestre | Negócio |
| 34 | Existem chaves mestras padronizadas (documento de identidade, CNPJ ou equivalentes locais) com validação na entrada? | Regra de validação ativa | Técnico |
| 35 | As tabelas de referência (códigos, domínios, listas) têm owner e versão controlada? | Registro de versões | Técnico + Negócio |
| 36 | A duplicidade de cadastros é medida? (novo) | % de duplicados no último mês | Técnico |

## Pilar 9 — Data Warehouse e BI

| Nº | Pergunta | Evidência esperada | Perfil |
| --- | --- | --- | --- |
| 37 | Os indicadores oficiais têm definição única, ou cada área calcula do seu jeito? | Dicionário de indicadores | Negócio |
| 38 | As decisões usam dados oficiais ou planilhas paralelas? | Exemplo de relatório de diretoria | Negócio |
| 39 | Os relatórios críticos (regulatórios e de diretoria) têm a origem dos dados identificada? | Origem documentada de um relatório | Técnico + Negócio |

## Pilar 10 — Metadados

| Nº | Pergunta | Evidência esperada | Perfil |
| --- | --- | --- | --- |
| 40 | Existe catálogo de dados? Qual percentual dos dados críticos tem documentação técnica e de negócio? | Extração do catálogo | Técnico + Negócio |
| 41 | A unidade consegue mostrar a linhagem de um dado crítico, da origem até o consumo? | Demonstração ao vivo | Técnico |
| 42 | Existe glossário de negócio aprovado? | Glossário publicado | Negócio |
| 43 | O inventário registra, para cada dado crítico: fonte, processo, sistema, responsáveis, confidencialidade e consumidores? (novo) | Ficha de um dado crítico | Técnico + Negócio |
| 44 | **\[IA\]** Os modelos e agentes têm documentação (finalidade, dados usados, owner, classificação de risco)? | Ficha de um agente | Técnico |

## Pilar 11 — Qualidade de Dados

| Nº | Pergunta | Evidência esperada | Perfil |
| --- | --- | --- | --- |
| 45 | Existem verificações automáticas no pipeline (completude, atualização, schema, unicidade)? | Configuração das verificações | Técnico |
| 46 | Existem regras de negócio para os dados críticos, com owner? | Lista de regras ativas | Técnico + Negócio |
| 47 | Para onde vão os alertas, e quem os trata? Os incidentes se repetem nas mesmas tabelas? | Canal de alertas + histórico | Técnico |
| 48 | Existem critérios definidos do que é um dado de qualidade para cada uso? (novo) | Critérios documentados | Negócio |
| 49 | **\[IA\]** A qualidade dos dados que alimentam modelos e agentes é verificada antes do uso? | Verificação registrada | Técnico |

## Bloco R — Diagnóstico regulatório por país (novo)

Cada unidade responde para o próprio país. A estrutura segue as ações de levantamento e diagnóstico de regulamentações do guia de Bassi; as respostas servem de evidência para o Pilar 5. A R5 pede apoio técnico para mapear onde os dados estão hospedados.

| Nº | Pergunta | Evidência esperada | Perfil |
| --- | --- | --- | --- |
| R1 | Quais leis de proteção de dados pessoais se aplicam, e qual autoridade fiscaliza? | Lista de normas | Jurídico / DPO |
| R2 | Os dados pessoais tratados têm base legal ou consentimento registrado? | Registro das bases legais | Jurídico / DPO |
| R3 | O uso dos dados se limita à finalidade informada ao titular? Como o reuso é controlado, inclusive em IA? | Regra de finalidade | Jurídico / DPO |
| R4 | O compartilhamento com terceiros e entre países do grupo tem acordos e autorizações? | Acordos assinados | Jurídico / DPO |
| R5 | Dados hospedados fora do país (cloud) exigem autorização ou registro? Estão regularizados? | Mapa de localização + autorização | Técnico |
| R6 | Quais são os prazos legais de retenção por tipo de dado? | Tabela de retenção | Jurídico / DPO |
| R7 | O titular consegue acessar e corrigir seus dados? Em quanto tempo a unidade atende? | Procedimento + prazo médio | Jurídico / DPO |
| R8 | Quais normas de sigilo bancário e do supervisor bancário (risco tecnológico, terceirização) se aplicam? | Lista de normas | Jurídico / DPO |
| R9 | Existe regulação de IA vigente ou em discussão no país (por exemplo, o AI Act na UE)? | Resumo do Jurídico | Jurídico / DPO |
| R10 | Houve auditoria, sanção ou notificação regulatória sobre dados nos últimos 24 meses? | Registro dos casos | Jurídico / DPO |

## Bloco B — Barreiras à implementação (novo)

Mostra por que a unidade está no nível em que está; não entra na nota. Responde a Gestão da unidade, marcando cada item como 0 (não é barreira), 1 (dificulta) ou 2 (impede). Lista adaptada do Quadro 13 de Bassi (2025), onde a falta de apoio da gestão foi o desafio que mais impediu ações de governança.

| Nº | Barreira | Categoria | 0 / 1 / 2 |
| --- | --- | --- | --- |
| B1 | Documentação dos dados inexistente ou desatualizada | Dados |  |
| B2 | Responsabilidade pelos dados indefinida | Dados |  |
| B3 | Silos de dados entre áreas ou sistemas | Dados |  |
| B4 | Baixa qualidade dos dados (incompletos, duplicados, inconsistentes) | Dados |  |
| B5 | Políticas inexistentes, desatualizadas ou pouco claras | Políticas e processos |  |
| B6 | Processos de governança não definidos ou não documentados | Políticas e processos |  |
| B7 | Falta de planejamento e priorização das iniciativas | Projeto |  |
| B8 | Diversidade de tecnologias, ambientes e sistemas | Tecnologia |  |
| B9 | Falta de ferramentas de apoio (catálogo, qualidade, linhagem) | Tecnologia |  |
| B10 | Infraestrutura ou sistemas obsoletos | Tecnologia |  |
| B11 | Resistência à mudança | Cultura |  |
| B12 | Baixo engajamento dos colaboradores | Cultura |  |
| B13 | Falta de conhecimento ou capacitação em governança | Cultura |  |
| B14 | Falta de experiência prática em projetos de governança | Cultura |  |
| B15 | Falta de alinhamento e comunicação entre as partes | Cultura |  |
| B16 | Valor dos dados como ativo não é percebido | Cultura |  |
| B17 | Falta de apoio da gestão | Organização |  |
| B18 | Estratégia de dados indefinida | Organização |  |
| B19 | Mudanças organizacionais constantes | Organização |  |
| B20 | Investimento financeiro insuficiente | Organização |  |
| B21 | Equipe insuficiente em número ou qualificação | Organização |  |
| B22 | Inexistência de área responsável por governança | Organização |  |
| B23 | Alta rotatividade de colaboradores | Organização |  |
| B24 | Estrutura descentralizada (física ou de decisão) | Organização |  |

**Pergunta aberta:** qual é a principal barreira hoje, e o que a destravaria?

## Como medir

O time central atribui uma nota de 1 a 5 por pilar, depois da entrevista de validação. Os blocos 0, R e B dão contexto e evidência, mas não têm nota própria.

| Nível | Nome | Critério observável |
| --- | --- | --- |
| 1 | Inexistente | Não há prática, ou ela depende de pessoas isoladas |
| 2 | Inicial | Acontece de forma pontual, sem padrão ou registro |
| 3 | Definido | Processo documentado e aprovado, aplicado em parte dos dados críticos |
| 4 | Gerenciado | Aplicado à maioria dos críticos e medido com indicador |
| 5 | Otimizado | Medido, revisado periodicamente e melhorado com base nos resultados |

- **Sem evidência, nota máxima 2.**
- **Nível cumprido por inteiro:** a nota do pilar é o nível mais baixo que a unidade cumpre completamente.
- **Elo mais fraco:** se o Pilar 1 ficar em 1, a nota geral da unidade não passa de 2.
- **Prontidão para IA:** média das 7 perguntas \[IA\] (8, 12, 20, 25, 32, 44 e 49), reportada separadamente.

| Peso na nota geral | Pilares |
| --- | --- |
| 20% | Governança de Dados |
| 12% cada | Segurança, Qualidade, Metadados |
| 8% cada | Dados Mestres e Referência, Integração, DW e BI |
| 5% cada | Arquitetura, Modelagem, Armazenamento e Operações, Documentos e Conteúdo |

Fontes: DAMA-DMBOK 2 (2017); Bassi, C. A. *Implementação da governança de dados em organizações: um guia de ações práticas*, dissertação de mestrado, EACH-USP, 2025; roadmap de Governança de Dados e IA 2026–2027.
