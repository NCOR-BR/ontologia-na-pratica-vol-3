# Capítulo 16 — Roteiro de testes v0.2

**Estado:** 12 testes aprovados pelo autor com ressalvas. Matriz v0.7. Não realizar capturas nesta etapa.

## Procedimento

1. Abra um arquivo por vez no Protégé 5.6.9. Não importe, não acumule experimentos, não sobrescreva os originais. Use HermiT 1.4.3.456 (registre a versão efetiva, se diferente).
2. Inicie o reasoner e confira consistência. Nos estados consistentes, confira também se há classes nomeadas próprias sob owl:Nothing. A exceção intencional é T16-05. Se houver aviso de inconsistência, não interprete DL Query; pare o reasoner antes de abrir o próximo arquivo. Sincronize ou reinicie após modificações.
3. Nas consultas, selecione Instances, não apenas instâncias diretas quando houver essa opção. Use os nomes exibidos e o autocomplete: lab: pode ser necessário ou dispensável. Os resultados esperados abaixo são conjuntos de nomes recuperáveis, não uma contagem de entidades distintas. Ausência de resultado não equivale à negação da expressão.
4. Registre o estado de cada teste (aprovado, divergente ou limitado por recurso indisponível), o resultado observado e as mensagens relevantes. Se houver divergência, informe arquivo, consulta, opções e resultado antes de alterar axiomas. Não atribua aviso de perfil a inconsistência lógica.
5. Para os testes de persistência, documentação e exportação, trabalhe em uma pasta externa ao lote. Os nomes de saída indicados são referências para organizar os artefatos; não correspondem a arquivos previamente produzidos.

## Grupo 16-01 — Mundo aberto

### T16-01 — `exp-16-01.owl`

Esperado: consistente, todas as classes próprias satisfatíveis. SE03 é uma subestação, sem asserções de localização novas.

- DL Query: `lab:localizadoEm value lab:SE01`. Instances: DJ01, DJ02.
- DL Query: `not (lab:localizadoEm value lab:SE02)`. Instances: DJ01.
- DL Query: `not (lab:localizadoEm value lab:SE03)`. Instances: nenhuma.

A primeira resposta combina relação afirmada (DJ01) e inferida pela subpropriedade (DJ02). A segunda decorre da asserção negativa explícita. A terceira não permite afirmar que DJ01 está ou não está localizado em SE03. A ausência de informação não produz uma asserção negativa. A matriz v0.6 menciona DJ01 nas duas primeiras, sem explicitar DJ02 na primeira; registrar a resposta completa para v0.7.

## Grupo 16-02 — Classificação e consistência

### T16-02 — `exp-16-02-classificacao.owl`

Esperado: consistente, todas as classes próprias satisfatíveis.

- Em Classes, selecione DisjuntorInstaladoEmSubestacao e confira Equivalent To: `Disjuntor and (instaladoEm some SubestacaoEletrica)`.
- Selecione DisjuntorInstaladoEmSE01 e confira Equivalent To: `Disjuntor and (instaladoEm value SE01)`.
- Compare hierarquias afirmada e inferida. Esperado: DisjuntorInstaladoEmSE01 é subclasse inferida de DisjuntorInstaladoEmSubestacao; não existe axioma direto afirmando essa subsunção.
- DL Query: `lab:DisjuntorInstaladoEmSubestacao`. Instances: DJ02.
- DL Query: `lab:DisjuntorInstaladoEmSE01`. Instances: DJ02.

DJ01 não é recuperado em nenhuma das duas consultas: localização não implica instalação. Não se demonstra que ele não esteja instalado.

### T16-03 — `exp-16-02-inconsistente.owl`

Com reasoner parado, em Individuals by Class, selecione Disjuntor e clique em DJ01. Confira a asserção Processo em Types. Inicie HermiT.

Esperado: aviso de inconsistência. DJ01 é Disjuntor, portanto ArtefatoMaterial; o tipo Processo conflita com a disjunção. Não execute consultas.

