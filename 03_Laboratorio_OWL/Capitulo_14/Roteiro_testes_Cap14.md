# Capítulo 14 — Roteiro de testes v0.3

Protégé 5.6.9; HermiT 1.4.3.456. Resultados esperados abaixo foram confirmados globalmente pelo autor no lote corrigido v0.2, em 26/11/2026; sem logs completos ou execução independente.

Abra um arquivo por vez (mesmo IRI), inicie HermiT e confira consistência. Em cada consulta marque Instances; use autocomplete se o prefixo não for reconhecido. Não altere nem salve sobre a base. Em arquivos inconsistentes não execute DL Query; feche e reabra a variante consistente indicada. Não faça capturas nesta rodada.

**Histórico:** falha inicial de T14-01 na v0.1; serialização corrigida na v0.2 e testes concluídos.

## T14-01 — Interseção, união e complemento
Arquivo: `exp-14-01.owl`.

Esperado: ontologia consistente e classes próprias satisfatíveis.

Consulta: `lab:Disjuntor and lab:EquipamentoEletrico`.
Esperado: DJ01, DJ02.

Consulta: `lab:ArtefatoMaterial and lab:EquipamentoEletrico`.
Esperado: DJ01, DJ02.

Consulta: `lab:Disjuntor or lab:ChaveSeccionadoraConvencional`.
Esperado: DJ01, DJ02, CS01.

Consulta: `not lab:Processo`.
Esperado: DJ01, DJ02; U01 não retornado.

Consulta: `lab:Equipamento and (lab:Disjuntor or lab:ChaveSeccionadoraConvencional)`.
Esperado: DJ01, DJ02, CS01.

Consulta: `(lab:Equipamento and lab:Disjuntor) or lab:ChaveSeccionadoraConvencional`.
Esperado: DJ01, DJ02, CS01.

Observado: resultado esperado confirmado pelo autor (relato global).  
Situação: aprovado.

## T14-02 — Existência sem destino identificado
Arquivo: `exp-14-02.owl`.

Esperado: ontologia consistente e classes próprias satisfatíveis.

Consulta: `lab:localizadoEm some lab:SubestacaoEletrica`.
Esperado: DJ01, DJ02, DJ03.

Consulta: `lab:instaladoEm some lab:SubestacaoEletrica`.
Esperado: DJ02, DJ03.

Consulta: `lab:instaladoEm value lab:SE01`.
Esperado: DJ02; DJ03 não retornado.
Confira em Individuals by Class → DJ03 que não existe asserção de instalação explícita.

Observado: resultado esperado confirmado pelo autor (relato global).  
Situação: aprovado.

## T14-03 — Negação da existência
Arquivo: `exp-14-02-inconsistente.owl`.

Esperado: inconsistência ao iniciar HermiT. Não interprete consultas. Feche e reabra `exp-14-02.owl` e confirme consistência.

Observado: resultado esperado confirmado pelo autor (relato global).  
Situação: aprovado.

## T14-04 — Restrição universal
Arquivo: `exp-14-03.owl`.

Esperado: ontologia consistente e classes próprias satisfatíveis.

Consulta: `lab:localizadoEm only lab:SubestacaoEletrica`.
Esperado: L01, L02.

Consulta: `lab:SubestacaoEletrica`.
Esperado: SE01, SE02, Destino01.

Consulta: `lab:localizadoEm some lab:SubestacaoEletrica`.
Esperado: DJ01, DJ02, L01; L02 não retornado.

Observado: resultado esperado confirmado pelo autor (relato global).  
Situação: aprovado.

## T14-05 — Existencial e universal combinadas
Arquivo: `exp-14-03-some-only.owl`.

Esperado: ontologia consistente e classes próprias satisfatíveis.

Consulta: `lab:localizadoEm some lab:SubestacaoEletrica`.
Esperado: DJ01, DJ02, L01, L02.

Consulta: `lab:localizadoEm only lab:SubestacaoEletrica`.
Esperado: L01, L02.

Observado: resultado esperado confirmado pelo autor (relato global).  
Situação: aprovado.

## T14-06 — Destino de classe disjunta
Arquivo: `exp-14-03-inconsistente.owl`.

Esperado: inconsistência ao iniciar HermiT. Não interprete consultas. Feche e reabra `exp-14-03.owl` e confirme consistência.

Observado: resultado esperado confirmado pelo autor (relato global).  
Situação: aprovado.

## T14-07 — Dois nomes sem diferença
Arquivo: `exp-14-04-min.owl`.

Esperado: ontologia consistente e classes próprias satisfatíveis.

Consulta: `lab:temModulo min 2 lab:Modulo`.
Esperado: Nenhuma instância; PN01 não retornado.

Observado: resultado esperado confirmado pelo autor (relato global).  
Situação: aprovado.

## T14-08 — Dois módulos distintos
Arquivo: `exp-14-04-min-diferenca.owl`.

Esperado: ontologia consistente e classes próprias satisfatíveis.

Consulta: `lab:temModulo min 2 lab:Modulo`.
Esperado: PN01.

Consulta: `lab:temModulo exactly 2 lab:Modulo`.
Esperado: Nenhuma instância.

Observado: resultado esperado confirmado pelo autor (relato global).  
Situação: aprovado.

## T14-09 — Máximo de um e identidade inferida
Arquivo: `exp-14-04-max.owl`.

Esperado: ontologia consistente e classes próprias satisfatíveis.

Consulta: `{lab:M01}`.
Esperado: M01 e M02 designam a mesma entidade; conferir nomes exibidos.

Consulta: `lab:temModulo max 1 lab:Modulo`.
Esperado: PN01.
Se DL Query agrupar nomes equivalentes, examine Same Individual As com inferências habilitadas; a variante inconsistente seguinte confirma o conflito com a diferença.

