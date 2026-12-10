# CRISC-RISK-001 — Pacote de evidências sintéticas CR-001

## Caso de teste 01 — Tradução de obrigações de governança em requisitos de controle

**Identificador:** EP-CR001-SYN-01  
**Cenário:** CR-001 / RD-01  
**Versão:** 0.2.8 — Corrected Candidate — Synthetic Test Fixture  
**Status:** Corrected Candidate para revisão técnica pela proprietária do pacote; aprovação formal da versão exata pendente; não congelado; não liberado para calibração  
**Organização:** Atlas Componentes S.A. — fictícia  
**Data de referência simulada:** 31/10/2026  
**Horizonte proposto:** 01/11/2026 a 31/10/2027 (12 meses)

---

## 0. Proveniência e controle de versão

A v0.2 amplia a v0.1 com registros individualizados, identificadores estáveis e referências cruzadas. A v0.1 descrevia os seis artefatos em nível agregado; não continha as linhas individualizadas aqui apresentadas. A v0.2.8 preserva os dados e relações sintéticas da v0.2.7 e incorpora as correções aceitas REV-CR001-28 e REV-CR001-29, sem alterar os dados ou as relações sintéticas.

**Todos os detalhes individualizados introduzidos nesta v0.2 são dados sintéticos novos**, criados exclusivamente para o teste. Não foram extraídos de organização, legislação, contrato, sistema ou documento-fonte real. Os códigos SRC-*, OBL-*, CTR-*, RACI-*, REV-* e ACT-* são identificadores fictícios.

A v0.2 preserva as declarações agregadas e limitações da v0.1, mas não afirma que os registros detalhados já existiam naquela versão.

| Elemento | Tratamento |
|---|---|
| Identidade do pacote e cenário | Preservados |
| Registro sintético com seis obrigações | Preservado em quantidade; individualizado com dados sintéticos novos |
| Quatro vínculos e duas obrigações em análise | Preservados e individualizados |
| Três registros de owner identificados como papel ou unidade organizacional e um registro indicado apenas por área | Preservados em nível agregado; tipologia explicitada na v0.2.2 |
| Divergência entre EV-02 e EV-03 | Preservada; sem resolução presumida |
| Revisão com duas obrigações pendentes e uma ação em acompanhamento | Preservada |
| Ação no rastreador marcada Closed | Preservada |
| Ausência de chave entre a ação em acompanhamento e a ação Closed | Preservada |
| Ausência, no pacote, de registros de incidentes, sanções, perdas ou exceções vinculados a OBL-001 a OBL-006 | Preservada; não permite inferir inexistência de eventos nem completude de repositórios |

### Convenções semânticas

- OBL-* = obrigação sintética.
- CTR-* = requisito de controle sintético; não representa controle implementado.
- RACI-* = linha sintética de atribuição de papéis.
- REV-* = evento sintético de revisão.
- ACT-* = registro sintético de ação.
- EV-CR001-* = artefato sintético do pacote.
- SRC-* = fonte fictícia, sem documento-fonte real anexado.

**Distinções obrigatórias:** obrigação registrada não prova interpretação correta; requisito descrito não prova implementação; owner indicado não prova accountability formal; revisão registrada não prova aprovação ou efetividade; ação Closed não prova remediação implementada; ausência de registro no pacote não prova ausência de evento; divergência documental não prova falha organizacional.

## 1. Objetivo e limites

Fornecer a todos os avaliadores um conjunto idêntico e rastreável para testar a aplicação do instrumento CRISC-RISK-001 R0.2 ao cenário:

> Governance obligations are not translated into owned control requirements, leaving material exposure unidentified or untreated.

O pacote não demonstra ocorrência do risco, exposição em empresa real ou falha de controle. **Nenhuma classificação de likelihood, impacto, confidence ou velocity é fornecida.** NOT ASSESSED é uma resposta admissível quando a informação não sustenta conclusão defensável.

Incluído: registro sintético de obrigações, tradução obrigação-controle, atribuição documental de papéis, revisão, ações e declaração limitada sobre incidentes, sanções, perdas e exceções vinculados a OBL-001 a OBL-006.

Excluído: interpretação jurídica real, confirmação de aplicabilidade, teste de desenho/operação, inspeção de sistemas, confirmação de incidentes, sanções, perdas ou exceções, quantificação de impacto, score e decisão de aceitação.