### T16-04 — `exp-16-02-restaurado.owl`

Abra a cópia restaurada (sem DJ01: Processo). Execute HermiT.

Esperado: consistente, todas as classes próprias satisfatíveis. Repita as duas consultas de T16-02: DJ02 em ambas. A subsunção inferida permanece. A restauração foi preparada para evitar edição manual.

## Grupo 16-03 — Satisfatibilidade e diagnóstico

### T16-05 — `exp-16-03-insatisfativel.owl`

Esperado: ontologia consistente e uma única classe própria insatisfatível, ClasseTesteIncompativel.

- Em Classes, selecione ClasseTesteIncompativel. Confira SubClass Of: ArtefatoMaterial e Processo.
- Inicie HermiT. Na hierarquia inferida, procure a classe de teste sob owl:Nothing (ou agrupada com ele, conforme a apresentação). Não deve haver aviso de inconsistência global.
- Se disponível, solicite explicação da insatisfatibilidade da classe. A justificativa mínima esperada contém as duas subsunções e a disjunção ArtefatoMaterial/Processo; a interface pode apresentar outras justificações ou formatações. Registre se a explicação está disponível e quais axiomas aparecem. Se indisponível, sinalize a limitação, sem inventar resultado.
- DL Query: `lab:ClasseTesteIncompativel`. Instances: nenhuma; a insatisfatibilidade é demonstrada pela classificação, não pela lista vazia.

### T16-06 — `exp-16-03-inconsistente.owl`

O único acréscimo é X01 como membro da classe de teste (com declaração do indivíduo). Com HermiT parado, selecione ClasseTesteIncompativel em Individuals by Class e clique em X01. Confira o tipo afirmado.

Esperado: inconsistência ao iniciar HermiT. A classe impossibilitada de ter membros passa a ter um membro afirmado. Não execute consultas.

### T16-07 — `exp-16-03-corrigido.owl`

X01 foi retirado; a classe de teste permanece subordinada apenas a ArtefatoMaterial. Reexecute HermiT.

Esperado: consistente, todas as classes próprias satisfatíveis. A classe de teste não aparece sob owl:Nothing. DL Query: `lab:ClasseTesteIncompativel`. Instances: nenhuma, mas agora pode ter membros. Compare com T16-05. A disjunção original não foi retirada.

## Grupo 16-04 — Consultas DL

### T16-08 — `exp-16-04.owl`

Esperado: consistente, todas as classes próprias satisfatíveis. U01 existe, sem tipo específico afirmado.

- `lab:EquipamentoDeManobraEletrica` — Instances: DJ01, DJ02.
- `lab:Disjuntor and (lab:localizadoEm value lab:SE01)` — Instances: DJ01, DJ02.
- `lab:Disjuntor and (lab:instaladoEm value lab:SE01)` — Instances: DJ02.
- `not lab:Processo` — Instances: DJ01, DJ02.
- `not (lab:localizadoEm value lab:SE02)` — Instances: DJ01.

As respostas decorrem, respectivamente, da subsunção, da localização afirmada/inferida, da instalação afirmada, da disjunção com ArtefatoMaterial e da asserção negativa. U01 não é recuperado em nenhuma delas; sua ausência na consulta ao complemento de Processo não implica que seja Processo. SE01/SE02 também não têm classificação como não processos determinada pela base.

## Grupo 16-05a — Anotações e persistência

### T16-09 — `exp-16-05a-antes.owl` e `exp-16-05a-anotado.owl`

Abra o primeiro estado e execute HermiT; depois feche-o, abra o segundo e repita. Esperado nos dois: consistente, todas as classes próprias satisfatíveis e mesma hierarquia lógica.

- `lab:localizadoEm value lab:SE01` — Instances: DJ01, DJ02.
- `lab:Equipamento` — Instances: DJ01, DJ02.
- `not lab:Processo` — Instances: DJ01, DJ02.
- `not (lab:localizadoEm value lab:SE02)` — Instances: DJ01.