Observado: resultado esperado confirmado pelo autor (relato global).  
Situação: aprovado.

## T14-10 — Identidade e diferença incompatíveis
Arquivo: `exp-14-04-max-inconsistente.owl`.

Esperado: inconsistência ao iniciar HermiT. Não interprete consultas. Feche e reabra `exp-14-04-max.owl` e confirme consistência.

Observado: resultado esperado confirmado pelo autor (relato global).  
Situação: aprovado.

## T14-11 — Exata e mundo aberto
Arquivo: `exp-14-04-exact.owl`.

Esperado: ontologia consistente e classes próprias satisfatíveis.

Consulta: `lab:temModulo exactly 2 lab:Modulo`.
Esperado: PN02; PN03 não retornado.

Consulta: `lab:temModulo min 2 lab:Modulo`.
Esperado: PN02, PN03.

Consulta: `lab:temModulo max 2 lab:Modulo`.
Esperado: PN02; PN03 não retornado.

Observado: resultado esperado confirmado pelo autor (relato global).  
Situação: aprovado.

## T14-12 — Restrições de valor
Arquivo: `exp-14-05-value.owl`.

Esperado: ontologia consistente e classes próprias satisfatíveis.

Consulta: `lab:localizadoEm value lab:SE01`.
Esperado: DJ01, DJ02.

Consulta: `lab:numeroDeSerie value "DJ-001"`.
Esperado: DJ01.

Consulta: `lab:numeroDeSerie some xsd:string`.
Esperado: DJ01.

Observado: resultado esperado confirmado pelo autor (relato global).  
Situação: aprovado.

## T14-13 — Enumeração
Arquivo: `exp-14-05-enum.owl`.

Esperado: ontologia consistente e classes próprias satisfatíveis.

Consulta: `lab:SubestacaoSelecionadaParaEnsaio`.
Esperado: SE01, SE02.

Observado: resultado esperado confirmado pelo autor (relato global).  
Situação: aprovado.

## T14-14 — Terceiro nome sem identidade determinada
Arquivo: `exp-14-05-enum-membro.owl`.

Esperado: ontologia consistente e classes próprias satisfatíveis.

Consulta: `lab:SubestacaoSelecionadaParaEnsaio`.
Esperado: SE01, SE02, SE03.

Consulta: `{lab:SE01}`.
Esperado: SE01; SE03 não necessariamente idêntico a SE01.

Consulta: `{lab:SE02}`.
Esperado: SE02; SE03 não necessariamente idêntico a SE02.

Observado: resultado esperado confirmado pelo autor (relato global).  
Situação: aprovado.

## T14-15 — Identidade determinada
Arquivo: `exp-14-05-enum-identidade.owl`.

Esperado: ontologia consistente e classes próprias satisfatíveis.

Consulta: `{lab:SE02}`.
Esperado: SE02 e SE03 designam a mesma entidade; conferir nomes exibidos.
Se DL Query agrupar nomes equivalentes, examine Same Individual As com inferências habilitadas; a variante inconsistente seguinte confirma o conflito com a diferença.

Observado: resultado esperado confirmado pelo autor (relato global).  
Situação: aprovado.

## T14-16 — Terceiro nome distinto de ambos
Arquivo: `exp-14-05-enum-inconsistente.owl`.

Esperado: inconsistência ao iniciar HermiT. Não interprete consultas. Feche e reabra `exp-14-05-enum-identidade.owl` e confirme consistência.

Observado: resultado esperado confirmado pelo autor (relato global).  
Situação: aprovado.

## T14-17 — Condição necessária
Arquivo: `exp-14-06-necessary.owl`.

Esperado: ontologia consistente e classes próprias satisfatíveis.

Consulta: `lab:Disjuntor and (lab:instaladoEm some lab:SubestacaoEletrica)`.
Esperado: DJ02.

Consulta: `lab:DisjuntorInstaladoEmSubestacao`.
Esperado: Nenhuma instância.

Observado: resultado esperado confirmado pelo autor (relato global).  
Situação: aprovado.

## T14-18 — Condições necessárias e suficientes
Arquivo: `exp-14-06-equivalent.owl`.

Esperado: ontologia consistente e classes próprias satisfatíveis.

Consulta: `lab:Disjuntor and (lab:instaladoEm some lab:SubestacaoEletrica)`.
Esperado: DJ02.

Consulta: `lab:DisjuntorInstaladoEmSubestacao`.
Esperado: DJ02; DJ01 não retornado.

Observado: resultado esperado confirmado pelo autor (relato global).  
Situação: aprovado.

## T14-19 — Classificação de classes
Arquivo: `exp-14-06-classificacao.owl`.

Esperado: ontologia consistente e classes próprias satisfatíveis.

Consulta: `lab:DisjuntorInstaladoEmSubestacao`.
Esperado: DJ02.

Consulta: `lab:DisjuntorInstaladoEmSE01`.
Esperado: DJ02.
Em Classes, compare hierarquia afirmada e inferida: DisjuntorInstaladoEmSE01 deve aparecer sob DisjuntorInstaladoEmSubestacao na inferida; não há axioma direto entre elas.

Observado: resultado esperado confirmado pelo autor (relato global).  
Situação: aprovado.

## T14-20 — Combinação de condições (demonstração adicional da seção 14.6)
Arquivo: `exp-14-06-combinacao.owl`.

Esperado: ontologia consistente e classes próprias satisfatíveis.
Em Classes, selecione PainelExperimentalConfiguracaoDois e confira Equivalent To: PainelExperimental and (temModulo exactly 2 Modulo) and (temModulo only Modulo). Não há indivíduos de painel neste arquivo.

Observado: resultado esperado confirmado pelo autor (relato global).  
Situação: aprovado.
