# Kit de Facilitação — Jornada de Governança de Dados + IA

Nov 5, 2026 · @Gabriella Adorno

Como conduzir a jornada com cada unidade sem questionário: a unidade conta como trabalha e mostra na prática, e o time central mede depois, na calibração. Este kit traz os roteiros, as fichas e o modelo de devolutiva.

## A jornada em 5 momentos

Cada unidade passa por cinco encontros em cerca de 3 semanas: três com a unidade, um só do time central e a devolutiva.

| # | Momento | Duração | Com quem | Objetivo | O que sai |
| --- | --- | --- | --- | --- | --- |
| 1 | Convite | 30 min | Gestor da unidade | Explicar o propósito, combinar participantes e pedir um caso real | Data marcada, participantes, caso escolhido, Bloco 0 enviado |
| 2 | Conversa de Partida | 90 min | Gestão, negócio e técnico da unidade | Entender como a unidade trabalha, a partir do que funciona e de um caso real | Anotações da PM |
| 3 | Mapa Técnico | 45–60 min | Equipe técnica da unidade | Ver funcionando: pipeline, catálogo, origem do caso | Anotações e capturas de tela |
| 4 | Calibração | 60 min | Só o time central | Transformar o que ouvimos e vimos em nível por pilar | Ficha de calibração |
| 5 | Devolutiva | 45 min | Mesmos participantes da Conversa de Partida | Validar a leitura, combinar prioridades e ponto focal | 3 prioridades, oferta do corporativo, ponto focal |

Prazos: a calibração acontece até 3 dias depois do Mapa Técnico, enquanto a memória está fresca. A devolutiva acontece até 2 semanas depois da Conversa de Partida.

## Papéis do time

Só uma pessoa pergunta por vez, e quem anota não interrompe.

| Pessoa | Na Conversa de Partida | No Mapa Técnico | Na Calibração | Na Devolutiva |
| --- | --- | --- | --- | --- |
| Analista de governança | Conduz a conversa e faz as perguntas | Anota | Conduz a discussão pilar a pilar | Apresenta |
| PM | Anota frases literais e controla o tempo | Controla o tempo | Lê as anotações e registra os níveis | Cuida da agenda e dos combinados |
| Engenheiro de dados | Observa e faz as perguntas técnicas na jornada do dado | Conduz | Propõe os níveis dos pilares técnicos | Responde dúvidas técnicas |

## Preparação antes de cada unidade

- [ ] Combinar com a superintendente o que será compartilhado com a liderança (sugestão: temas comuns entre unidades, sem ranking)
- [ ] Ler o Bloco 0 enviado pela unidade e o contexto regulatório do país
- [ ] Confirmar com a unidade o caso que será usado na jornada do dado
- [ ] Imprimir ou abrir o questionário de 49 perguntas como checklist de temas a cobrir
- [ ] Combinar os papéis e um sinal discreto para avisar sobre o tempo
- [ ] Preparar um exemplo de algo que o próprio corporativo ainda não resolveu
- [ ] Preparar a ficha de registro da PM
- [ ] Testar a chamada de vídeo e o compartilhamento de tela

## Roteiro do Convite (30 min)

Conversa curta e informal com o gestor da unidade. O objetivo é que ele saia sentindo que foi chamado para construir, não para ser avaliado.

**Fala de abertura sugerida:**

> "Estamos começando a frente de Governança de Dados + IA e queremos construí-la com cada unidade, não para ela. Antes de propor qualquer coisa, queremos entender como vocês trabalham hoje, o que já funciona e o que atrapalha."

**O que pedir:**

1. **Participantes:** 3 a 5 pessoas — alguém da gestão, 1 ou 2 do negócio que usam dados importantes e 1 da área técnica.
2. **Um caso real:** um relatório ou indicador importante para a unidade, ou um uso de IA. É ele que vamos percorrer juntos.
3. **Bloco 0:** as 6 perguntas de perfil da unidade, por escrito. São factuais e não avaliam nada.
4. **Duas datas:** Conversa de Partida (90 min) e Mapa Técnico (45–60 min).

**O que dizer sobre o uso das informações** (ajustar ao combinado com a superintendente):

> "O que conversarmos volta primeiro para vocês, numa devolutiva. Para a liderança levamos os temas comuns entre as unidades, sem comparação nem ranking."

**Palavras a evitar:** assessment, avaliação, nota, maturidade, gap, auditoria. **Prefira:** conversa, ponto de partida, jornada, prioridades.

## Roteiro da Conversa de Partida (90 min)

O encontro principal. Nenhuma nota ou nível aparece na sala. Os números entre parênteses indicam as perguntas do questionário que cada trecho cobre, para a calibração.

### 1. Abertura — 10 min