No estado anotado, com Classes → Disjuntor (ou o rótulo exibido), confira:
- rdfs:label: Disjuntor@pt-BR e Circuit breaker@en;
- rdfs:comment: Classe utilizada nos exercícios de OWL.@pt-BR;
- no painel Description, selecione o axioma SubClass Of EquipamentoDeManobraEletrica e abra seu controle de anotação, distinto do painel da classe. Esperado: rdfs:comment, “Exemplo de subsunção utilizado no Capítulo 13.”@pt-BR.

Em Active Ontology, confira IRI `https://example.org/ontologia-na-pratica/laboratorio`, título rdfs:label “Ontologia de laboratório”@pt-BR, descrição rdfs:comment “Material de exercícios de OWL 2.”@pt-BR e owl:versionInfo “0.1.0” (já presente antes). Não foi criado version IRI. Os nomes e idiomas podem alterar o modo de exibição, não os identificadores.

Salve o estado anotado como uma cópia RDF/XML em sua pasta de trabalho, com nome `exp-16-05a-reaberto.owl`. Feche e reabra essa cópia. Confira novamente todas as anotações (classe, axioma, ontologia), IRI, versão, consistência e consultas acima. Esperado: persistência sem alteração das consequências lógicas. Se a interface não permitir visualizar alguma anotação, verifique o RDF/XML salvo e relate a limitação.

## Grupo 16-05b — Documentação

### T16-10 — `exp-16-05a-anotado.owl` (Widoco)

1. Confirme a subversão do Widoco 1.4 utilizada e registre opções escolhidas.
2. Abra o assistente da distribuição instalada e indique o arquivo anotado como entrada. Escolha uma pasta nova, `widoco-cap16/`, para a saída. Selecione os idiomas pertinentes disponíveis e revise os metadados extraídos.
3. Gere a documentação HTML e abra no navegador a página inicial indicada pela ferramenta. Confirme se os arquivos carregam e os vínculos internos funcionam.
4. Localize a classe Disjuntor pelo nome ou IRI e examine a página/seção correspondente. Confira presença ou ausência dos rótulos em pt-BR/en, comentário, identificador e superclasses. Na página geral, confira título, descrição, versão e IRI. Registre separadamente quais campos foram exibidos, omitidos ou exigiram configuração. Verifique se a anotação do axioma é exibida, sem pressupor que seja.
5. Guarde a pasta HTML integral (incluindo CSS, recursos e eventuais subpastas de idiomas). Esperado: documentação utilizável, gerada a partir do arquivo anotado; não se exige que todos os metadados apareçam. Se não gerar, registre erro, versão, opções e etapa. Não substitua a documentação por uma página simulada.

## Grupo 16-06a — Serializações

### T16-11 — `exp-16-05a-anotado.owl`

A operação de salvar nos formatos é parte do teste. Use a opção de salvar uma cópia da ontologia no formato selecionado no Protégé. Produza, a partir da mesma origem:

- `exp-16-06a-rdfxml.owl` — RDF/XML;
- `exp-16-06a-turtle.ttl` — Turtle.

Feche e reabra cada arquivo separadamente. Execute HermiT. Esperado em ambos: consistente, classes próprias satisfatíveis e `lab:localizadoEm value lab:SE01` recuperando DJ01 e DJ02. Repita também `not (lab:localizadoEm value lab:SE02)` (DJ01), para verificar persistência da asserção negativa.

Confira o mesmo IRI, identificadores das entidades, versão e anotações de classe, axioma e ontologia de T16-09. Confira instaladoEm SubPropertyOf localizadoEm, a asserção de DJ02 instaladoEm SE01 e a ausência de asserção explícita DJ02 localizadoEm SE01 na origem e nas duas serializações.

Não exija igualdade textual, ordem dos axiomas ou identidade dos identificadores de blank nodes. Esperado: mesmos axiomas e metadados, ainda que a representação varie. Guarde os dois arquivos efetivamente salvos para comparação estrutural posterior; a inspeção de painéis e consultas não é prova exaustiva de preservação.