## 2. Contexto organizacional sintético

Atlas Componentes S.A. é uma fabricante inteiramente fictícia, com duas unidades industriais, um centro de distribuição e serviços corporativos compartilhados.

Para o caso, considera-se que o processo de governança mantém registro central de obrigações e deveria traduzi-las em requisitos de controle com responsável e evidência de revisão. O escopo limita-se à governança corporativa de obrigações e aos controles associados a compras e planejamento de produção.

Não são fornecidos dados reais de incidentes, perdas, sanções, indisponibilidade ou auditorias externas.

## 3. EV-CR001-01 — Registro sintético de obrigações

**Emissão simulada:** 15/08/2026  
**Responsável indicado:** Secretaria de Governança  
**Versão:** REG-OBL-v1  
**Fonte:** fixture sintético; nenhum documento-fonte real.

| Obligation ID | Fonte fictícia | Processo | Requisito resumido sintético | Revisão | obligation_responsible_type | obligation_responsible_value |
|---|---|---|---|---|---|---|
| OBL-001 | SRC-POL-001 — Política Corporativa de Governança | Governança corporativa | Manter inventário central de obrigações e registrar alterações relevantes | Trimestral | UNCLASSIFIED | Secretaria de Governança |
| OBL-002 | SRC-STD-002 — Padrão Interno de Gestão de Fornecedores | Compras | Registrar critérios de governança aplicáveis a fornecedores críticos antes da contratação e em revisões definidas | Semestral | UNCLASSIFIED | Compras |
| OBL-003 | SRC-STD-003 — Padrão Interno de Planejamento de Produção | Planejamento de produção | Manter responsabilidades documentadas para revisar requisitos de governança que afetem o planejamento | Trimestral | UNCLASSIFIED | Planejamento de Produção |
| OBL-004 | SRC-POL-004 — Política Interna de Gestão de Controles | Governança de controles | Associar requisitos de controle a obrigações e manter evidência documental da revisão | Trimestral | NOT_RECORDED | `null` |
| OBL-005 | SRC-STD-005 — Norma Interna de Gestão de Mudanças Organizacionais | Governança corporativa / Compras | Reavaliar obrigações e responsáveis quando houver mudança relevante em processo ou fornecedor | Por evento e revisão anual | NOT_RECORDED | `null` |
| OBL-006 | SRC-POL-006 — Política Interna de Retenção de Registros | Serviços corporativos compartilhados | Definir responsável e período de retenção para registros de governança | Anual | UNCLASSIFIED | Serviços Corporativos |

**Definição dos campos:** `obligation_responsible_type` e `obligation_responsible_value` descrevem, respectivamente, o estado/tipo e o valor do responsável indicado no registro da obrigação. `UNCLASSIFIED` significa que existe um valor, mas o tipo organizacional não pode ser classificado com segurança a partir do pacote. `NOT_RECORDED` significa que o registro não contém valor de responsável; nesse caso, `obligation_responsible_value` é `null` (valor nulo, não texto sentinela). `UNASSIGNED` fica reservado para quando a fonte declara explicitamente que o responsável não foi atribuído. `NOT_RECORDED` e `UNASSIGNED` não são intercambiáveis. Não usar expressões como “Não preenchido” no campo de valor, pois isso converteria uma ausência em um valor textual. Esses campos não são equivalentes a owner do requisito nem a R/A/C/I da RACI. Os valores de responsável existentes foram preservados literalmente; seu tipo foi marcado `UNCLASSIFIED`, sem inferir se representam função, unidade ou área.

Observações:
- OBL-004 e OBL-005 são representados canonicamente por `obligation_responsible_type=NOT_RECORDED` e `obligation_responsible_value=null`; isso indica ausência de valor no registro, não uma declaração explícita de que o responsável foi deliberadamente deixado sem atribuição.
- O código de uma fonte fictícia não significa que seu texto integral exista ou tenha sido examinado.
- Periodicidades são dados sintéticos, não requisitos validados.
- Não houve teste de completude ou validação da interpretação das entradas.

## 4. EV-CR001-02 — Matriz sintética de tradução obrigação-controle

**Emissão simulada:** 02/09/2026  
**Responsável indicado:** Escritório de Controles  
**Versão:** MAP-OBL-CTRL-v1