> "Obrigada por reservarem esse tempo. A ideia de hoje é entender como vocês trabalham com dados: o que já funciona bem e o que atrapalha. Não existe resposta certa nem errada, e ninguém está sendo comparado. O que ouvirmos vira uma devolutiva para vocês e ajuda a desenhar o que o corporativo vai oferecer."

- Repita o combinado sobre o uso das informações.
- Mostre vulnerabilidade com um exemplo real: "No corporativo, por exemplo, ainda não temos \[algo que falta\]."
- Apresente os papéis: quem conduz, quem anota.

### 2. O que já funciona — 20 min

- "De qual iniciativa com dados vocês mais se orgulham?"
- "O que fez ela dar certo?"
- "Quem foram as pessoas-chave?"
- "Se outra unidade quisesse fazer igual, o que ela precisaria saber?"

O que observar: práticas de referência que podem ser compartilhadas com outras unidades, com o crédito delas.

### 3. Jornada do dado — 25 min

Percorra o caso escolhido, do começo ao fim:

| Pergunta | Tema (perguntas) |
| --- | --- |
| "De onde vêm os dados desse relatório?" | Arquitetura e integração (9, 26) |
| "Isso chega automático ou passa por alguma planilha?" (engenheiro) | Integração (29) |
| "Se esse número sair errado, quem vocês procuram?" | Governança e ownership (4) |
| "Esse relatório é considerado crítico? Quem decidiu isso?" | Criticidade (5) |
| "Como vocês sabem que esse número está certo?" | Qualidade (45–48) |
| "Se alguém mudar uma coluna lá na origem, como vocês ficam sabendo?" | Integração (28) |
| "'Cliente' aqui é o mesmo 'cliente' das outras áreas?" | Dados mestres (33) |
| "Quem pode ver esse dado? Como se pede acesso?" | Segurança (21–23) |
| "Existe alguma definição escrita desse indicador? Onde?" | Metadados (40, 42) |
| "Alguma IA ou agente usa esses dados?" | IA (8, 25, 49) |

### 4. Dores e desejos — 15 min

- "O que mais toma tempo de vocês com dados hoje?"
- "O que já tentaram melhorar e não deu certo? Por quê?"
- "Se pudessem resolver uma coisa nos próximos 6 meses, qual seria?"
- "O que vocês precisam do corporativo?"

O que observar: as barreiras do Bloco B (apoio da gestão, equipe, cultura, ferramentas).

### 5. Onde estamos e aonde queremos ir — 15 min

Mostre 5 temas, cada um com três frases. Peça que a unidade diga onde se vê hoje e onde quer estar em 12 meses. Use palavras, não números.

| Tema | Começando | Organizando | Consolidado |
| --- | --- | --- | --- |
| Responsabilidades | "Cada um cuida do seu jeito" | "Sabemos quem cuida dos principais dados" | "Todo dado importante tem dono, e ele atua" |
| Qualidade e confiança | "Descobrimos os erros quando alguém reclama" | "Temos verificações nos dados principais" | "Medimos e corrigimos antes de chegar ao usuário" |
| Proteção e acesso | "O acesso é dado caso a caso" | "Sabemos o que é sensível e controlamos" | "Acesso por classificação, revisado com frequência" |
| Documentação e conhecimento | "O conhecimento está na cabeça das pessoas" | "Os dados principais estão documentados" | "Qualquer pessoa encontra o que precisa no catálogo" |
| Uso de IA | "Cada área usa IA por conta própria" | "Sabemos quais usos existem" | "Todo uso tem dono, risco avaliado e aprovação" |

A visão da unidade é um insumo, não o nível final. O que vale para a medição é a calibração.

### 6. Combinados — 5 min

- Confirmar a data do Mapa Técnico e da devolutiva.
- Perguntar se há algo que não foi dito e que eles gostariam de acrescentar.
- Agradecer e destacar uma coisa boa que vocês ouviram.

## Roteiro do Mapa Técnico (45–60 min)

Conduzido pelo engenheiro, num tom de troca entre pares: ele também conta como o corporativo faz e o que ainda não resolveu. O pedido central é "nos mostra", com a tela compartilhada. Ver funcionando substitui pedir documento.

| Pedido | Tema (perguntas) |
| --- | --- |
| "Nos mostra o caminho do dado do caso, da origem até o relatório." | Linhagem e arquitetura (9, 41) |
| "Nos mostra onde ficam as verificações de qualidade e o que acontece quando uma falha." | Qualidade (45, 47) |
| "Como vocês documentam uma tabela? Nos mostra uma." | Modelagem e metadados (13, 14, 40) |
| "Como uma tabela nova chega até produção?" | Padrões e revisão (10, 15) |
| "Como é concedido e revisado o acesso a um dado sensível?" | Segurança (23, 24) |
| "Onde rodam os modelos e agentes? Quem aprovou cada um?" | IA (12, 32, 44) |
| "Como vocês lidam com tabelas sem uso, retenção e backup?" | Armazenamento (16–18) |
| "Vocês sabem quanto custa armazenar e processar, inclusive IA?" | Custos (19, 20) |
| "Como as chaves de cliente são validadas na entrada?" | Dados mestres (34, 36) |

