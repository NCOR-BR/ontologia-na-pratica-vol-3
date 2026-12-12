# Lote OWL — capítulos 12 e 13 (v0.2)

Protégé 5.6.9 / HermiT 1.4.3.456. Abra um arquivo por vez, feche os anteriores (mesmo IRI), selecione HermiT e inicie o reasoner. Em DL Query marque Instances e use o autocomplete se o prefixo não for reconhecido. Não execute consultas em estados inconsistentes. Resultados esperados são previsões; a execução L01–L17 foi confirmada pelo autor, sem logs individuais completos. Não salve alterações sobre a base.

Os estados reproduzem a progressão dos manuscritos; não são extensões cumulativas da base congelada. Todos usam o mesmo namespace, sem importações. Os estados de recuperação são os próprios arquivos consistentes anteriores.

## Testes

### L01 — 12-01: `laboratorio.owl`

- Procedimento: Active Ontology: conferir IRI, prefixo, rótulo; salvar e reabrir.
- Esperado: Nenhuma classe própria; consistente; conferir persistência do prefixo.
- Observado: resultado esperado confirmado pelo autor (relato global).
- Situação: aprovado pelo autor.

### L02 — 13-01: `exp-13-01.owl`

- Procedimento: Em Individuals by Class, selecione Disjuntor e confira DJ01 e DJ02. Inicie HermiT. Em DL Query, marque Instances e consulte `lab:EquipamentoDeManobraEletrica`; nenhuma instância deve ser recuperada.
- Esperado: DJ01/DJ02: Disjuntor; nenhum indivíduo inferido na classe consultada.
- Observado: resultado esperado confirmado pelo autor (relato global).
- Situação: aprovado pelo autor.

### L03 — 13-02: `exp-13-02.owl`

- Procedimento: DL Query lab:EquipamentoDeManobraEletrica; lab:Equipamento; lab:EquipamentoEletrico; lab:ArtefatoMaterial.
- Esperado: DJ01 e DJ02 em todas; recíproca não decorre.
- Observado: resultado esperado confirmado pelo autor (relato global).
- Situação: aprovado pelo autor.

### L04 — 13-03a: `exp-13-03a.owl`

- Procedimento: DL Query lab:CircuitBreaker; conferir Equivalent To.
- Esperado: DJ01 e DJ02; consistente.
- Observado: resultado esperado confirmado pelo autor (relato global).
- Situação: aprovado pelo autor.

### L05 — 13-03b: `exp-13-03b-consistente.owl`

- Procedimento: HermiT; conferir Disjoint With.
- Esperado: Consistente.
- Observado: resultado esperado confirmado pelo autor (relato global).
- Situação: aprovado pelo autor.

### L06 — 13-03b: `exp-13-03b-inconsistente.owl`

- Procedimento: HermiT: iniciar; não consultar instâncias.
- Esperado: Inconsistente; reabrir estado consistente para recuperar.
- Observado: resultado esperado confirmado pelo autor (relato global).
- Situação: aprovado pelo autor.

### L07 — 13-04: `exp-13-04-sem-subpropriedade.owl`

- Procedimento: DL Query lab:localizadoEm value lab:SE01.
- Esperado: Somente DJ01; DJ02 ainda não decorre.
- Observado: resultado esperado confirmado pelo autor (relato global).
- Situação: aprovado pelo autor.

### L08 — 13-04: `exp-13-04.owl`

- Procedimento: DL Query lab:localizadoEm value lab:SE01; lab:instaladoEm value lab:SE01; not (lab:localizadoEm value lab:SE02).
- Esperado: DJ01/DJ02; DJ02; DJ01, respectivamente.
- Observado: resultado esperado confirmado pelo autor (relato global).
- Situação: aprovado pelo autor.

### L09 — 13-05a: `exp-13-05a.owl`

- Procedimento: DL Query lab:ArtefatoMaterial; lab:Processo; lab:EquipamentoEletrico.
- Esperado: DJ01/DJ02/A01; P01; DJ01/DJ02, respectivamente.
- Observado: resultado esperado confirmado pelo autor (relato global).
- Situação: aprovado pelo autor.

### L10 — 13-05b: `exp-13-05b-dominio-multiplo.owl`

- Procedimento: DL Query lab:EquipamentoEletrico; depois reabrir 13-05a.
- Esperado: DJ01/DJ02/A01; após retorno, A01 deixa de ser consequência.
- Observado: resultado esperado confirmado pelo autor (relato global).
- Situação: aprovado pelo autor.

### L11 — 13-05b: `exp-13-05b-inconsistente-A01.owl`

- Procedimento: HermiT: iniciar.
- Esperado: Inconsistente (quadro de apoio 5).
- Observado: resultado esperado confirmado pelo autor (relato global).
- Situação: aprovado pelo autor.

### L12 — 13-05b: `exp-13-05b-inconsistente-P01.owl`

- Procedimento: HermiT: iniciar.
- Esperado: Inconsistente (P01 como sujeito; alvo P01 escolhido para não introduzir indivíduo adicional).
- Observado: resultado esperado confirmado pelo autor (relato global).
- Situação: aprovado pelo autor.