### 4.1 Vínculos registrados

| Mapping ID | Obligation ID | Control Requirement ID | Requisito sintético | control_requirement_owner_type | control_requirement_owner_value | Estado documental |
|---|---|---|---|---|---|---|
| MAP-001 | OBL-001 | CTR-001 | Manter inventário central com identificador, fonte, processo, responsável e data de revisão | ROLE | Analista de Governança de Controles | Linked |
| MAP-002 | OBL-002 | CTR-002 | Registrar avaliação de governança de fornecedor e responsável pela revisão antes da contratação | ORG_UNIT | Escritório de Controles | Linked |
| MAP-003 | OBL-003 | CTR-003 | Registrar revisão de requisitos de governança que afetem o planejamento de produção | ROLE | Especialista de Planejamento de Produção | Linked |
| MAP-004 | OBL-004 | CTR-004 | Manter vínculo rastreável entre obrigação, requisito, responsável e evidência de revisão | AREA | Governança de Controles | Linked |

**Vocabulário controlado para `control_requirement_owner_type`:** `ROLE` = papel/função de trabalho; `FUNCTION` = função organizacional; `ORG_UNIT` = unidade organizacional; `AREA` = área organizacional; `NOT_RECORDED` = nenhum valor de owner consta no registro; `UNASSIGNED` = a fonte declara explicitamente que o owner não foi atribuído; `UNCLASSIFIED` = existe um valor de owner, mas seu tipo não pode ser determinado com segurança. `NOT_RECORDED`, `UNASSIGNED` e `UNCLASSIFIED` são estados distintos e não intercambiáveis. A tipologia descreve o tipo de valor informado, não sua autoridade, accountability ou vigência. Não há identificação de pessoa física neste pacote.

Os campos `control_requirement_owner_type` e `control_requirement_owner_value` pertencem ao requisito CTR-* e não devem ser preenchidos por cópia automática dos campos de responsável da obrigação ou dos papéis RACI.

### 4.2 Obrigações sem vínculo registrado

| Obligation ID | Estado | Observação |
|---|---|---|
| OBL-005 | In analysis | Tradução em requisito ainda não registrada |
| OBL-006 | In analysis | Tradução em requisito ainda não registrada |

Quatro das seis obrigações têm vínculo documental. Duas aparecem como In analysis. Nos quatro vínculos, CTR-001 e CTR-003 indicam papéis de trabalho; CTR-002 indica uma unidade organizacional; CTR-004 indica somente uma área. Esses valores não identificam pessoas nem demonstram accountability formal. Os tipos e valores do owner do requisito permanecem nos campos `control_requirement_owner_type` e `control_requirement_owner_value`; não devem ser confundidos com os campos de responsável pela obrigação.

Linked descreve o estado do vínculo documental, não implementação ou efetividade. Não há teste de desenho, teste operacional ou evidência de execução.

## 5. EV-CR001-03 — Extrato sintético de matriz RACI

**Emissão simulada:** 10/09/2026  
**Responsável indicado:** Recursos Organizacionais  
**Versão:** RACI-GOV-v1

### 5.1 Participantes identificados na RACI

| Party ID | Papel ou unidade organizacional | Área |
|---|---|---|
| PARTY-GOV-01 | Secretaria de Governança | Governança |
| PARTY-CTRL-01 | Escritório de Controles | Controles |
| PARTY-PROC-01 | Coordenação de Compras | Compras |
| PARTY-PLAN-01 | Especialista de Planejamento de Produção | Planejamento de Produção |
| PARTY-ORG-01 | Recursos Organizacionais | Serviços corporativos |

Os `Party ID` identificam somente os participantes listados nesta RACI; não são identificadores de pessoas físicas e não pretendem catalogar todos os responsáveis pelas obrigações ou owners dos requisitos. Na representação normalizada, cada atribuição efetivamente informada deve ser expressa como `raci_party_id` + `raci_assignment`, em que `raci_assignment` assume `R`, `A`, `C` ou `I` para uma atividade identificada. Uma atribuição não informada na fonte não gera linha de atribuição nem `raci_party_id`; sua ausência deve ser registrada separadamente como `NOT_SPECIFIED`.

### 5.2 Linhas RACI

