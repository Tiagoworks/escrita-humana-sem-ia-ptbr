# Catálogo de Auditoria do Time Red (58 Padrões em PT-BR)

**Quando usar:** exclusivamente dentro dos subagentes isolados de acusação do Time Red (Advogado Red A e Advogado Red B); nunca abrir no contexto principal do Escritor.

> AVISO DE ISOLAMENTO: este arquivo pertence exclusivamente aos subagentes de acusação do Time Red em auditoria cega (Advogado Red A e Advogado Red B). O agente escritor principal e o subagente de Defesa da Norma Culta e Cirurgião nunca devem abrir este arquivo para não poluir o contexto de geração.

## Regras gerais de condenação

- **Severidade 3 (condenação imediata):** vício inequívoco mesmo em ocorrência única (ex.: abertura de e-mail calqueada V011, calque literal V015, vazamento PT-PT V016, abertura cósmica V024, sobra de chatbot V028 ou fonte inventada V042).
- **Severidade 1 ou 2 (regra de coocorrência):** ocorrência isolada não condena. Só condene se houver 2 ou mais sinais de camadas diferentes no mesmo parágrafo, ou se ultrapassar explicitamente o gatilho de densidade abaixo.
- **Trava de norma culta:** sempre verifique o campo `Aceitável` antes de condenar. Textos jurídicos, acadêmicos, técnicos e jornalísticos formais têm convenções próprias que não devem ser mutiladas.

## Frente A (Advogado Red A: Forma, Ritmo, Pontuação, Calques e PT-BR)

### Calques do inglês e localização PT-BR (7 padrões)

- **V011** (sev 3, escopo: geral): Abertura de e-mail calqueada ("Espero que esta mensagem/este e-mail o encontre bem")
  - Gatilho: 1 ocorrência em qualquer e-mail em PT-BR.
  - Aceitável: Praticamente nenhum em PT-BR contemporâneo; em correspondência diplomática muito formal, preferir fórmulas nativas.
  - Operação: substituir;cortar
- **V012** (sev 3, escopo: geral): Title Case anglófono em títulos e subtítulos em português ("Como Melhorar Sua Escrita Com Inteligência Artificial")
  - Gatilho: ≥2 subtítulos em Title Case no mesmo documento em PT-BR.
  - Aceitável: Nomes próprios, siglas, títulos de obras/livros em capa estilizada ou nomes comerciais registrados.
  - Operação: reestruturar
- **V013** (sev 2, escopo: geral): Vírgula de Oxford (vírgula antes do "e" em enumerações simples: "maçãs, bananas, e laranjas")
  - Gatilho: ≥2 enumerações simples com ", e " no mesmo texto de até 800 palavras.
  - Aceitável: Casos previstos na gramática do português: sujeitos diferentes nas orações, polissíndeto enfático, ou quando o "e" tem valor adversativo ("estudou muito, e não passou").
  - Operação: cortar
