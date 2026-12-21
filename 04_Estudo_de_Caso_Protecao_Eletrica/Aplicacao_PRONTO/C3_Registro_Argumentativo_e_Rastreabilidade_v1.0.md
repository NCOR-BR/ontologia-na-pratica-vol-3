# C3 — Registro argumentativo e rastreabilidade ontológica

PRONTO 2.0, III.a–III.b, V.b e VIII.a (Capítulos 7, 8 e 11; §§ 14.4–14.5, 15.1–15.5, 16.6 e 17.5). Versão didática 1.0, 21/12/2026.

Três decisões do estudo de caso, recuperáveis pelas perguntas do § 11.1. As evidências históricas são resumidas a partir das caracterizações apresentadas no livro: não se reproduzem documentos internos, nomes de colaboradores ou transcrições. A interpretação e a comparação de alternativas constituem reconstrução didática fundamentada; a ordem das fichas não representa uma cronologia de reuniões.

## RA-01 — Disjuntor: identificação de um tipo de artefato

| Pergunta | Registro |
|---|---|
| Informação considerada | Cap. 14, §§ 14.4–14.5, Quadro 14.2: caracterizações históricas divergentes, uma com a expressão “interrupção de picos de energia”, outra que distingue estabelecer/interromper corrente em condições normais e anormais. MCPSE, código 210, pp. 53–54, conforme § 14.3: categoria patrimonial inclui certos módulos associados. |
| Interpretação | O tipo de artefato é delimitado por sua função projetada, não pela ocorrência presente de uma operação nem pela categoria de cadastro. |
| Alternativas | Identificar todo equipamento capaz de interromper corrente como disjuntor (sobreinclusão); caracterizar pelo uso em um processo específico (confunde uso e identidade); identificar pelo gênero de equipamento de manobra e pela diferença específica funcional. |
| Exame | Quadro 15.4: disjuntor convencional e temporariamente defeituoso — incluídos; seccionadora convencional e interruptora sob carga convencional — excluídas; religador automático — caso-limite. Avaliação argumentativa preliminar, não ensaio físico. |
| Decisão vigente | Preservar Disjuntor como subclasse de Equipamento de manobra elétrica, com a definição textual vigente. Não acrescentar equivalência ou alinhamento específico de disjuntor externo a partir de semelhança de rótulos. |
| Expressão | ONP_000002 SubClassOf ONP_000001; skos:definition em ONP_000002. Ver C4, CO-01. |
| Lacuna | Não reconstruída a cronologia integral das contribuições. Não demonstrada inclusão universal de religadores; definição não validada externamente. |

## RA-02 — Relé de proteção: gênero e diferença específica

| Pergunta | Registro |
|---|---|
| Informação considerada | Cap. 14, §§ 14.4–14.5, Quadro 14.3: caracterizações históricas de relé tratam de monitoramento, comando e atuação sobre circuitos. Não está estabelecida uma definição histórica aprovada para o termo especializado relé de proteção. |
| Interpretação | Distinguir relé que detecta e inicia ações de controle e disjuntor que interrompe corrente. Nem todo relé elétrico é de proteção; a integração funcional não basta para identificar o tipo. |
| Alternativas | Classificar todo relé usado em proteção como relé de proteção; classificar pelo nome comercial; exigir gênero Relé elétrico e função projetada de detecção e iniciação de ações de proteção. |
| Exame | Relé digital multifuncional de proteção pode satisfazer ambos os critérios; relé auxiliar convencional não os satisfaz no exemplo. Controlador multifuncional com funções de proteção configuráveis fica indeterminado sem caracterização técnica do gênero. |
| Decisão vigente | Preservar Relé de proteção como subclasse de Relé elétrico, com as definições aprovadas no estudo didático. Não introduzir classe ou axioma para resolver artificialmente o caso-limite. |
| Expressão | ONP_000005 SubClassOf ONP_000004; skos:definition nas duas classes. Conferir as definições no arquivo OWL 0.1.0 (Quadro 15.5). |
| Lacuna | A presença de funções não produz por si só classificação automática OWL; QC8 parcial. Validação especializada pendente. |

## RA-03 — Sistema de proteção: suspensão de um compromisso

| Pergunta | Registro |
|---|---|
| Informação considerada | § 14.2: QC1 originalmente interrogava a composição do sistema; § 14.3: categoria patrimonial de sistema de proteção, medição e automação admite equipamentos, acessórios e software dedicado; §§ 15.2 e 15.4: alternativas de modelagem da composição e integração. |
| Interpretação | Uma unidade de cadastro ou integração funcional não demonstra a existência de um objeto ou agregado material com fronteiras e identidade estabelecidas. |
| Alternativas | Criar classe de sistema como object; criá-la como object aggregate e associar componentes; suspender a classificação material e representar participação dos equipamentos em processos do episódio. |
| Exame | A substituição de componente suscita questão não resolvida de identidade do sistema. A ligação funcional entre equipamentos não implica relação mereológica. A QC1 funcional pode ser investigada sem afirmar um todo material. |
| Decisão vigente | Não introduzir a classe Sistema de proteção elétrica na versão 0.1.0. Reformular QC1 para envolvimento funcional em episódio e manter a questão mereológica em reserva. |
| Expressão | ONP_000006 (Episódio de atuação da proteção); ONP_000007 e ONP_000008; relações BFO de participação e partes de ocorrentes no cenário. Não há axioma afirmando que um equipamento seja parte material de um sistema. Ver C4, CO-02. |
| Lacuna | Identidade e limites materiais do sistema ainda não estabelecidos; suspender não significa excluir a existência de sistemas materiais. |

## Matriz de ligações

| Registro | Evidência pública | Interpretação / teste | Decisão | Artefato e localização | Controle futuro |
|---|---|---|---|---|---|
| RA-01 | C2 AQ-01–AQ-04; Quadro 14.2 | C2 ficha do disjuntor; Quadro 15.4 | Tipo por função projetada; gênero de manobra | OWL principal ONP_000002, ONP_000001; C4 CO-01 | Reexaminar se nova evidência resolve o caso religador. |
| RA-02 | C2 AQ-05; Quadro 14.3 | Contraste relé auxiliar/controlador; Quadro 15.5 | Preservar gênero e diferença específica | OWL principal ONP_000004 e ONP_000005 | Reexaminar caso-limite e critérios de classificação da QC8. |
| RA-03 | C1 revisão da QC1; C2 AQ-06; §§ 14.2–14.3 | Comparação de compromisso material com participação | Não criar classe material; QC1 funcional | Catálogo QC1; OWL principal ONP_000006–000008; cenário de teste; C4 CO-02 | Pedir evidências de identidade e fronteiras antes de alterar escopo/OWL. |

**Referências verificáveis:** [C1](C1_Especificacao_Protecao_Eletrica_v1.0.md), [questões de competência](../Questoes_de_Competencia/Questoes_de_Competencia.md), [OWL principal](../Ontologia_Principal/protecao-eletrica-0.1.0.owl), [cenário ampliado](../Cenarios_de_Teste/protecao-eletrica-teste-01.owl), Capítulos 14–17. Prefixo ONP: https://example.org/ontologia-na-pratica/protecao-eletrica#.

A adequação documental e as decisões já implementadas não implicam validação técnica externa. Quando houver solicitação de mudança, vincule-a ao registro RA correspondente, compare a evidência nova com a anterior e registre as consequências e testes necessários (Cap. 17).
