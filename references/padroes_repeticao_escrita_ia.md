# Catálogo de Padrões Proibidos de Escrita por IA (Português)

> **DIRETRIZ ESTRITA:** Os padrões listados neste documento **NÃO DEVEM SER UTILIZADOS DE FORMA ALGUMA** na revisão, reescrita ou criação de textos. Este catálogo serve como lista de bloqueio (*blocklist*) e guia de detecção.

> **Fontes:** [Wikipedia:Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing), [tropes.fyi](https://tropes.fyi), estudos publicados na *Science Advances* (Kobak et al., 2025) e *PNAS* (Reinhart et al., 2025), além de levantamentos sobre textos em língua portuguesa.

---

## Por que esses padrões surgem?

Os Grandes Modelos de Linguagem (LLMs) operam por probabilidade estatística, tendendo à **regressão à média** (escolhem as palavras e estruturas mais seguras, neutras e frequentes). Depois, passam pelo ajuste por instruções (RLHF), que reforça um tom polido, didático, positivo e estruturado. Como resultado, detalhes específicos e raros dão lugar a fórmulas genéricas, construções simétricas e clichês repetitivos.

---

## 1. Padrões de Conteúdo e Retórica (PROIBIDOS)

### 1.1. Ênfase indevida em importância, legado e tendências amplas
Nunca inflar a relevância de assuntos comuns conectando fatos simples a "movimentos históricos" ou "legados duradouros":
* *"destaca-se como..."*, *"serve como..."*, *"atua como..."*, *"ergue-se como..."*
* *"é um testemunho de..."*, *"é um lembrete de..."*
* *"desempenha um papel crucial / fundamental / central / vital / decisivo"*
* *"ressalta / destaca / sublinha a importância / relevância de..."*
* *"reflete tendências mais amplas"*, *"faz parte de uma história / movimento maior"*
* *"simbolizando seu legado duradouro"*, *"deixando uma marca indelével"*, *"profundamente enraizado"*
* *"preparando o terreno para..."*, *"marcando um ponto de virada"*, *"representa uma mudança significativa"*
* *"cenário em constante evolução"*, *"panorama em transformação"*, *"ponto focal"*

### 1.2. Alegações de que o tema "moldou discussões e debates"
* *"moldou conversas / discussões / debates sobre..."*
* *"gerou debates sobre [X, Y e Z]"*
* *"despertou reflexões mais amplas sobre..."*, *"levantando questões filosóficas / éticas sobre..."*

### 1.3. Ênfase artificial em notoriedade, mídia e registros
* *"cobertura independente"*, *"veículos de mídia locais / regionais / nacionais"*
* *"publicações especializadas"*, *"mídia de negócios / tecnologia"*
* *"citado / destacado / perfilado / amplamente documentado em..."*
* *"Registros / bancos de dados / documentos oficiais identificam / listam / descrevem [sujeito] como..."*
* *"Seu currículo institucional também registra / lista..."*, *"consta em..."*
* *"mantém uma presença digital ativa / forte"*, *"mantém presença nas redes sociais"*

### 1.4. Análises superficiais com gerúndio no fim da frase
Estudos (*PNAS*, 2025) mostram que modelos ajustados por instruções usam orações participiais de **2 a 5 vezes mais** que humanos. **Proibido** pendurar gerúndios no final das frases para forçar uma conclusão profunda:
* *"...destacando sua importância."* / *"...sublinhando seu papel."* / *"...enfatizando a necessidade de..."*
* *"...garantindo assim que..."* / *"...refletindo / simbolizando..."*
* *"...contribuindo para o desenvolvimento..."* / *"...fomentando / cultivando..."*
* *"...abrangendo..."* / *"...aprimorando..."* / *"...oferecendo insights valiosos..."*
* *"...alinhando-se / ressoando com..."*

### 1.5. Expressões vagas de conexão ou associação
Prefira sempre a relação direta (ex.: *"foi diretor da empresa"*). **Proibido** usar:
* *"em conexão com..."*, *"conectado a / com..."*
* *"em associação com..."*, *"associado a..."* (*"particularmente associado a"*, *"amplamente associado a"*)

### 1.6. Atribuições vagas e supergeneralização (*Weasel words*)
* *"Relatórios do setor"*, *"Observadores apontam"*, *"Especialistas argumentam"*, *"Alguns críticos afirmam"*
* *"diversas fontes / publicações"* (quando há apenas uma ou duas)
* *"descrito na literatura acadêmica"*, *"pesquisadores modernos tratam..."*
* *"tais como..."* antes de listas que já são completas.

### 1.7. Conclusões em esboço sobre "desafios e futuro"
* *"Apesar de seu [sucesso / crescimento / legado], [sujeito] enfrenta diversos desafios..."*
* *"Apesar desses desafios..."*
* Títulos como *"Desafios e Legado"*, *"Desafios e Perspectivas Futuras"*, *"Visão de Futuro"*, *"Prêmios e Reconhecimento"*.

---

## 2. Vocabulário, Expressões e Gramática em Português (PROIBIDOS)

### 2.1. Lista de bloqueio lexical (Vocabulário de IA)
Evite estritamente estas palavras (salvo quando exigidas por terminologia técnica exata):

* **Verbos proibidos:** `mergulhar` (*"Vamos mergulhar nesse tema"*), `alavancar`, `impulsionar`, `desbloquear` (*"desbloquear o seu potencial"*), `navegar` (*"navegar pelas complexidades"*), `destacar`, `sublinhar`, `ressaltar`, `fomentar`, `aprimorar`, `otimizar`, `catalisar`, `orquestrar`, `ostentar`, `consolidar`, `alinhar-se com`.
* **Substantivos abstratos clichês:** `tapeçaria`, `jornada`, `ecossistema`, `cenário`, `panorama`, `paradigma`, `sinergia`, `farol`, `pilar`, `pedra angular`, `testemunho`, `entrelaçamento` / `interação`, `complexidades` / `sutilezas`.
* **Adjetivos grandiosos:** `crucial`, `fundamental`, `essencial`, `robusto`, `abrangente`, `transformador`, `inovador`, `dinâmico`, `vibrante`, `duradouro`, `meticuloso`, `intrincado`, `ímpar`, `multifacetado`, `valioso`, `notável`, `decisivo`.
* **"Advérbios mágicos":** `silenciosamente`, `profundamente`, `fundamentalmente`, `notavelmente`, `indiscutivelmente`, `crescentemente`, `meticulosamente`, `amplamente`, `particularmente`.
* **Conectivos e transições em excesso:** `Além disso,` (iniciando vários parágrafos), `Ademais,`, `Vale ressaltar que...`, `Cabe destacar que...`, `É importante notar que...`, `Em suma,`, `Por conseguinte,`, `Não obstante,`, `Em última análise,`.

### 2.2. Evitação de verbos simples (`é` / `são` / `tem`)
Nunca troque verbos diretos por circunlóquios:
* **Não use no lugar de `é` / `são`:** *"serve como"*, *"atua como"*, *"funciona como"*, *"opera como"*, *"representa um(a)"*, *"marca o(a)"*, *"refere-se a"*.
* **Não use no lugar de `tem`:** *"ostenta"*, *"apresenta"*, *"dispõe de"*, *"oferece"*, *"mantém"*.
* **Não use construções infladas:** *"iniciou sua trajetória como"* ou *"aventuro-se na política como"* no lugar de *"foi"*.

### 2.3. Nominalizações excessivas
Não substitua ações diretas por substantivos abstratos derivados (*implementação*, *transformação*, *sustentabilidade*, *robustez*). Prefira verbos ativos.

### 2.4. Paralelismos negativos e contrastes dramáticos
**Proibidos:**
* *"Não se trata apenas de X — trata-se de Y"*, *"Não apenas [faz X], mas também [faz Y]"*.
* *"Não é X, é Y"*, *"Em vez de simplesmente X, [sujeito] faz Y"*.
* *"priorizando Y em vez de X"*.
* *"Não X. Não Y. Apenas Z."*

### 2.5. Perguntas retóricas com resposta imediata
**Proibidas:**
* *"O resultado? Surpreendente."*
* *"A verdade? É mais simples do que parece."*
* *"O segredo? Consistência."*

### 2.6. Regra de Três
Não agrupe ideias, adjetivos ou exemplos mecanicamente em trios (*"<adjetivo>, <adjetivo> e <adjetivo>"*, *"3 pilares"*, *"3 passos"*, *"da ideação à execução e ao impacto"*).

---

## 3. Estrutura, Aberturas, Fechamentos e Formatação (PROIBIDOS)

### 3.1. Aberturas clichê
* *"No cenário digital acelerado de hoje..."*
* *"No mundo dinâmico de..."*
* *"Em um mundo onde..."*
* *"À medida que navegamos pelas complexidades de..."*
* *"Em sua essência..."* / *"No cerne da questão..."*

### 3.2. Conclusões moralizantes, otimistas ou engessadas
* *"Em conclusão,"*, *"Em resumo,"*, *"Em suma,"*, *"Olhando para o futuro,"*
* *"Assim, pavimentamos o caminho para um amanhã mais..."*
* *"Em última análise, o segredo é..."*

### 3.3. Simetria artificial e listas
* Parágrafos com tamanhos artificialmente idênticos.
* Listas disfarçadas em prosa (*"O primeiro..."*, *"O segundo..."*, *"O terceiro..."*).
* Marcadores iniciados obrigatoriamente por `**Palavra-chave:** descrição...`.

### 3.4. Pontuação e estilo visual
* **Travessões (`—`) em excesso** com espaços ao redor no meio das frases.
* **Dois-pontos seguidos de maiúscula** sem necessidade gramatical.
* **Aspas e apóstrofos curvos (`“”`, `’`)** em contextos de texto simples.
* **Excesso de negrito** na prosa e títulos em *Title Case* (Iniciais Maiúsculas Em Todas As Palavras).
* **Emojis e decoradores Unicode** (`✨`, `🚀`, `📌`, `→`) fora de contexto informal explícito.
* **Vazamento de Markdown** (`**`, `#`, `---`, ```` ``` ````) em ambientes de texto puro.

---

## 4. Avisos Evasivos, Comunicação de Chatbot e Placeholders (PROIBIDOS)

* **Avisos didáticos/evasivos:** *"É importante notar que..."*, *"Vale lembrar que..."*, *"É crucial diferenciar..."*, *"Embora detalhes específicos sejam limitados nas fontes disponíveis..."*, *"Com base nas informações disponíveis..."*, *"mantém um perfil discreto"*, *"[Afirmação] deve ser tratada como [X] em vez de [Y]"*, *"não estabelece por si só que..."*, *"não deve ser confundido com..."*.
* **Comunicação de assistente vazada:** *"Com certeza!"*, *"Claro!"*, *"Espero que isso ajude!"*, *"Você tem toda razão!"*, *"Gostaria que eu..."*, *"Se precisar de mais alguma coisa, é só avisar"*.
* **Placeholders não preenchidos:** `[Nome do Projeto]`, `2025-XX-XX`, `https://example.com/fonte1`, `INSIRA_A_URL_AQUI`, `?utm_source=chatgpt.com`.

---

## 5. Clichês em Ficção e Narrativa Criativa (PROIBIDOS)

* **Nomes padrão:** **Elara**, *Kael*, *Vael*, *Cassian*.
* **Muleta sensorial do ozônio:** *"o cheiro de ozônio invadiu o ar / suas narinas"*.
* **Reações físicas repetitivas:** *"um arrepio percorreu sua espinha"*, *"a respiração falhou / prendeu"*, *"os olhos se arregalaram"*, *"o queixo caiu"*, *"sorriso predatório"*, *"mordendo o lábio"*.
* **Metáforas melodramáticas:** *"uma sinfonia de caos / destruição / batimentos cardíacos"*, *"uma cacofonia de violência"*, *"um testemunho silencioso de..."*.

---

## 6. Indicadores Históricos e Variação Elegante (PROIBIDOS)

* **Linguagem promocional / de guia turístico:** *"ostenta uma..."*, *"aninhado no coração de..."*, *"beleza natural deslumbrante"*, *"rica herança cultural"*, *"experiência inesquecível"*, *"compromisso inabalável com..."*, *"ampla gama de..."*.
* **Corte de conhecimento:** *"Até a minha última atualização de conhecimento..."*.
* **Resumos repetitivos:** Seções terminando com *"Em resumo..."* ou *"Em conclusão..."*.
* **Variação elegante (*Elegant variation*):** Trocar o mesmo conceito por sinônimos artificiais em sequência apenas para evitar repetir a palavra exata (ex.: *"restrições do realismo socialista"* → *"limitações artísticas soviéticas"* → *"normas estéticas impostas pelo Estado"* → *"amarras do regime"*). Repetir o termo claro e exato é melhor que inventar sinônimos rebuscados.

---

## 7. O que NÃO é um indicador confiável (Falsos Positivos)

Não reprove um texto humano apenas por apresentar:
* Gramática correta por si só.
* Mistura natural de registros (formal e casual).
* Tom formal ou acadêmico genuíno (sem os clichês acima).
* Um conectivo isolado (um único *"Além disso"* ou *"Portanto"*).