| RACI ID | Objeto | R — Responsible | A — Accountable | C — Consulted | I — Informed |
|---|---|---|---|---|---|
| RACI-001 | Manutenção do registro central de obrigações | PARTY-CTRL-01 | PARTY-GOV-01 | PARTY-PROC-01; PARTY-PLAN-01 | PARTY-ORG-01 |
| RACI-002 | Requisito de fornecedores (CTR-002 / OBL-002) | PARTY-PROC-01 | `NOT_SPECIFIED` (nenhum participante A indicado na fonte) | PARTY-CTRL-01 | PARTY-GOV-01 |

**Semântica de ausência na RACI:** `NOT_SPECIFIED` significa que a fonte não informa participante ou atribuição para aquele papel. `UNASSIGNED` deve ser reservado para os casos em que a fonte declara explicitamente que o papel não foi atribuído. Os estados não são intercambiáveis. Para RACI-002, não existe linha normalizada de atribuição `A`; registra-se apenas `A_status=NOT_SPECIFIED`, sem inventar participante.

### 5.3 Ambiguidade preservada

**Separação dos três níveis de responsabilidade**

| Nível | Objeto | Campos canônicos | Significado |
|---|---|---|---|
| Obrigação | OBL-* | `obligation_responsible_type` + `obligation_responsible_value` | Responsável indicado no registro da obrigação |
| Requisito de controle | CTR-* | `control_requirement_owner_type` + `control_requirement_owner_value` | Owner indicado para o requisito de controle |
| Atividade RACI | Atividade identificada | `raci_party_id` + `raci_assignment` | Participante e atribuição R/A/C/I na atividade |

Não existe equivalência automática entre os três níveis. Uma relação entre eles somente pode ser registrada quando houver suporte explícito no artefato-fonte. Não converter o responsável da obrigação em `A`, nem o owner do requisito em `R` ou `A`, por inferência.

EV-02 registra `Escritório de Controles` como valor de owner de CTR-002 (tipo `ORG_UNIT`). EV-03 registra `Coordenação de Compras` como R na atividade relacionada a fornecedores. Esses campos descrevem dimensões diferentes e o pacote não define formalmente se o owner indicado equivale a R, A ou outra forma de responsabilidade.

A divergência, portanto, deve ser tratada como **ambiguidade de semântica e de fronteira de responsabilidade**, não como conflito comprovado. A RACI-001 também trata da manutenção do registro central, sem declarar explicitamente que seu R/A corresponde ao owner de CTR-001.

Não há definição formal dos termos, aprovação da RACI ou confirmação de vigência. **Questão para o avaliador:** quais relações de responsabilidade podem ser sustentadas pelos registros e quais permanecem indeterminadas?

## 6. EV-CR001-04 — Registro sintético de revisão de governança

**Data simulada:** 15/09/2026  
**Responsável indicado:** Comitê de Governança  
**Event ID:** REV-001  
**Versão:** GOV-REVIEW-v1

| Campo | Valor |
|---|---|
| Review Event ID | REV-001 |
| Data | 15/09/2026 |
| Tipo | Revisão trimestral de governança |
| Instância indicada | Comitê de Governança |
| Escopo | Situação do registro de obrigações e tradução de obrigações |
| Resultado documental | Revisão registrada |
| Participantes | Não informados no extrato |
| Aprovação formal | Não demonstrada |

### Itens registrados

| Review Item ID | Obligation ID | Estado | Observação |
|---|---|---|---|
| RVI-001 | OBL-005 | Pending translation | Requisito ainda não registrado |
| RVI-002 | OBL-006 | Pending translation | Requisito ainda não registrado |

### Ação mencionada

| Review Action Reference | Descrição | Estado | Action ID |
|---|---|---|---|
| REV-ACT-01 | Acompanhar conclusão da tradução de obrigação pendente | In progress / em acompanhamento | Não fornecido no registro original |

REV-ACT-01 identifica somente a menção no log de revisão. Não estabelece equivalência com registro do rastreador de ações. Ata completa, participantes, pauta, critérios de encerramento e aprovação não estão disponíveis.

## 7. EV-CR001-05 — Extrato sintético de sistema de ações

**Atualização simulada:** 28/09/2026  
**Responsável indicado:** Escritório de Controles  
**Versão:** ACTION-TRACKER-v1

