# Tutorial Prático de OWL 2 no Protégé — Nível IV (v1.0)

## Aplicação integrada: proteção elétrica

Pré-requisitos: níveis I–III, Protégé e HermiT. Abra Laboratorio/protecao-eletrica-inicial.owl preservando o catálogo e a subpasta Dependencias_BFO_CCO. Não altere as importações. Use uma cópia a cada etapa que modifica axiomas. O cenário é didático, não uma especificação operacional de engenharia elétrica.

## Etapa I — Compreensão
### R1 — Interpretar a estrutura
Identifique as nove classes locais e seus alinhamentos. Execute o HermiT e compare hierarquias afirmada e inferida. Diferencie equipamento, função e processo de interrupção.

### R2 — Selecionar propriedades
Identifique relações importadas para localização de equipamento, posse de função, realização, participação e composição de processos. Registre direção e justificativa.

## Etapa II — Representação
### R3 — Representar a subestação
Crie uma subestação, um relé de proteção, um disjuntor e uma seccionadora convencional. Associe cada equipamento à subestação e à respectiva função (proteção, interrupção e isolamento). Crie as funções como indivíduos de Artifact Function. Classifique e verifique os resultados. Salve uma cópia como protecao-eletrica-R3.owl.

### R4 — Representar o episódio
Acrescente um episódio, um processo de detecção, uma etapa subordinada à detecção e um processo de interrupção. O episódio contém a detecção e a interrupção. O relé participa da detecção, o disjuntor da interrupção; ambos os processos realizam as respectivas funções. Não declare participação da seccionadora. Classifique e salve uma cópia como protecao-eletrica-R4.owl.

## Etapa III — Axiomatização
### R5 — Classificar automaticamente
Defina uma classe de episódios com detecção e interrupção como partes. Use uma condição necessária e suficiente. Classifique sem atribuir manualmente o indivíduo à nova classe. Salve uma cópia como protecao-eletrica-R5.owl.

### R6 — Investigar a participação
Verifique se os participantes dos subprocessos são recuperados como participantes do episódio. Examine os axiomas importados; proponha um axioma local se necessário, justifique o alcance e teste. Preserve R5 e salve uma cópia como protecao-eletrica-R6.owl.

## Etapa IV — Avaliação
### R7 — Consultar
Formule seis consultas para localizar equipamentos na subestação, recuperar partes do episódio, participantes, funções realizadas nas partes e instâncias da classe definida. Investigue se a ausência da seccionadora permite concluir sua não participação. Registre expressões, resultados e justificativas. Não modifique o OWL.

### R8 — Diagnosticar
Abra uma cópia de protecao-eletrica-R8-reconstruido.owl, mantendo as dependências e o catálogo juntos. Execute C3 e C5 e investigue a justificativa pelo botão ? (Explanation) ao lado do resultado inesperado. Identifique o axioma responsável; interrompa o reasoner antes da edição e remova somente esse axioma. Reinicie o HermiT, aguarde a classificação e repita as seis consultas. Preserve ambos os estados, salvando a cópia corrigida com nome próprio. Compare com protecao-eletrica-R8-corrigido.owl. Não modifique os arquivos de referência. Se o reasoner estiver lento, aguarde a conclusão da classificação antes de interpretar resultados.

## Aprendizagens consolidadas
Distinguir compromissos ontológicos, axiomatização e consequências; reutilizar vocabulário; interpretar inferências e mundo aberto; separar consistência de adequação ontológica.
