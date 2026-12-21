# Estudo de caso — proteção elétrica (acervo v1.2)
Capítulos 14–16 da edição compacta (17–19 da edição integral v0.7). Estudo inspirado em projeto anterior, modificado e complementado para fins didáticos. A governança é discutida no Capítulo 17 compacto.

## Arquivos OWL
- `protecao-eletrica-0.1.0.owl`: ontologia principal, preservada.
- `protecao-eletrica-teste-01.owl`: cenário ampliado preservado, com DeteccaoEtapa_01 (11 indivíduos, 13 afirmações diretas de propriedades de objeto).
- `protecao-eletrica-teste-01-inicial-corrigido-reconstruido.owl`: reconstrução estrutural do cenário inicial corrigido (10 indivíduos, 12 afirmações diretas de propriedades de objeto), feita a partir do ampliado. Consulte os Quadros 16.1 e 16.2 do livro.

Os arquivos de teste são estados alternativos do mesmo cenário; não os importe nem os abra como componentes de uma única ontologia de testes. Preservam os IRIs dos indivíduos e o IRI da ontologia de testes, com versionIRI provisório específico para a reconstrução. Trabalhe em cópias e abra um estado por vez.

A ontologia principal importa Facility Ontology (CCO 2.2, IRI https://www.commoncoreontologies.org/2026-08-13/FacilityOntology), com dependências BFO/CCO. O teste importa a versão https://example.org/ontologia-na-pratica/protecao-eletrica/releases/0.1.0. Os IRIs example.org são provisórios. Os catálogos XML relativos apontam para a ontologia principal e as dependências BFO/CCO incluídas. Preserve a estrutura extraída e confira a resolução local das importações antes de iniciar os testes.

O catálogo QC segue o Quadro 14.1; resultados e limites no Capítulo 16. A conferência desta versão é estrutural, não nova execução de raciocinador. Não foram reexecutadas as consultas afetadas pela ampliação. QC8 permanece parcialmente atendida; validação externa especializada, documentação técnica definitiva, IRI persistente, licença e condições de publicação permanecem pendentes.

## Navegação
- [Ontologia principal](Ontologia_Principal/protecao-eletrica-0.1.0.owl)
- [Cenário ampliado](Cenarios_de_Teste/protecao-eletrica-teste-01.owl)
- [Cenário inicial reconstruído](Cenarios_de_Teste/protecao-eletrica-teste-01-inicial-corrigido-reconstruido.owl)
- [Questões](Questoes_de_Competencia/Questoes_de_Competencia.md)

## Aplicação da metodologia — exemplos preenchidos (v1.2)

- C1 — [Especificação preenchida](Aplicacao_PRONTO/C1_Especificacao_Protecao_Eletrica_v1.0.md)
- C2 — [Registro de aquisição preenchido (seis evidências e ficha individual)](Aplicacao_PRONTO/C2_Registro_Aquisicao_Preenchido_v1.0.xlsx)
- C2 — [Ficha de avaliação da definição do disjuntor](Aplicacao_PRONTO/C2_Ficha_Definicao_Disjuntor_v1.0.docx)
- C3 — [Registro argumentativo e matriz de rastreabilidade (três decisões)](Aplicacao_PRONTO/C3_Registro_Argumentativo_e_Rastreabilidade_v1.0.md)
- C4 — [Relatório de compromissos ontológicos (duas fichas)](Aplicacao_PRONTO/C4_Relatorio_Compromissos_Preenchido_v1.0.docx)

Os seis modelos genéricos continuam disponíveis no acervo de instrumentos metodológicos. Os exemplos são retrospectivos, baseados no livro e nos arquivos publicados; não há novas entrevistas, testes ou validação externa.