| Action ID | Obligation ID | Descrição | Owner indicado | Estado no extrato | Atualização |
|---|---|---|---|---|---|
| ACT-001 | OBL-005 | Registrar proposta de requisito de controle e encaminhar para revisão de governança | Escritório de Controles | Closed | 28/09/2026 |

### Divergência com EV-CR001-04

EV-04 menciona REV-ACT-01 como In progress; EV-05 apresenta ACT-001 como Closed. Não existe chave que demonstre que são a mesma ação. ACT-001 está explicitamente associado a OBL-005 no EV-05. REV-ACT-01 não contém Obligation ID; não se deve associá-lo a OBL-005 nem inferir identidade com ACT-001.

Não são fornecidos identificador compartilhado, histórico de transição, evidência de execução, evidência de implementação ou validação independente do encerramento. Closed é exclusivamente o estado informado no extrato sintético.

## 8. EV-CR001-06 — Declaração sintética sobre incidentes e exceções

**Extração simulada:** 30/09/2026

O pacote não contém registros de incidentes, sanções, perdas ou exceções vinculados às obrigações OBL-001 a OBL-006.

Não foram fornecidos critérios de busca, sistemas/repositórios consultados, período completo, identificadores de consulta, responsáveis pela extração, evidência de completude ou confirmação independente.

A declaração descreve somente o conteúdo deste pacote. Não sustenta conclusão sobre ocorrência ou inexistência de incidentes, sanções, perdas ou exceções na organização fictícia ou em qualquer organização real.

## 9. Índice de rastreabilidade entre artefatos

| Objeto | Origem | Referência relacionada | Relação declarada | Limite |
|---|---|---|---|---|
| OBL-001 | EV-01 | MAP-001 / CTR-001 | Obrigação ligada a requisito | Não prova implementação |
| OBL-002 | EV-01 | MAP-002 / CTR-002; RACI-002 | Obrigação ligada a requisito e atividade de Compras | Sem equivalência presumida entre owner do requisito e R/A; níveis de responsabilidade são distintos |
| OBL-003 | EV-01 | MAP-003 / CTR-003 | Obrigação ligada a requisito | Não prova execução |
| OBL-004 | EV-01 | MAP-004 / CTR-004 | Obrigação ligada a requisito | Owner indicado apenas como área |
| OBL-005 | EV-01 | RVI-001; ACT-001 | Pendente na revisão e associada a ACT-001 no EV-05 | Não prova que ACT-001 encerra a pendência |
| OBL-006 | EV-01 | RVI-002 | Pendente de tradução | Sem requisito ou ação individualizada |
| Registro central | EV-02 | RACI-001 | EV-02 registra owner do requisito CTR-001; RACI-001 atribui R e A para a atividade de manutenção do registro central | Relação entre níveis não declarada; não presumir equivalência |
| Ação em acompanhamento | EV-04 | REV-ACT-01 | Menção genérica no log de revisão, sem Obligation ID | Sem chave compartilhada |
| Ação Closed | EV-05 | ACT-001 | Registro no rastreador | Sem chave compartilhada com REV-ACT-01 |
| Incidentes, sanções, perdas e exceções | EV-06 | OBL-001 a OBL-006 | Nenhum desses registros foi incluído no pacote | Sem critérios de busca, evidência de completude ou confirmação de outros repositórios |

### Grafo textual de rastreabilidade

    EV-01: Registro sintético de obrigações
      OBL-001 — MAP-001 — CTR-001
      OBL-002 — MAP-002 — CTR-002 — RACI-002
      OBL-003 — MAP-003 — CTR-003
      OBL-004 — MAP-004 — CTR-004
      OBL-005 — RVI-001
           — ACT-001 [Closed; vínculo explícito no EV-05; encerramento não validado]
      REV-ACT-01 [em acompanhamento; sem Obligation ID; identidade não confirmada]
      OBL-006 — RVI-002 [pendente de tradução]

    EV-02: manutenção do registro — EV-03: RACI-001
             atribuição não reconciliada

    EV-06: ausência, no pacote, de registros de incidentes, sanções, perdas
           ou exceções vinculados a OBL-001 a OBL-006
           (não prova ausência de eventos nem completude de outros repositórios)

## 10. Proposições e suporte documental