Peça licença antes de tirar capturas de tela e não registre dados de clientes.

## Como perguntar

Pergunte "como", não "se". Uma pergunta de sim ou não tem resposta certa e errada; uma pergunta de "como" só pede que a pessoa descreva o dia a dia.

| Em vez de | Pergunte |
| --- | --- |
| "Vocês têm regras de qualidade?" | "Como vocês sabem que esse número está certo?" |
| "Existe owner definido?" | "Se esse número sair errado, quem vocês procuram?" |
| "Vocês documentam as tabelas?" | "Se alguém novo chegar amanhã, onde ele aprende o que é esse campo?" |
| "Vocês têm política de acesso?" | "Como alguém pede acesso a esse dado?" |
| "Existe inventário de IA?" | "Que usos de IA vocês conhecem por aqui?" |
| "Vocês fazem análise de impacto?" | "Da última vez que algo mudou na origem, como vocês ficaram sabendo?" |

**Boas práticas:**

- **Normalize:** "Na maioria das unidades, e no corporativo também, isso ainda é manual."
- **Celebre em voz alta** o que funciona, e diga que pode virar referência para outras unidades.
- **Aguente o silêncio.** Depois de perguntar, espere; a resposta mais honesta costuma vir depois da pausa.
- **Peça exemplos:** "Pode contar a última vez que isso aconteceu?" Um caso concreto vale mais que uma descrição geral.
- **Não corrija nem ensine na hora.** Anote e leve para a devolutiva.
- **Nunca diga "vocês deveriam".**
- **Se a pessoa travar,** mude de assunto e volte depois por outro caminho.

## Ficha de registro (PM, durante a conversa)

Anote frases literais, não conclusões: "a gente pergunta no grupo quem mexeu" é melhor que "não tem owner". Marque com ★ o que pode virar prática de referência.

**Unidade:**    **Data:**    **Participantes (papéis):**    **Caso usado:**

| Momento | Frase literal | Quem disse (papel) | Tema | ★ |
| --- | --- | --- | --- | --- |
| O que já funciona |  |  |  |  |
| Jornada do dado |  |  |  |  |
| Dores e desejos |  |  |  |  |
| Onde estamos |  |  |  |  |

**Autoposicionamento da unidade:**

| Tema | Hoje | Em 12 meses |
| --- | --- | --- |
| Responsabilidades |  |  |
| Qualidade e confiança |  |  |
| Proteção e acesso |  |  |
| Documentação e conhecimento |  |  |
| Uso de IA |  |  |

**Temas que não foram cobertos** (viram perguntas de acompanhamento):

-

**O que a unidade pediu ao corporativo:**

-

## Ficha de calibração (time central, até 3 dias depois)

É aqui que a medição acontece. Os três leem as anotações juntos e dão um nível de 1 a 5 por pilar, usando a escala do questionário e o guia de leitura da próxima seção.

**Regras:**

1. **Só ouvimos falar, não vimos:** nível máximo 2.
2. **Dúvida entre dois níveis:** fique com o menor, até surgir evidência.
3. **Confiança baixa:** anote uma pergunta pendente e envie depois, por mensagem e em tom leve.
4. **Divergência no time:** cada um diz em que frase ou tela se baseou; decide quem tem a evidência mais concreta.
5. **A autoposição da unidade** entra como contexto, não como nível.

| Pilar | O que ouvimos | O que vimos | Nível (1–5) | Confiança | Pergunta pendente |
| --- | --- | --- | --- | --- | --- |
| 1. Governança de Dados |  |  |  |  |  |
| 2. Arquitetura |  |  |  |  |  |
| 3. Modelagem e Design |  |  |  |  |  |
| 4. Armazenamento e Operações |  |  |  |  |  |
| 5. Segurança |  |  |  |  |  |
| 6. Integração |  |  |  |  |  |
| 7. Documentos e Conteúdo |  |  |  |  |  |
| 8. Dados Mestres e Referência |  |  |  |  |  |
| 9. DW e BI |  |  |  |  |  |
| 10. Metadados |  |  |  |  |  |
| 11. Qualidade |  |  |  |  |  |
| Prontidão para IA |  |  |  |  |  |

A nota geral usa os pesos e a regra do elo mais fraco descritos no questionário. Ela é de uso interno do time central e não aparece na devolutiva.

## Guia de leitura: como cada nível soa na conversa

Exemplos de frases para reconhecer o nível. Não é uma regra exata: use junto com o que vocês viram funcionando.