- **V014** (sev 2, escopo: geral): Ponto final dentro das aspas (.") em citações parciais e letra maiúscula após dois-pontos no meio da frase
  - Gatilho: ≥2 ocorrências no mesmo texto.
  - Aceitável: Ponto dentro das aspas quando toda a frase/período é uma citação independente; maiúscula após dois-pontos no início de fala/citação direta ou nome próprio.
  - Operação: reestruturar
- **V015** (sev 3, escopo: geral): Calques literais de fraseologia e ficção ("sem costura" [seamless], "ao final do dia", "isso dito", "soltou um suspiro que não sabia estar prendendo")
  - Gatilho: 1 ocorrência de "sem costura" figurado ou clichê narrativo calqueado; ≥2 de "ao final do dia / isso dito" no mesmo texto.
  - Aceitável: "Sem costura" em descrição literal de roupa/têxtil; citação irônica ou paródia deliberada.
  - Operação: substituir;cortar
- **V016** (sev 3, escopo: geral): Vazamento de português europeu (PT-PT) e localização quebrada ("ecrã", "telemóvel", "utilizador", "ficheiro", "a fazer", datas MM/DD)
  - Gatilho: 1 ocorrência de termo PT-PT ou formato MM/DD em texto redigido em PT-BR.
  - Aceitável: Texto destinado a Portugal/PALOP, citação de autor português ou glossário comparativo.
  - Operação: substituir
- **V017** (sev 2, escopo: geral): Apagamento cultural ("cultural ghosting") e neutralização que elimina referências e repertório brasileiro
  - Gatilho: 1 referência cultural/normativa deslocada em texto voltado ao Brasil sem justificativa temática.
  - Aceitável: Textos sobre mercado internacional, tradução fiel de obra estrangeira ou artigos submetidos a periódicos internacionais em norma APA.
  - Operação: concretizar;substituir

### Ritmo frasal e arquitetura de parágrafos (5 padrões)

- **V043** (sev 2, escopo: geral): Baixa variância de comprimento frasal (baixa "burstiness": frases em "ritmo de marcha" entre 12 e 22 palavras)
  - Gatilho: Coeficiente de variação (CV) do comprimento de frases < 0,32 em texto >250 palavras COMBINADO com outros sinais lexicais/estruturais.
  - Aceitável: Manuais de instrução passo a passo, receitas, legendas técnicas ou escrita linear de autores técnicos/neurodivergentes (não usar como prova isolada!).
  - Operação: reestruturar
- **V044** (sev 3, escopo: geral): Parágrafos simétricos em molde fixo ("tópico frasal → elaboração/exemplo → miniconclusão" em blocos de 3-4 linhas)
  - Gatilho: ≥3 parágrafos seguidos com exatamente a mesma arquitetura (abertura abstrata + exemplo genérico + frase de fechamento moral).
  - Aceitável: Redação dissertativa escolar em treino estrutural ou fichas padronizadas de catálogo.
  - Operação: reestruturar;cortar
- **V045** (sev 2, escopo: geral): Simetria artificial de seções e fatiamento excessivo (3 prós e 3 contras; resenha curta dividida em 4+ seções rígidas)
  - Gatilho: Texto <500 palavras com ≥4 subtítulos de 1 parágrafo cada, ou listas de prós/contras sempre com contagem idêntica (3x3, 5x5).
  - Aceitável: Documentação de referência, FAQ ou comparativo técnico em que a tabela/seção simétrica é requisito de leitura rápida.
  - Operação: reestruturar;cortar
- **V046** (sev 2, escopo: Grok): Inflação de extensão e verbosidade estrutural em textos informativos/enciclopédicos (estilo Grokipedia)
  - Gatilho: Extensão >2x o esperado para o escopo com repetição de contexto já dado e baixa densidade de fatos novos por parágrafo.
  - Aceitável: Monografia, relatório técnico exaustivo ou dossiê jurídico onde a extensão é proporcional a novas evidências verificadas.
  - Operação: cortar;reestruturar
- **V047** (sev 2, escopo: Grok;ChatGPT): Repetição cíclica de argumentos e reciclagem dos mesmos exemplos em textos longos ou roteiros seriados
  - Gatilho: ≥2 seções/parágrafos defendendo a mesma tese com o mesmo exemplo ou variação mínima.
  - Aceitável: Retomada deliberada em fechamento de curso ou técnica retórica de refrão em discurso oral.
  - Operação: cortar;reestruturar

### Pontuação e formatação (6 padrões)

- **V048** (sev 2, escopo: ChatGPT;Claude): Abuso de travessão longo (travessão U+2014) como conector universal, sobretudo com espaços à volta
  - Gatilho: ≥3 travessões absolutos E >5 por 1.000 palavras (em textos ≥300 palavras), ou ≥3 travessões no mesmo parágrafo, especialmente combinados com paralelismo negativo (V029). Nunca condenar 1-2 travessões isolados!
  - Aceitável: Diálogos literários, 1 a 2 usos expressivos por página (até ~3 por 1.000 palavras) por redatores/jornalistas habituados ao recurso.
  - Operação: reestruturar;substituir
- **V049** (sev 1, escopo: ChatGPT;Claude): Empobrecimento ou deslocamento mecânico de pontuação pós-2025 (zero travessões + excesso de pontos/vírgulas ou troca mecânica por dois-pontos/parênteses)
  - Gatilho: Texto longo (>800 palavras) com variação mínima de pontuação + ritmo frasal achatado (V043) ou excesso de dois-pontos/parênteses como muleta.
  - Aceitável: Textos muito curtos (<250 palavras) ou notas técnicas objetivas.
  - Operação: reestruturar
- **V050** (sev 3, escopo: geral): Listas com negrito no termo inicial ("**Termo:** explicação") e abuso de bullet points onde prosa fluida seria melhor
  - Gatilho: ≥2 listas no padrão `**Rótulo:** explicação` em um texto narrativo, e-mail ou artigo opinativo, ou lista usada para apenas 2 itens simples.
  - Aceitável: Checklists operacionais, especificações técnicas, catálogos de parâmetros ou documentação de API.
  - Operação: reestruturar
- **V051** (sev 2, escopo: Gemini;ChatGPT): Títulos com dois-pontos em molde de manual ("X: Um Guia Completo para Y") e negrito excessivo de palavras-chave no corpo do texto
  - Gatilho: Título no molde `X: Um Guia [Completo/Definitivo/Essencial]` ou >2 trechos em negrito no mesmo parágrafo de prosa.
  - Aceitável: Subtítulo acadêmico explicativo real (ex.: "Inflação de serviços: evidências para o Brasil 2015-2024") ou destaque raro (≤1 negrito por 150 palavras) para escaneabilidade.
  - Operação: cortar;reestruturar
- **V052** (sev 2, escopo: geral): Emojis como marcadores de tópico ou decoradores de subtítulo (🚀, 💡, 🔥, ✅, 🧠) fora de contexto casual
  - Gatilho: ≥3 emojis usados como marcadores de lista/título em post profissional, e-mail ou artigo.
  - Aceitável: Mensagens informais (WhatsApp/Slack interno), posts leves de redes sociais com identidade visual própria (1-2 emojis funcionais, sem virar lista inteira).
  - Operação: cortar
- **V053** (sev 3, escopo: geral): Vazamento de Markdown, aspas tipográficas misturadas ou artefatos de citação ("**texto**", "oaicite", "grok_card", "utm_source=chatgpt.com")
  - Gatilho: 1 ocorrência de artefato técnico (`oaicite`, `grok_card`, `utm_source=chatgpt.com`) ou Markdown cru em texto plano.
  - Aceitável: Markdown apenas em ambientes que renderizam Markdown (GitHub, Notion, docs técnicos).
  - Operação: cortar;substituir

### Sintaxe e registro específicos do PT-BR (5 padrões)

- **V054** (sev 3, escopo: geral): Gerúndios encadeados no fim da frase ("..., promovendo X, garantindo Y e fortalecendo Z" - calque de cláusulas em "-ing")
  - Gatilho: ≥2 gerúndios avaliativos encadeados na mesma frase ("promovendo..., garantindo..."), ou ≥3 frases no mesmo texto terminadas em ", [destacando/refletindo/garantindo/promovendo]...".
  - Aceitável: Gerúndio expressando simultaneidade real de ação ("saiu correndo", "trabalha analisando contratos") sem empilhar 2+ abstrações no fim da frase.
  - Operação: reestruturar;cortar
- **V055** (sev 3, escopo: geral): Formalidade empolada ou arcaica fora de contexto ("no bojo de", "no tocante a", "diante do exposto", "deveras", "escólio", "mister se faz")
  - Gatilho: ≥1 expressão jurídico-arcaica em texto casual, post de rede social, e-mail cotidiano ou blog de marca.
  - Aceitável: Peça processual, parecer jurídico formal ou citação histórica/literária de época (atenção: não flagrar texto jurídico real como IA em peças processuais e pareceres jurídicos reais).
  - Operação: substituir
- **V056** (sev 2, escopo: geral): Instabilidade de tratamento gramatical (misturar "você/seu" com "tu/te/teu" ou oscilar para 3ª pessoa impessoal artificial)
  - Gatilho: Alternância não intencional entre paradigmas (você/seu ↔ tu/teu ↔ o leitor/o usuário) no mesmo parágrafo ou tela.
  - Aceitável: Fala coloquial brasileira documentada onde "você + te" é intencional na voz da marca (ex.: conversa informal no WhatsApp), desde que coerente; nunca misturar "teu/vós" com "você" em texto formal.
  - Operação: substituir
- **V057** (sev 2, escopo: geral): Nominalizações pesadas e voz passiva evasiva ("a realização da implementação", "pode-se argumentar que", "observa-se a necessidade de")
  - Gatilho: ≥2 cadeias de nominalização ("realização de + substantivo") ou passiva evasiva ("pode-se dizer/argumentar") no mesmo parágrafo.
  - Aceitável: Seção de métodos científicos ("as amostras foram centrifugadas") ou quando o agente é desconhecido/irrelevante.
  - Operação: reestruturar
- **V058** (sev 2, escopo: geral): Empilhamento de advérbios em "-mente" e adjetivos atributivos genéricos em narrativa/prosa
  - Gatilho: ≥3 advérbios em "-mente" no mesmo parágrafo ou ≥2 adjetivos genéricos por substantivo.
  - Aceitável: Advérbio preciso que muda o sentido do verbo (ex.: "cresceu linearmente" vs "exponencialmente") em texto técnico/científico.
  - Operação: cortar;substituir

## Frente B (Advogado Red B: Léxico, Conectores, Aberturas, Retórica e Tom)

### Léxico e colocações (10 padrões)

- **V001** (sev 3, escopo: geral): Verbos metafóricos de imersão ("mergulhar", "mergulhar fundo", "aprofundar-se", calque de "delve/dive deep")
  - Gatilho: 1 ocorrência figurada em abertura de texto ou seção; >1 ocorrência figurada no mesmo texto.
  - Aceitável: Sentido literal (natação, mergulho, submarinos) ou uso metafórico raro em crônica/ensaio autoral com imagem sustentada.
  - Operação: cortar;concretizar
- **V002** (sev 2, escopo: geral): Adjetivos de inflação de importância ("crucial", "fundamental", "essencial", "vital", "primordial")
  - Gatilho: ≥2 ocorrências da família em menos de 300 palavras, ou 1 ocorrência sem evidência/consequência associada.
  - Aceitável: Uso pontual quando a consequência concreta está explícita na mesma frase ("é vital para evitar falência renal").
  - Operação: concretizar;cortar
- **V003** (sev 3, escopo: geral): Adjetivos de vitrine corporativa ("robusto", "abrangente", "holístico", "multifacetado", "intrincado")
  - Gatilho: ≥1 uso genérico de "holístico/intrincado/multifacetado" fora de domínio técnico, ou ≥2 ocorrências do grupo em 500 palavras.
  - Aceitável: "Robusto" em estatística (estimador robusto) ou engenharia (estrutura resistente a falhas); "holístico" em referência histórica/terapêutica específica.
  - Operação: concretizar;substituir
- **V004** (sev 3, escopo: geral): Substantivos-vitrine metafóricos ("tapeçaria", "jornada", "ecossistema", "cenário", "panorama", "paradigma", "pilar", "testemunho")
  - Gatilho: 1 ocorrência figurada de "tapeçaria/testemunho de"; ≥2 ocorrências de "jornada/cenário/pilar/paradigma" em 400 palavras.
  - Aceitável: "Ecossistema" em biologia ou plataformas técnicas reais (ecossistema Android); "paradigma" em epistemologia/programação; "testemunho" em contexto jurídico/religioso.
  - Operação: cortar;concretizar
- **V005** (sev 2, escopo: geral): Verbos gerenciais/promocionais vazios ("alavancar", "potencializar", "fomentar", "elucidar", "otimizar", "impulsionar", "desvendar")
  - Gatilho: ≥2 verbos do grupo no mesmo parágrafo ou ≥3 em 400 palavras sem objeto mensurável.
  - Aceitável: "Alavancar" em finanças (alavancagem de capital); "otimizar" em engenharia/computação (otimizar consulta SQL); "fomentar" em políticas públicas de fomento.
  - Operação: substituir;concretizar
- **V006** (sev 2, escopo: geral): Colocação "insights valiosos/relevantes" e adjetivos etéreos/elogiosos ("fascinante", "transformador", "inovador", "disruptivo", "vibrante", "inestimável")
  - Gatilho: 1 ocorrência de "insights valiosos" sem dizer qual é o achado; ≥2 adjetivos etéreos no mesmo parágrafo.
  - Aceitável: Crítica cultural assinada com justificativa estética clara ou citação direta de entrevistado.
  - Operação: cortar;concretizar
- **V007** (sev 2, escopo: geral): Evitação de cópula simples ("é/tem" substituídos por "serve como", "ergue-se como", "atua como", "ostenta", "refere-se a")
  - Gatilho: ≥2 perífrases de cópula no mesmo texto de até 500 palavras, ou 1 uso de "ostenta/ergue-se como" em texto informativo neutro.
  - Aceitável: Quando o papel funcional é genuinamente secundário ou metafórico ("o galpão serve como abrigo provisório durante enchentes").
  - Operação: substituir
- **V008** (sev 2, escopo: Claude): Cluster lexical analítico-arquitetural do Claude ("de sustentação" [load-bearing], "silenciosamente" [quietly], "genuinamente", "deliberadamente", "honestamente", "nuance", "assimetria")
  - Gatilho: ≥2 termos do cluster em texto curto (≤500 palavras), especialmente combinados com "E honestamente?" ou "Isso importa porque...".
  - Aceitável: Texto de engenharia civil/arquitetura ("parede de sustentação") ou uso isolado com justificativa factual ("a mudança passou despercebida porque não gerou log").
  - Operação: cortar;concretizar
- **V009** (sev 2, escopo: Gemini): Intensificadores hiperbólicos e abertura grandiloquente do Gemini ("incrivelmente", "drasticamente", "fantástico", "mudança sísmica", "avanço implacável")
  - Gatilho: ≥2 intensificadores hiperbólicos em 300 palavras sem número ou comparação concreta que os sustente.
  - Aceitável: Quando há magnitude quantificada que justifique a ênfase (ex.: queda de 80% no custo) em texto opinativo/conversacional.
  - Operação: concretizar;cortar
- **V010** (sev 2, escopo: Grok): Vocabulário pseudo-científico e legalista deslocado do Grok ("empírico", "causal", "correlacionar", "sublinhar", jargão jurídico/acadêmico em temas banais)
  - Gatilho: ≥2 termos pseudo-científicos em texto sem desenho metodológico ou dados primários citados.
  - Aceitável: Artigo científico com teste de correlação/causalidade real ou parecer jurídico técnico.
  - Operação: substituir;concretizar

### Conectores e metadiscurso (6 padrões)

- **V018** (sev 3, escopo: geral): Cadeia de conectivos de redação escolar no início de parágrafos ("Além disso,", "Ademais,", "Outrossim,", "Portanto,", "Nesse contexto,", "Por outro lado,")
  - Gatilho: ≥3 parágrafos consecutivos iniciados por conectivos formais, ou ≥3 ocorrências absolutas com densidade >1,5 conectivos desse grupo a cada 100 palavras.
  - Aceitável: Uso moderado em texto argumentativo, jurídico ou acadêmico quando o nexo lógico realmente exige marcação explícita (1 a cada 3-4 parágrafos).
  - Operação: cortar;reestruturar
- **V019** (sev 3, escopo: geral): Marcadores de ênfase vazia ("Vale ressaltar que...", "É importante destacar/notar que...", "Cabe observar que...", "Importante frisar que...")
  - Gatilho: ≥2 ocorrências no mesmo texto, ou 1 ocorrência antes de uma informação trivial/óbvia.
  - Aceitável: Ressalva técnica crítica em parecer jurídico, laudo médico ou nota metodológica (no máximo 1 por documento).
  - Operação: cortar
- **V020** (sev 2, escopo: geral): Metadiscurso anunciativo redundante ("Neste artigo, vamos explorar...", "Ao longo deste guia...", "Nesta seção, abordaremos...")
  - Gatilho: 1 ocorrência em texto curto (<1.000 palavras) ou repetição do anúncio no início de subtítulos.
  - Aceitável: Introdução de tese, dissertação, relatório executivo longo (>15 páginas) ou ementa de curso que realmente precisa de roteiro de leitura.
  - Operação: cortar;reestruturar
- **V021** (sev 2, escopo: Gemini): Transições escolásticas hiperconcentradas do Gemini ("Adicionalmente,", "Além disso," em alta densidade, "Aqui está um detalhamento:")
  - Gatilho: ≥2 ocorrências de "Adicionalmente/Além disso" em 300 palavras ou abertura de resposta com "Aqui está um detalhamento/resumo:".
  - Aceitável: Uso isolado em relatório formal técnico quando o item seguinte de fato acrescenta uma camada distinta de prova.
  - Operação: cortar;reestruturar
- **V022** (sev 3, escopo: geral): Fórmulas de abertura e preenchimento em roteiros de vídeo ("No vídeo de hoje...", "Sem mais delongas...", "A verdade é que...")
  - Gatilho: 1 ocorrência de "Sem mais delongas" ou combinação de "No vídeo de hoje" + "vamos mergulhar" nos primeiros 30 segundos.
  - Aceitável: Bordão consolidado e reconhecível de um criador específico que o público espera.
  - Operação: cortar;reestruturar
- **V023** (sev 3, escopo: geral): Metalinguagem definidora de seção em textos acadêmicos (explicar o papel da seção em vez de executá-la)
  - Gatilho: 1 ocorrência em artigo, resenha, projeto de pesquisa ou relatório real.
  - Aceitável: Material didático ou manual ensinando alunos a escrever um TCC/artigo.
  - Operação: concretizar

### Aberturas e fechamentos (5 padrões)

- **V024** (sev 3, escopo: geral): Abertura cósmica/genérica ("No mundo atual em constante evolução...", "Na era digital de hoje...", "Em um cenário cada vez mais competitivo...")
  - Gatilho: 1 ocorrência no primeiro parágrafo.
  - Aceitável: Nenhum em texto editorial ou técnico de qualidade; mesmo em macroanálises, o recorte histórico deve ser datado e específico.
  - Operação: cortar;concretizar
- **V025** (sev 3, escopo: geral): Conclusão moralizante, otimista ou de coaching não solicitada ("Em suma, o equilíbrio é a chave...", "O futuro pertence a quem...", "Ao adotar essas práticas, você estará pronto para...")
  - Gatilho: 1 ocorrência de fechamento otimista genérico ou subtítulo "Conclusão" em texto curto (<600 palavras) que apenas parafraseia os tópicos anteriores.
  - Aceitável: Discurso comemorativo, carta motivacional explícita ou fechamento de tese que sintetiza limitação/contribuição sem pieguice.
  - Operação: cortar;concretizar
- **V026** (sev 2, escopo: geral): Fórmula "Apesar desses desafios..." + seção de perspectivas futuras ("Desafios e Perspectivas Futuras")
  - Gatilho: 1 ocorrência da estrutura completa ("enfrenta desafios" + "Apesar desses desafios, continua a...").
  - Aceitável: Relatório estratégico ou revisão sistemática que apresenta limitações reais com dados e agenda concreta de pesquisa.
  - Operação: reestruturar;concretizar
- **V027** (sev 2, escopo: ChatGPT;Claude): Fecho aforístico de impacto artificial ("E isso muda tudo.", "Simples assim.", "Ponto final.", "O resto é ruído.")
  - Gatilho: ≥2 microfrases de efeito no mesmo texto ou 1 fecho grandiloquente sem mecanismo explicado antes.
  - Aceitável: Crônica, coluna autoral ou copy publicitária com voz estabelecida - no máximo 1 vez no texto inteiro, sustentada por argumento forte antes dela.
  - Operação: cortar;concretizar
- **V028** (sev 3, escopo: geral): Sobras de comunicação colaborativa de chatbot ("Espero que isso ajude!", "Claro! Aqui está...", "Se quiser, posso adaptar...")
  - Gatilho: 1 ocorrência em qualquer texto destinado a publicação, entrega acadêmica ou comunicação externa.
  - Aceitável: Apenas dentro de uma conversa interativa real onde o remetente de fato está respondendo a um pedido direto.
  - Operação: cortar

### Retórica e sintaxe artificial (6 padrões)

- **V029** (sev 3, escopo: geral): Paralelismo negativo mecânico ("Não é apenas X, é Y", "Não se trata de X, mas de Y", "É mais do que X - é Y")
  - Gatilho: ≥2 ocorrências no mesmo texto, ou 1 ocorrência em texto curto (<400 palavras) quando X não é um erro real do leitor.
  - Aceitável: Quando existe equívoco real do público (≤1 em texto >1.000 palavras) ou em delimitações conceituais, técnicas e jurídicas concretas (ex.: "não decorre de lacuna normativa, mas de critérios distintos"; "depende de X, e não de Y").
  - Operação: reestruturar
- **V030** (sev 2, escopo: ChatGPT): Enquadramento corretivo excessivo do ChatGPT pós-2025 ("não é simplesmente X", "não estabelece por si só", "deve ser tratado como X em vez de Y")
  - Gatilho: ≥2 construções corretivas desse tipo em 500 palavras sem controvérsia factual concreta.
  - Aceitável: Parecer técnico, revisão por pares ou checagem de fatos que realmente precisa delimitar o alcance de uma evidência específica.
  - Operação: reestruturar;cortar
- **V031** (sev 2, escopo: geral): Regra dos três compulsiva (trios simétricos de adjetivos, substantivos ou cláusulas em cadeia)
  - Gatilho: ≥3 trios em 300 palavras ou ≥2 trios no mesmo parágrafo.
  - Aceitável: Uso pontual quando há de fato três elementos distintos e necessários (ex.: "prazo, escopo e orçamento" em gestão de projetos).
  - Operação: cortar;reestruturar
- **V032** (sev 2, escopo: geral): Perguntas retóricas em série autorrespondidas ("O resultado? Surpreendente.", "A verdade? É mais simples do que parece.")
  - Gatilho: ≥2 perguntas autorrespondidas em 400 palavras, ou padrão fixo "O resultado? / O motivo? / A solução?".
  - Aceitável: Uma pergunta genuína na abertura de crônica, entrevista ou aula para engajar o leitor em uma dúvida real.
  - Operação: reestruturar
- **V033** (sev 2, escopo: ChatGPT;Claude): Fragmentos nominais curtos em par de contraste ("Não é um detalhe. É uma decisão de arquitetura.", "Sem atalho. Só processo.")
  - Gatilho: ≥2 pares de microfrases ou fragmentos curtos de contraste (nominais ou com cópula "é/não é") em texto curto (≤500 palavras), ou 1 par em coocorrência com V008/V027/V029.
  - Aceitável: Uso raro em crônica, narrativa ou título publicitário onde a quebra rítmica acompanha uma virada real de sentido.
  - Operação: reestruturar
- **V034** (sev 2, escopo: geral): Variação artificial de sinônimos ("elegant variation") para evitar repetir o termo exato
  - Gatilho: ≥3 denominações diferentes para o mesmo objeto técnico/conceito no mesmo parágrafo.
  - Aceitável: Prosa literária/crônica onde retomar com epíteto ou pronome acrescenta informação nova sem confundir o referente.
  - Operação: substituir

### Pragmática, tom e integridade factual (8 padrões)

- **V035** (sev 3, escopo: geral): Bajulação reflexa ("sycophancy / glazing": "Excelente pergunta!", "Você tem toda razão!", "Ótima observação!")
  - Gatilho: 1 abertura elogiosa genérica sem apontar o mérito concreto da fala.
  - Aceitável: Reconhecimento específico e honesto de uma contribuição real ("Você pegou um bug real na linha 42 - faltava validar nulos").
  - Operação: cortar;concretizar
- **V036** (sev 2, escopo: geral): Hedging empilhado e evasividade ("pode potencialmente", "tende a sugerir em certos contextos", "depende de diversos fatores")
  - Gatilho: ≥2 atenuadores na mesma frase ("pode potencialmente ajudar a") ou frase "depende de diversos fatores" sem listar o critério decisivo.
  - Aceitável: Incerteza científica ou jurídica genuína expressa com UM qualificador preciso e a condição explícita ("se a amostra for menor que 30, o erro aumenta").
  - Operação: cortar;concretizar
- **V037** (sev 2, escopo: geral): Falso equilíbrio automático ("both-sidesism": "Por um lado... por outro lado..." mesmo diante de consenso ou tese pedida)
  - Gatilho: Estrutura simétrica "Por um lado [X]; por outro lado [Y]; no fim, cabe avaliar..." em texto opinativo ou decisório.
  - Aceitável: Análise de decisão genuinamente equilibrada (trade-off real) ou reportagem sobre controvérsia aberta onde os pesos de cada lado são explicados.
  - Operação: reestruturar;concretizar
- **V038** (sev 2, escopo: geral): Predomínio de Julgamento e Apreciação abstrata sobre Afeto e experiência concreta (tom distanciado de manual)
  - Gatilho: Ausência total de marca de experiência/detalhe específico em texto pessoal, opinativo ou de blog.
  - Aceitável: Relatórios técnicos, laudos, artigos científicos e textos institucionais em que a impessoalidade é norma do gênero.
  - Operação: concretizar;reestruturar
- **V039** (sev 2, escopo: Claude): Postura terapêutico-reflexiva e cautelosa do Claude ("sente com isso", "vale ponderar com gentileza", "empurrãozinho gentil", lembretes de bem-estar)
  - Gatilho: 1 ocorrência de linguagem terapêutica em tarefa técnica, executiva ou factual.
  - Aceitável: Apoio emocional explicitamente pedido pelo usuário ou texto sobre saúde mental/psicoterapia.
  - Operação: cortar;substituir
- **V040** (sev 2, escopo: Grok): Tom provocador/sarcástico forçado e retórica categórica sem hedging ("maximally truth-seeking") do Grok
  - Gatilho: Sarcasmo gratuito em texto informativo ou afirmação taxativa de dado não verificado/controverso sem fonte.
  - Aceitável: Coluna satírica assumida ou humor autoral contextualizado, sem distorcer fatos não verificados.
  - Operação: reestruturar;concretizar
- **V041** (sev 3, escopo: geral): Atribuição vaga de autoridade ("Especialistas apontam", "Críticos argumentam", "Estudos recentes mostram", "Com base no conhecimento geral")
  - Gatilho: ≥2 atribuições anônimas no mesmo texto sem citação nominal correspondente.
  - Aceitável: Resumo introdutório que nomeia as fontes concretas logo na frase seguinte.
  - Operação: concretizar;cortar
- **V042** (sev 3, escopo: Gemini;Grok): Invenção de fontes/exemplos nomeados ou auto-citação circular (Gemini em notícias/contos; Grokipedia em citações a X/chats)
  - Gatilho: Qualquer nome próprio, instituição ou dado citado sem fonte verificável em texto não-ficcional.
  - Aceitável: Ficção explicitamente assumida ou exemplos didáticos marcados claramente como hipotéticos ("Suponha uma loja fictícia...").
  - Operação: cortar;concretizar
