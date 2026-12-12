# Gabarito comentado — Nível IV (v1.0)

## R1–R2
Classes locais: Equipamento de manobra elétrica, Disjuntor, Chave seccionadora convencional, Relé elétrico, Relé de proteção, Episódio de atuação da proteção, Detecção de condição de atuação, Interrupção de corrente elétrica, Subestação elétrica. Equipamentos são artefatos materiais; processos são occurrents. A função é entidade realizável, distinta do equipamento e do processo.
Propriedades: located in BFO_0000171 (equipamento→subestação); bearer of BFO_0000196 (equipamento→função); realizes BFO_0000055 (processo→função); has participant BFO_0000057 (processo→participante); has occurrent part BFO_0000117 (processo→parte).

## R3–R4
Asserções de referência (nomes exatamente como nos arquivos):
```
Rele_01 located in Substacao_01
Disjuntor_01 located in Substacao_01
Seccionadora_01 located in Substacao_01
Rele_01 bearer of FuncaoProtecao-01
Disjuntor_01 bearer of FuncaoDisjuntor_01
Seccionadora_01 bearer of FuncaoIsolamento_01
Episodio_01 has occurrent part Deteccao_01
Episodio_01 has occurrent part Interrupcao_01
Deteccao_01 has occurrent part DeteccaoEtapa_01
Deteccao_01 has participant Rele_01
Interrupcao_01 has participant Disjuntor_01
Deteccao_01 realizes FuncaoProtecao-01
Interrupcao_01 realizes FuncaoDisjuntor_01
```
R3: sete indivíduos tipados; R4: onze. A subetapa é recuperada por transitividade, não por asserção direta de parte do episódio. Nomes distintos não implicam distinção lógica.

## R5
Classe definida Episódio_de_atuação_da_proteção_com_interrupção_de_corrente_elétrica:
```manchester
'Episódio de atuação da proteção' and
('has occurrent part' some 'Detecção de condição de atuação') and
('has occurrent part' some 'Interrupção de corrente elétrica')
```
Resultado observado: Episodio_01. A equivalência permite classificação sem tipagem explícita. Não implica que todos os episódios tenham interrupção.

## R6
Cadeia: has occurrent part o has participant SubPropertyOf has participant. Antes: consulta do relé retorna Deteccao_01; depois retorna também Episodio_01. Antes: disjuntor retorna Interrupcao_01; participação no episódio confirmada por R7. A cadeia é geral, experimental e muda a simplicidade da propriedade; não editar importações.

## R7 — resultados observados
| ID | Consulta Manchester | Instâncias |
|---|---|---|
| C1 | 'located in' value Substacao_01 | Disjuntor_01, Rele_01, Seccionadora_01 |
| C2 | inverse ('has occurrent part') value Episodio_01 | DeteccaoEtapa_01, Deteccao_01, Interrupcao_01 |
| C3 | inverse ('has participant') value Episodio_01 | Disjuntor_01, Rele_01 |
| C4 | 'Episódio_de_atuação_da_proteção_com_interrupção_de_corrente_elétrica' | Episodio_01 |
| C5 | 'has participant' value Seccionadora_01 | nenhuma |
| C6 | 'Artifact Function' and (inverse ('realizes') some (inverse ('has occurrent part') value Episodio_01)) | FuncaoDisjuntor_01, FuncaoProtecao-01 |
Mundo aberto: ausência de inferência positiva não prova não participação.

## R8
GCI experimental:
```manchester
'Material Artifact' and ('located in' value Substacao_01)
SubClassOf inverse ('has participant') value Episodio_01
```
### Diagnóstico e correção
O GCI confunde localização espacial com participação em um processo. Na sessão experimental, C3 recuperou três equipamentos e C5 recuperou Episodio_01, evidenciando a consequência indevida.

A explicação exibida pelo HermiT foi composta por cinco axiomas:
- Equipamento de manobra elétrica SubClassOf Material Artifact;
- Seccionadora_01 Type Chave seccionadora convencional;
- o GCI acima;
- Chave seccionadora convencional SubClassOf Equipamento de manobra elétrica;
- Seccionadora_01 located in Substacao_01.

No Protégé, consulte C3 e clique no botão ? ao lado de Seccionadora_01. Em Entities → Classes, selecione Material Artifact. Em Description → General class axioms, localize exatamente o GCI. Pare o reasoner antes de editar, remova apenas o GCI pelo X e reinicie HermiT. Aguarde a classificação. C3 deve retornar Disjuntor_01 e Rele_01; C5 deve retornar zero instâncias. Repita as demais consultas de regressão.

### Resultado da validação
O autor confirmou C1, C2, C4 e C6 na rodada inicial de regressão e, após a remoção do GCI e reclassificação, C4, C5 e C3. A validação mostra a recuperação dos resultados esperados; não equivale a uma prova de não participação da seccionadora nem a uma certificação OWL 2 DL. Em 12/12/2026, o autor reenviou o arquivo corrigido salvo no Mac. A comparação binária e SHA-256 confirmaram sua identidade com a cópia corrigida de referência; isso não comprova independentemente a correspondência com o estado carregado na sessão histórica do Protégé. Os OWL de referência permanecem preservados.

### Aprendizagem consolidada
Uma ontologia consistente pode produzir inferências ontologicamente inadequadas. A explicação de uma inferência permite rastrear seus axiomas de suporte; a revisão deve corrigir a causa, e não ocultar o resultado. Testes de regressão verificam as consequências esperadas.