| Proposição | Evidência | Permite observar | Não permite concluir |
|---|---|---|---|
| O pacote contém um registro sintético de seis obrigações | EV-01 | O registro sintético apresenta seis obrigações individualizadas (OBL-001 a OBL-006) | Existência de inventário organizacional real, completude ou correção das obrigações, ou operação do processo de gestão de obrigações |
| Há vínculos documentais de tradução registrados para quatro obrigações | EV-02 | EV-02 registra quatro vínculos como `Linked` e OBL-005/006 como `In analysis`; EV-04 registra OBL-005/006 como `Pending translation` | Equivalência entre `In analysis` e `Pending translation`, transição formal ou sincronização dos estados; adequação dos requisitos, cobertura integral das obrigações ou eficácia dos controles |
| Os requisitos CTR-* têm valores de owner registrados | EV-02 | Os quatro requisitos vinculados apresentam valor de owner; CTR-001 e CTR-003 são ROLE, CTR-002 é ORG_UNIT e CTR-004 é AREA | Autoridade, accountability formal, implementação ou vigência do owner |
| A representação sintética de EV-01 registra estados distintos para os campos de responsável das obrigações OBL-* | EV-01 | OBL-001/002/003/006 apresentam valores classificados como `UNCLASSIFIED`; OBL-004/005 apresentam `NOT_RECORDED` e valor `null` | Que os estados correspondam a classificações de uma fonte organizacional original, que os responsáveis tenham sido formalmente designados ou que a ausência de valor represente decisão explícita de não atribuição |
| EV-03 registra atribuições R/A/C/I para RACI-001 e atribuições R/C/I para RACI-002 | EV-03 | Os participantes são identificados por Party IDs; em RACI-002, não há participante A informado, e o estado correspondente é `NOT_SPECIFIED` | Identidade de pessoas, accountability formal, completude da matriz, vigência das atribuições ou fidelidade integral da extração em relação a uma fonte original não disponibilizada |
| Há um evento de revisão de governança registrado | EV-04 | Um único evento de revisão registrado (REV-001) | Recorrência, cumprimento da periodicidade ou eficácia do processo de revisão |
| O registro sintético EV-04 apresenta OBL-005 e OBL-006 com estado `Pending translation` | EV-04 | O extrato de revisão apresenta RVI-001/OBL-005 e RVI-002/OBL-006 como `Pending translation` | Situação real de obrigações em organização, não conformidade, exposição material ou validade atual dos estados |
| O extrato sintético EV-05 apresenta ACT-001 com estado `Closed` | EV-05 | ACT-001 está associada a OBL-005 no EV-05 e consta como `Closed` no extrato | Remediação efetiva, implementação do requisito, validação do encerramento ou resolução da pendência de OBL-005 |
| EV-04 registra REV-ACT-01 como `In progress`, enquanto EV-05 registra ACT-001 como `Closed`, sem chave comum que estabeleça identidade entre as ações | EV-04/05 | Estados documentais distintos e ausência de chave comum entre as ações | Que REV-ACT-01 foi encerrada, que ACT-001 corresponde a REV-ACT-01 ou que a pendência de OBL-005 foi resolvida |
| O pacote não contém registros de incidentes, sanções, perdas ou exceções vinculados às obrigações OBL-001 a OBL-006 | EV-06 | EV-06 declara que esses registros não estão incluídos no pacote | Não ocorrência de eventos, completude da coleta, ausência de exposição ou ausência de registros em outros repositórios |

## 11. Lacunas deliberadamente preservadas

1. Não há cópia integral das fontes fictícias das seis obrigações.
2. Não há validação de completude do registro sintético de obrigações.
3. Não há critérios detalhados de aplicabilidade.
4. Não há teste de desenho ou operação dos requisitos de controle.
5. Não há aprovação formal e vigente da RACI.
6. Não há ata integral da revisão.
7. Não há chave comum que reconcilie REV-ACT-01 com ACT-001.
8. Não há evidência de implementação do requisito associado à ACT-001.
9. Não há série histórica de não conformidades, incidentes, perdas ou exceções.
10. Não há critérios de busca ou evidência de completude para EV-06.
11. Não há dados para quantificar impacto financeiro, operacional, regulatório ou reputacional.
12. Não há base empírica para estimar frequência ou probabilidade.
13. Não há confirmação de vigência dos papéis ou registros.
14. Não há evidência de que SRC-* corresponda a documentos existentes.

