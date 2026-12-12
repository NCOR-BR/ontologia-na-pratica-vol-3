# Capítulo 15 — Roteiro de testes v0.2

**Estado:** 27 testes aprovados pelo autor no Protégé/HermiT, após correção de cinco arquivos. Matriz v0.5, 15 grupos. Não realizar capturas nesta etapa.

## Procedimento

1. Abra um arquivo de cada vez no Protégé 5.6.9. Não importe nem acumule os experimentos. A base já está incluída em cada cópia. Não altere nem salve sobre os originais.
2. Selecione HermiT (1.4.3.456), inicie o reasoner e confira consistência. Em arquivos consistentes, confira também se não há classes nomeadas insatisfatíveis. Nos arquivos marcados como inconsistentes, confira o aviso de inconsistência; não execute DL Query. Se o programa indicar violação de perfil em vez de inconsistência, registre a divergência.
3. Para cada consulta, use DL Query, marque Instances e execute. Use o autocomplete para ajustar a apresentação do prefixo lab: se necessário. Os resultados abaixo enumeram os identificadores esperados, não a quantidade de entidades distintas. Nas consultas nominais, o editor pode agrupar nomes idênticos; examine a identidade inferida no painel do indivíduo se necessário.
4. Registre aprovado/divergente para cada teste. Em caso de divergência, anote arquivo, consulta, resultado e mensagem. Para retomar após inconsistência, pare o reasoner e abra a versão consistente correspondente. Não é necessário editar axiomas.

Ausência de um nome no resultado não implica falsidade da expressão. Os resultados esperados foram confirmados pelo autor; não houve execução independente neste ambiente. Asserções positivas e negativas já existentes na base são preservadas.

## Grupo 15-01
A inversa nomeada é distinta da expressão inverse, que funciona mesmo sem o axioma de inversão nomeada. DJ02 chega a SE01 por subpropriedade.

### T15-01 — `exp-15-01-inverse-antes.owl`

Propriedade nomeada declarada, sem inversão.

- Consistência esperada: **consistente**.
- DL Query: `lab:localizacaoDe value lab:DJ01`. Instances: nenhum.
- DL Query: `(inverse lab:localizadoEm) some lab:Disjuntor`. Instances: SE01.

### T15-02 — `exp-15-01-inverse.owl`

Inversão e hierarquia de propriedades.

- Consistência esperada: **consistente**.
- DL Query: `lab:localizacaoDe value lab:DJ01`. Instances: SE01.
- DL Query: `lab:localizacaoDe value lab:DJ02`. Instances: SE01.
- DL Query: `(inverse lab:localizadoEm) some lab:Disjuntor`. Instances: SE01.

## Grupo 15-02a
A relação C02 → C01 é inferida apenas no segundo estado.

### T15-03 — `exp-15-02-symmetric-antes.owl`

Sem simetria.

- Consistência esperada: **consistente**.
- DL Query: `lab:ligadoDiretamenteA value lab:C01`. Instances: nenhum.

### T15-04 — `exp-15-02-symmetric.owl`

Reciprocidade inferida.

- Consistência esperada: **consistente**.
- DL Query: `lab:ligadoDiretamenteA value lab:C01`. Instances: C02.

## Grupo 15-02b
A consulta negativa verifica consequência da assimetria; a asserção oposta produz conflito.

### T15-05 — `exp-15-02-asymmetric.owl`

Precedência estrita; relação oposta excluída.

- Consistência esperada: **consistente**.
- DL Query: `lab:anteriorA value lab:E02`. Instances: E01.
- DL Query: `not (lab:anteriorA value lab:E01)`. Instances: E01, E02.

### T15-06 — `exp-15-02-asymmetric-inconsistente.owl`

Asserção oposta contradiz assimetria.

- Consistência esperada: **inconsistente**.
- Resultado esperado: aviso de inconsistência. Não consultar instâncias.

## Grupo 15-03a
REG02 é afirmado; REG01 é inferido somente com transitividade.

### T15-07 — `exp-15-03-transitive-antes.owl`

Sem transitividade.

- Consistência esperada: **consistente**.
- DL Query: `lab:regiaoContidaEm value lab:REG03`. Instances: REG02.

### T15-08 — `exp-15-03-transitive.owl`

Encadeamento transitivo.

- Consistência esperada: **consistente**.
- DL Query: `lab:regiaoContidaEm value lab:REG03`. Instances: REG01, REG02.

## Grupo 15-03b
C01 não é recuperado: ausência de consequência, não uma negação.

### T15-09 — `exp-15-03-symmetric-sem-transitive.owl`

Simetria não implica transitividade.

- Consistência esperada: **consistente**.
- DL Query: `lab:ligadoDiretamenteA value lab:C03`. Instances: C02.

## Grupo 15-04a
Dois nomes não implicam duas entidades. DifferentFrom torna o caso incompatível.

### T15-10 — `exp-15-04-functional.owl`

Identidade dos destinos, não afirmada.

- Consistência esperada: **consistente**.
- DL Query: `{lab:F01}`. Instances: F01, F02 (mesmo referente).

### T15-11 — `exp-15-04-functional-inconsistente.owl`

Diferença contradiz identidade exigida.

- Consistência esperada: **inconsistente**.
- Resultado esperado: aviso de inconsistência. Não consultar instâncias.

## Grupo 15-04b
A identidade incide sobre as origens, não os destinos. Não foi adicionada funcionalidade direta.