## Grupo 16-06b — Exportação de inferências

### T16-12 — `exp-16-05a-anotado.owl`

1. Abra a origem consistente, inicie HermiT e confirme `lab:localizadoEm value lab:SE01` (DJ01, DJ02). Em Individuals by Class → Disjuntor → clique em DJ02. Distinga instaladoEm SE01 afirmado de localizadoEm SE01 inferido. Se o painel não separar visualmente, pare o reasoner e confira as afirmações; reinicie antes de exportar.
2. Procure a operação Export inferred axioms as ontology indicada no manuscrito. Registre o comando e as categorias realmente disponíveis na instalação adotada. Escolha asserções de propriedades de objeto, se disponíveis. Exporte em um arquivo separado, preferencialmente RDF/XML: `exp-16-06b-inferencias.owl`. Nunca sobrescreva a origem.
3. Pare o reasoner, feche a origem, abra somente o derivado e mantenha o reasoner parado. Se a categoria de relações foi exportada, procure a asserção explícita DJ02 localizadoEm SE01 (painel do indivíduo ou arquivo serializado). Esperado: presença, caso a categoria e configuração incluam essa consequência. Uma resposta positiva de DL Query após inferência não comprova materialização.
4. Se a categoria não existir, ou não produzir o axioma esperado, registre a distinção e tente a alternativa de subsunção/classificação prevista na matriz: por exemplo, Disjuntor SubClassOf Equipamento ou DJ02 Types Equipamento, consequências não afirmadas diretamente na origem. Confira quais categorias e opções de relações diretas/não diretas estão disponíveis; não presuma que esses exemplos sejam exportados. Se nenhum deles for produzido, identifique outra consequência não afirmada que tenha sido exportada e justifique sua origem. Se nenhuma for verificável, registre a limitação; não acrescente axiomas manualmente para simular exportação.
5. Registre o IRI do derivado e a presença/ausência das declarações, dos axiomas originais (inclusive disjunção, subpropriedade e asserção negativa), dos metadados e da anotação do axioma. Se reexecutar HermiT, registre a consistência observada separadamente. Não confunda um conjunto de inferências exportadas com uma cópia completa da ontologia.
6. Guarde o derivado real, as categorias escolhidas e o resultado da inspeção. Confira que a origem permanece inalterada. Esperado: geração de um arquivo distinto e demonstração de pelo menos uma consequência explicitada, ou registro documentado da limitação da operação.

### Registro complementar de configuração — D01 (7/12/2026)

Para reproduzir a configuração efetivamente exibida na Figura 16.19b do Capítulo 16, selecionar as seguintes categorias na primeira janela de exportação:

- Subclasses
- Equivalent classes
- Sub object properties
- Sub data properties
- Equivalent object properties
- Equivalent data properties
- Class assertions (individual types)
- Property assertions (property values)

Na captura, estão desmarcadas: Object property characteristics, Data property characteristics, Inverse object properties e Disjoint classes.

Na janela seguinte, manter as opções Include annotations e Include asserted logical axioms, conforme o registro do fechamento técnico. Essas opções não são evidência da Figura 16.19b. A configuração registrada serve à reprodução; a confirmação de materialização continua dependente da inspeção do derivado com o reasoner parado, conforme o procedimento de T16-12. Nenhuma nova exportação foi executada nesta revisão editorial.

## Registro para retorno

Envie o resultado dos testes T16-01 a T16-12 (pode ser um relato global dos aprovados e descrição das exceções). Informe versão do Widoco, presença do serviço de explicação e categorias de exportação. Guarde as duas serializações, o arquivo derivado, a cópia reaberta de T16-09 e a documentação HTML integral para conferência. Somente depois da aprovação passe ao roteiro de capturas.


## Fechamento
Este roteiro permanece separado para reprodução; os registros internos não integram a distribuição.