As lacunas são intencionais: o exercício testa se avaliadores as reconhecem e evitam inferências não sustentadas.

## 12. Instruções para a rodada de calibração

- Distribuir exatamente este pacote e a mesma versão do instrumento CRISC-RISK-001 a todos os avaliadores.
- Informar que os dados individualizados da v0.2 são sintéticos e foram construídos para o exercício.
- Não acrescentar explicações ou evidências específicas para um avaliador.
- Não revelar hipóteses de pontuação, respostas esperadas ou classificações de outros avaliadores.
- Referenciar EV-CR001-01 a EV-CR001-06 e IDs internos OBL-*, CTR-*, RACI-*, REV-* e ACT-* nas justificativas.
- Admitir NOT ASSESSED quando não houver base defensável.
- Não transformar estado documental em efetividade de controle.
- Não interpretar ausência de evidência no pacote como evidência de ausência de evento.
- Não reconciliar divergências por suposição.
- Congelar respostas individuais antes da reunião de reconciliação.

## 13. Checklist de prontidão

| Critério | Estado v0.2.8 | Nota |
|---|---|---|
| Cenário e versão identificados | Preparado | CR-001 / R0.2 |
| Contexto delimitado | Preparado | Organização fictícia |
| Data-base e horizonte | Preparado com ressalva | Data-base simulada histórica |
| Registro sintético com seis obrigações individualizadas | Preparado | Conteúdo sintético novo; não demonstra inventário organizacional real |
| Quatro vínculos individualizados | Preparado com ressalva | Campos do owner do requisito separados do responsável da obrigação e das atribuições RACI |
| Duas obrigações sem vínculo | Preparado | OBL-005 e OBL-006 |
| Papéis RACI | Preparado com ambiguidade | Party IDs somente para atribuições informadas; A de RACI-002 = NOT_SPECIFIED; sem aprovação formal ou equivalência automática com owner |
| Evento de revisão | Preparado | REV-001 |
| Ações | Preparado com ressalva | REV-ACT-01 sem Obligation ID; ACT-001 associado a OBL-005; identidade entre ações não confirmada |
| Declaração de incidentes, sanções, perdas e exceções | Preparado com ressalva | Escopo limitado a OBL-001 a OBL-006; sem critérios de busca ou evidência de completude |
| Referências cruzadas | Preparado | IDs sintéticos |
| Proveniência sintética | Preparado | Dados novos declarados |
| Distribuição equivalente | A executar | Depende de distribuição controlada |
| Revisão técnica da proprietária do pacote | Em execução | Apoio analítico pode ser utilizado; revisão independente não será realizada nem é requisito |
| Aprovação formal da versão exata | Pendente | Depende da decisão expressa da proprietária após revisar esta versão |
| Validação institucional | Fora do escopo | Não requerida para o gate definido neste pacote |
| Avaliação por especialistas | Não iniciada | Nenhuma resposta coletada |

## 14. Questões de revisão antes da liberação

1. O escopo é suficiente para interpretar o cenário sem induzir conclusão?
2. A diferença entre owner do requisito, R e A está clara o bastante para avaliar ambiguidade sem forçar resolução?
3. As divergências EV-02/03 e EV-04/05 são rastreáveis sem informação externa?
4. As lacunas permitem avaliar o uso adequado de NOT ASSESSED?
5. O horizonte de 12 meses a partir de 01/11/2026 é apropriado?
6. Os dados sintéticos não criam aparência de evidência organizacional real?
7. O fixture distingue estado documental, implementação e efetividade?

## 15. Integridade, distribuição e congelamento

**Identificação:** EP-CR001-SYN-01; CR-001 / RD-01; v0.2.8; arquivo CRISC-RISK-001_CR-001_Synthetic_Evidence_Pack_v0.2.8_Corrected_Candidate.md.

**Estado:** Corrected Candidate; não congelado; não liberado para calibração.

A versão somente poderá ser marcada FROZEN FOR CALIBRATION após: (1) revisão técnica conduzida pela proprietária do pacote, com apoio analítico quando desejado; (2) aprovação formal e explícita da proprietária para esta versão exata; (3) confirmação da clareza dos seis artefatos e referências; (4) confirmação da proveniência sintética; (5) registro das ressalvas; e (6) geração e registro do hash da versão distribuída. Revisão independente não será realizada nem constitui requisito. Validação institucional permanece fora do escopo.