| Pilar | Nível 1–2 soa como | Nível 3 soa como | Nível 4–5 soa como |
| --- | --- | --- | --- |
| Governança de Dados | "A gente pergunta no grupo quem mexeu" | "Os dados principais têm um dono nomeado" | "O comitê se reúne todo mês e acompanhamos indicadores" |
| Arquitetura | "Cada sistema foi crescendo do seu jeito" | "Temos um desenho de referência que novos projetos seguem" | "A arquitetura é revisada e os desvios são tratados" |
| Modelagem | "Cada um nomeia as tabelas como quer" | "Temos padrão de nomes e as tabelas críticas estão modeladas" | "Nenhuma tabela vai para produção sem revisão de modelagem" |
| Armazenamento | "Nunca apagamos nada" | "Temos política de retenção e backup testado" | "Acompanhamos volume e custo, e depreciamos o que não é usado" |
| Segurança | "O acesso é liberado quando alguém pede" | "Sabemos o que é sensível e o acesso segue a classificação" | "Revisamos os acessos periodicamente e medimos exceções" |
| Integração | "Descobrimos a mudança quando o relatório quebrou" | "As integrações estão mapeadas e avisamos antes de mudar" | "Toda mudança passa por análise de impacto registrada" |
| Documentos e Conteúdo | "Os contratos ficam em pastas de cada área" | "Temos repositório oficial com classificação" | "Retenção e acesso aos documentos são controlados e auditados" |
| Dados Mestres | "Cada área tem sua lista de clientes" | "Existe uma definição única de cliente e a chave é validada" | "Medimos duplicidade e corrigimos na origem" |
| DW e BI | "Cada área calcula o indicador do seu jeito" | "Os indicadores oficiais têm definição única" | "Os relatórios críticos têm origem rastreada e ninguém usa planilha paralela" |
| Metadados | "Isso está na cabeça do fulano" | "Temos catálogo com os dados críticos documentados" | "O negócio usa o catálogo e conseguimos mostrar a linhagem" |
| Qualidade | "Descobrimos o erro quando o usuário reclama" | "As verificações rodam no pipeline e avisam o time" | "Medimos a reincidência e atacamos a causa" |
| Uso de IA | "Foi uma área que criou, não sabemos bem" | "Sabemos quais agentes existem e quem cuida de cada um" | "Todo agente passa por avaliação de risco e aprovação antes de ir para produção" |

## Roteiro da Devolutiva (45 min)

A unidade não recebe uma nota: recebe a leitura do time central e a corrige. Use as palavras que a própria unidade usou na conversa.

| Bloco | Tempo | O que fazer |
| --- | --- | --- |
| Abertura | 5 min | Agradecer e relembrar o propósito da jornada |
| O que vocês já fazem bem | 10 min | 3 pontos fortes, com as práticas que podem virar referência para outras unidades |
| O que ouvimos como prioridade | 10 min | 3 prioridades, cada uma ligada a uma dor que a unidade contou |
| O que o corporativo vai oferecer | 10 min | Templates, capacitação, ferramentas ou apoio para cada prioridade |
| Validação | 5 min | "Faz sentido? Ficou algo de fora? Mudariam a ordem das prioridades?" |
| Combinados | 5 min | Ponto focal, quick win e próximo encontro |

**Modelo da página de devolutiva** (uma página, em três blocos):

1. **O que já funciona:** 3 pontos, com o nome da prática e quem fez.
2. **Nossas 3 prioridades juntos:** cada uma com a frase da unidade que a originou.
3. **Como vamos apoiar:** o que o time central entrega e quando.

**Cuidados:**

- Não mostre níveis numéricos. Se a unidade pedir, mostre a visão dela mesma ("começando, organizando, consolidado") e onde ela quer estar em 12 meses.
- Nenhuma prioridade deve aparecer sem estar ligada a algo que a unidade disse.
- Combine um quick win que possa ser entregue em até 30 dias.

## Ensaio, piloto e continuidade

Comece com um ensaio interno e uma unidade piloto. Só depois leve a jornada para as demais.

- [ ] **Ensaio interno:** rodar a Conversa de Partida sobre o trabalho do próprio time, com a PM no papel de unidade, e fazer a calibração completa
- [ ] **Piloto:** escolher a unidade com quem há mais proximidade e rodar a jornada inteira
- [ ] **Ajuste:** revisar o roteiro e as fichas com o que aprendemos no piloto
- [ ] **Calendário:** distribuir as demais unidades em 6 a 8 semanas (cerca de 4h30 de encontros e 3h de preparação e análise por unidade)
- [ ] **Visão para a liderança:** consolidar os temas comuns entre as unidades, sem ranking
- [ ] **Comunidade de prática:** reunir os pontos focais uma vez por mês para trocar práticas e co-escrever as políticas
- [ ] **Revisita:** repetir a jornada em 6 meses, comparando cada unidade com ela mesma