### L13 — 13-06a: `exp-13-06a.owl`

- Procedimento: Execute separadamente `lab:numeroDeSerie value "DJ-001"` e `not (lab:numeroDeSerie value "DJ-002")` em DL Query. Depois, em Individuals by Class, selecione Disjuntor e clique em DJ01; confira Negative data property assertions.
- Esperado: DJ01 nas duas; negativa explícita visível.
- Observado: resultado esperado confirmado pelo autor (relato global).
- Situação: aprovado pelo autor.

### L14 — 13-06a: `exp-13-06a-mesmo-literal.owl`

- Procedimento: DL Query lab:numeroDeSerie value "DJ-001"; {lab:DJ01}.
- Esperado: DJ01/DJ02 na primeira; somente DJ01 na segunda; identidade não decorre.
- Observado: resultado esperado confirmado pelo autor (relato global).
- Situação: aprovado pelo autor.

### L15 — 13-06b: `exp-13-06b-identidade.owl`

- Procedimento: DL Query {lab:DJ01}; lab:Disjuntor; conferir Same Individual As.
- Esperado: DJ01 e DisjuntorPrincipal designam a mesma entidade; DJ02 também é Disjuntor.
- Observado: resultado esperado confirmado pelo autor (relato global).
- Situação: aprovado pelo autor.

### L16 — 13-06b: `exp-13-06b-diferenca.owl`

- Procedimento: HermiT; conferir Different Individuals; DL Query not {lab:DJ01}.
- Esperado: Consistente; DJ02 necessariamente distinto de DJ01.
- Observado: resultado esperado confirmado pelo autor (relato global).
- Situação: aprovado pelo autor.

### L17 — 13-06b: `exp-13-06b-inconsistente.owl`

- Procedimento: HermiT: iniciar; reabrir 13-06b-diferenca.
- Esperado: Inconsistente; recuperação ao reabrir estado consistente.
- Observado: resultado esperado confirmado pelo autor (relato global).
- Situação: aprovado pelo autor.

## Capturas — roteiro separado

Todas recebidas e incorporadas. Os arquivos a/b de 13.23 foram compostos em fig13-23.png. Não repetir as capturas.

- `fig12-04.png` — `laboratorio.owl` — Active Ontology — janela inicial.
- `fig12-05.png` — `laboratorio-base.owl` — Active Ontology — métricas e prefixos.
- `fig12-06.png` — `laboratorio-base.owl` — Classes / Disjuntor.
- `fig12-07.png` — `laboratorio-base.owl` — Object Properties / participaDeProcesso.
- `fig12-08.png` — `laboratorio-base.owl` — Data Properties / numeroDeSerie.
- `fig12-09.png` — `laboratorio-base.owl` — Individuals by Class / Disjuntor / DJ01 / asserções.
- `fig12-10a.png` — `exp-13-01.owl` — Preferences / Renderer.
- `fig12-10b.png` — `exp-13-01.owl` — Renderer / Configure / idiomas.
- `fig12-11.png` — `laboratorio-base.owl` — Menu Reasoner.
- `fig12-14.png` — `laboratorio.owl` — Assistente de importação; cancelar sem importar.
- `fig13-02.png` — `exp-13-01.owl` — Classes / ChaveSeccionadoraConvencional / edição de rdfs:label.
- `fig13-06.png` — `exp-13-02.owl` — Classes / Disjuntor / SubClass Of.
- `fig13-07.png` — `exp-13-02.owl` — DL Query: `lab:EquipamentoDeManobraEletrica` / Instances.
- `fig13-10.png` — `exp-13-03a.owl` — Classes / CircuitBreaker / Equivalent To.
- `fig13-12.png` — `exp-13-03b-consistente.owl` — Classes / ArtefatoMaterial / Disjoint With.
- `fig13-14.png` — `exp-13-04.owl` — Object Properties / localizadoEm.
- `fig13-18.png` — `exp-13-04.owl` — Individuals by Class / DJ01 / Negative object property assertions.
- `fig13-20.png` — `exp-13-04.owl` — Object Properties / instaladoEm / SubProperty Of.
- `fig13-23a.png` — `exp-13-05a.owl` — DL Query: `lab:ArtefatoMaterial` / Instances.
- `fig13-23b.png` — `exp-13-05a.owl` — DL Query: `lab:Processo` / Instances.
- `fig13-27.png` — `exp-13-06a.owl` — Data Properties / numeroDeSerie / Domains e Ranges.
- `fig13-30.png` — `exp-13-06b-identidade.owl` — Individuals by Class / DisjuntorPrincipal / Same Individual As.
- `fig13-32.png` — `exp-13-06b-diferenca.owl` — Individuals by Class / DJ02 / Different Individuals.

## Limites

Testes confirmados pelo autor; sem execução independente ou logs integrais. Nenhum OWL alterado. Revisão gráfica para impressão e revisão transversal pendentes.