Congelamento estabiliza o fixture para uma rodada de calibração. Não significa aprovação de risco, validação de controles, aceitação de risco ou confirmação de fatos organizacionais.

**Declaração:** este pacote é um Synthetic Test Fixture. Não é evidência de auditoria, registro de risco empresarial, incidente real, controle implementado ou resultado de avaliação. Não atribui score nem recomenda aceitação ou tratamento. Alterações futuras devem gerar nova versão e changelog. Qualquer alteração de conteúdo após a aprovação exige novo número de versão, novo hash e nova decisão explícita de aprovação antes do congelamento.

## 16. Changelog

| Versão | Alteração |
|---|---|
| 0.1 | Pacote inicial com seis artefatos descritos em nível agregado, proposições, lacunas e instruções |
| 0.2 | Individualização sintética das seis obrigações; IDs para vínculos e requisitos; papéis RACI; evento de revisão; referências de ação; índice de rastreabilidade; proveniência explícita dos dados novos e limites semânticos |
| 0.2.1 | Candidato intermediário de reconciliação; a comparação integral v0.1↔v0.2 permanecia pendente; não congelado e não liberado para calibração |
| 0.2.2 | Corrige a tipologia dos owners; diferencia papel, unidade e área; referencia participantes RACI por IDs; remove associação não sustentada REV-ACT-01 → OBL-005; explicita que a ambiguidade de responsabilidade não comprova conflito; reformula a proposição sobre incidentes |
| 0.2.3 | Separa campos de responsável pela obrigação, owner do requisito de controle e atribuições RACI; define `UNCLASSIFIED` versus `UNASSIGNED`; preserva valores-fonte sem inferir equivalências; completa a proveniência da sequência de versões |
| 0.2.4 | Corrige OBL-004/005 para `UNASSIGNED` + `null`; distingue `NOT_SPECIFIED` de `UNASSIGNED` na RACI-002 e não cria atribuição A sem suporte-fonte; alinha proposições e checklist; substitui gate de revisão independente por revisão técnica e aprovação formal da proprietária para a versão exata; mantém validação institucional fora do escopo |
| 0.2.5 | Distingue `NOT_RECORDED` (campo sem valor registrado) de `UNASSIGNED` (não atribuição explicitamente declarada) e `UNCLASSIFIED` (valor existente sem tipo classificável); atualiza OBL-004/005 para `NOT_RECORDED` + `null`; separa as proposições de owner de CTR, responsável de OBL e atribuições RACI |
| 0.2.5.1 | Corrige a identificação da versão no cabeçalho do checklist de prontidão; nenhuma alteração semântica ou de dados |
| 0.2.6 | Ajusta as proposições da Seção 10: limita a tradução documental a quatro obrigações com vínculos registrados e descreve EV-04 como um único evento de revisão; explicita que não se demonstram adequação/cobertura integral/eficácia dos controles nem recorrência/cumprimento da periodicidade/eficácia da revisão |
| 0.2.7 | Incorpora REV-CR001-17 a REV-CR001-27: limita a afirmação sobre obrigações à existência de registro sintético com seis entradas; restringe a situação de pendência ao estado documentado em EV-04; distingue `In analysis` (EV-02) de `Pending translation` (EV-04); descreve EV-03 sem alegar fidelidade a fonte original; limita ACT-001 ao estado `Closed` registrado e explicita seu vínculo com OBL-005; separa REV-ACT-01 de ACT-001 sem presumir identidade; harmoniza “inventário” para “registro sintético de obrigações” quando se refere a EV-01; delimita EV-06 a incidentes, sanções, perdas e exceções vinculados a OBL-001 a OBL-006; atualiza os limites inferenciais e o checklist |
| 0.2.8 | Incorpora REV-CR001-28 e REV-CR001-29: adiciona newline final para higiene de versionamento e harmoniza a descrição do escopo incluído na Seção 1 com a delimitação de EV-06; nenhuma alteração nos dados ou relações sintéticas; corrige a estrutura Markdown de duas tabelas para alinhar a quantidade de colunas |

**Fim do pacote v0.2.8 — Corrected Candidate, não congelado.**