### T15-12 — `exp-15-04-inv-functional.owl`

Identidade das origens, não afirmada.

- Consistência esperada: **consistente**.
- DL Query: `{lab:CAD01}`. Instances: CAD01, CAD02 (mesmo referente).

### T15-13 — `exp-15-04-inv-functional-inconsistente.owl`

Diferença contradiz identidade exigida.

- Consistência esperada: **inconsistente**.
- Resultado esperado: aviso de inconsistência. Não consultar instâncias.

## Grupo 15-04c
Os valores textuais distintos não podem ser identificados por OWL.

### T15-14 — `exp-15-04-data-functional.owl`

Um valor textual existente.

- Consistência esperada: **consistente**.
- DL Query: `lab:numeroDeSerie value "DJ-001"`. Instances: DJ01.

### T15-15 — `exp-15-04-data-functional-inconsistente.owl`

Dois valores textuais distintos para DJ01.

- Consistência esperada: **inconsistente**.
- Resultado esperado: aviso de inconsistência. Não consultar instâncias.

## Grupo 15-05a
A reflexividade é global; a consulta mostra apenas indivíduos nomeados.

### T15-16 — `exp-15-05-reflexive.owl`

Reflexividade global.

- Consistência esperada: **consistente**.
- DL Query: `lab:relacaoReflexivaTeste Self`. Instances: DJ01, DJ02, SE01, SE02.

## Grupo 15-05b
E03 é Processo; SE01 e SE02 não são inferidos como ArtefatoMaterial. Não se conclui ausência de autorrelação para esses nomes.

### T15-17 — `exp-15-05-self-local.owl`

Autorrelação exigida somente para artefatos materiais.

- Consistência esperada: **consistente**.
- DL Query: `lab:relacaoLocalTeste Self`. Instances: DJ01, DJ02.

## Grupo 15-05c
CJ01 é necessariamente distinto de CM01; a consulta de complemento nominal verifica a diferença sem depender da visualização Different Individuals.

### T15-18 — `exp-15-05-irreflexive.owl`

Relação exige diferença dos referentes.

- Consistência esperada: **consistente**.
- DL Query: `not {lab:CM01}`. Instances: CJ01.

### T15-19 — `exp-15-05-irreflexive-inconsistente.owl`

Autorrelação proibida.

- Consistência esperada: **inconsistente**.
- Resultado esperado: aviso de inconsistência. Não consultar instâncias.

## Grupo 15-05d
A relação de reserva não é afirmada no primeiro estado; a segunda versão acrescenta precisamente a relação incompatível.

### T15-20 — `exp-15-05-disjoint.owl`

Propriedades disjuntas com apenas um vínculo.

- Consistência esperada: **consistente**.
- DL Query: `lab:classificadoComoPrincipalEm value lab:CT01`. Instances: DJ01.
- DL Query: `lab:classificadoComoReservaEm value lab:CT01`. Instances: nenhum.

### T15-21 — `exp-15-05-disjoint-inconsistente.owl`

Mesmo par em propriedades disjuntas.

- Consistência esperada: **inconsistente**.
- Resultado esperado: aviso de inconsistência. Não consultar instâncias.

## Grupo 15-06a
DJ02 chega a SE01 por subpropriedade, PN01 por asserção, EQ01 somente pela cadeia ordenada. A ordem não é comutativa em geral.

### T15-22 — `exp-15-06-chain-antes.owl`

Hierarquia de propriedades, sem cadeia.

- Consistência esperada: **consistente**.
- DL Query: `lab:localizadoEm value lab:SE01`. Instances: DJ01, DJ02, PN01.
- DL Query: `lab:localizadoEm value lab:PN01`. Instances: EQ01.

### T15-23 — `exp-15-06-chain.owl`

Cadeia ordenada instaladoEm o localizadoEm.

- Consistência esperada: **consistente**.
- DL Query: `lab:localizadoEm value lab:SE01`. Instances: DJ01, DJ02, EQ01, PN01.
- DL Query: `lab:localizadoEm value lab:PN01`. Instances: EQ01.

## Grupo 15-06b
CAD13 não é inferido idêntico a CAD11; também não é inferido diferente apenas pelos valores. A propriedade numeroDeSerie mantém domínio ArtefatoMaterial, por isso os três CAD são inferidos como artefatos materiais.

### T15-24 — `exp-15-06-key.owl`

Chave composta: um único axioma, dois componentes.

- Consistência esperada: **consistente**.
- DL Query: `{lab:CAD11}`. Instances: CAD11, CAD12 (mesmo referente); CAD13 não decorre.

### T15-25 — `exp-15-06-key-inconsistente.owl`

Diferença contradiz identidade imposta pela chave.

- Consistência esperada: **inconsistente**.
- Resultado esperado: aviso de inconsistência. Não consultar instâncias.

## Grupo 15-06c
A faixa limita valores de dados, não cardinalidade de relações. PN01 não precisa receber classe adicional neste exemplo.

### T15-26 — `exp-15-06-range.owl`

Faixa inteira inclusiva de 1 a 8; valor 4.

- Consistência esperada: **consistente**.
- DL Query: `lab:quantidadeDeModulosRegistrada value 4`. Instances: PN01.

### T15-27 — `exp-15-06-range-inconsistente.owl`

Valor 9 fora da faixa, sem funcionalidade.

- Consistência esperada: **inconsistente**.
- Resultado esperado: aviso de inconsistência. Não consultar instâncias.
