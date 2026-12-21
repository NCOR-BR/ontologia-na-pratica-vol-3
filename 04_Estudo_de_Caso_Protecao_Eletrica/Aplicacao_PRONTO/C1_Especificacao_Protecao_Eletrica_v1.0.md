# C1 — Especificação do projeto: proteção elétrica

PRONTO 2.0, I.a–I.d (Capítulos 5 e 14, §§ 14.1–14.2 e 14.6). Versão didática 1.0, 21/12/2026.

| Campo | Registro |
|---|---|
| Projeto | Ontologia didática de proteção e manobra elétrica |
| Necessidade (I.a) | Distinguir equipamentos, funções e processos envolvidos na atuação da proteção, evitando que terminologia técnica ou categorias patrimoniais determinem automaticamente as entidades representadas. |
| Objetivo (I.b) | Representar os principais tipos de equipamentos de proteção e manobra de circuitos de distribuição, suas funções e participação em processos de proteção; permitir consultas sobre o envolvimento dos equipamentos em episódios. |
| Escopo | Equipamentos selecionados (disjuntor, chave seccionadora convencional, relé), funções, processos de detecção e interrupção e localização em subestação. |
| Fora do escopo | Cálculos elétricos, projetos executivos, ajustes, coordenação detalhada da proteção, controle patrimonial, requisitos regulatórios específicos, diagnóstico automático de faltas, recomendação de manobras e avaliação da eficácia operacional. |
| Usuários | Especialista em proteção elétrica; analista de sistemas de informação do setor elétrico. |
| Artefato esperado | Ontologia OWL com conceitos, relações reutilizadas, definições e cenário de teste; versão implementada 0.1.0. |
| Metadados | Identificador estável de ontologia e entidades próprias; descrição, versão, rótulos e definições em português quando pertinentes; proveniência das decisões; preservação de IRIs e metadados reutilizados. IRIs example.org ainda provisórios. |
| Estado (I.d) | Especificação consolidada para o estudo didático do livro; validação externa por interessados do domínio não realizada. Condições definitivas de publicação da ontologia permanecem pendentes. |

## Usos pretendidos e requisitos de consulta (I.b–I.c)

Os vínculos abaixo são uma organização didática retrospectiva dos usos do § 14.2 e do catálogo vigente, não uma nova especificação de requisitos de um projeto real. A coluna QC remete às formulações integrais do [catálogo](../Questoes_de_Competencia/Questoes_de_Competencia.md).

| Uso definido no livro | Requisito operacional | QC vinculadas |
|---|---|---|
| U1 — Consulta sobre equipamentos e funções | Identificar equipamentos, funções atribuídas, processos que realizam funções e localização em subestação. | QC1, QC2, QC3, QC5 |
| U2 — Representação de episódios de proteção | Recuperar processos e equipamentos participantes de uma ocorrência e distinguir detecção de interrupção. | QC1, QC4, QC6, QC7 |
| U3 — Inferência e classificação | Investigar a classificação de equipamentos segundo suas funções, quando houver fundamentação ontológica. | QC8 (parcial) |

### Registro da revisão de escopo

| Questão | Formulação / encaminhamento |
|---|---|
| QC1 inicial | Identificar quais equipamentos eram componentes de um sistema de proteção elétrica. |
| Problema | A informação sobre integração funcional não estabelece os limites nem a identidade de um todo material. |
| QC1 vigente | Quais equipamentos estão funcionalmente envolvidos em determinado episódio de atuação da proteção elétrica? |
| Decisão | Investigar participação nos processos do episódio; adiar a composição material do sistema. Ver C3, episódio RA-03. |
| Pendência | O problema mereológico original continua em aberto. A QC8 não foi integralmente atendida. |

## Critério de conferência da especificação

- Conferir se as oito QC vigentes estão associadas aos usos e se o cenário de teste permite investigar cada uma.
- Distinguir questões atendidas, parcialmente atendidas e não examinadas pelos testes registrados no Capítulo 16.
- A aprovação didática da especificação não equivale à validação da demanda de um projeto industrial.

**Referências de trabalho:** Cap. 14, Quadro 14.1; [catálogo de questões](../Questoes_de_Competencia/Questoes_de_Competencia.md); [ontologia 0.1.0](../Ontologia_Principal/protecao-eletrica-0.1.0.owl). Resultados e reservas: Cap. 16.
