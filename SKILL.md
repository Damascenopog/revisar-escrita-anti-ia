---
name: revisar-escrita-anti-ia
description: >-
  Revisa, reescreve e audita textos em português para eliminar completamente padrões de
  repetição, clichês, vícios estruturais e vocabulário típico de Inteligência Artificial.
  Use esta skill sempre que o usuário pedir para revisar, humanizar, reescrever, editar ou
  escrever textos em português sem soar como IA. Os padrões listados são estritamente
  proibidos e NÃO devem ser utilizados de forma alguma.
---

# Revisão e Escrita Anti-IA (Português)

Esta skill define regras estritas para **revisar, reescrever e produzir textos em português com naturalidade humana**, eliminando qualquer vestígio de escrita robótica ou formulaica de LLMs.

> **REGRA INEGOCIÁVEL:** Os padrões, palavras, estruturas e clichês catalogados nesta skill e em sua referência **NÃO DEVEM SER UTILIZADOS DE FORMA ALGUMA** — nem no texto final revisado, nem em novos textos gerados a partir dela.

## Referência Obrigatória

Antes de revisar ou escrever qualquer texto, consulte o catálogo completo de padrões proibidos em:
- [Catálogo de Padrões Proibidos de Escrita por IA](./references/padroes_repeticao_escrita_ia.md)

## Fluxo de Trabalho (Passo a Passo)

### 1. Diagnóstico (Varredura de Padrões Proibidos)
Leia o texto-alvo (ou rascunho) e identifique todas as ocorrências das categorias abaixo:

1. **Vocabulário proibido e "advérbios mágicos":**
   - Verbos como `mergulhar`, `alavancar`, `impulsionar`, `desbloquear`, `navegar` (metafórico), `fomentar`, `catalisar`, `orquestrar`, `ostentar`.
   - Substantivos abstratos clichês como `tapeçaria`, `jornada`, `ecossistema`, `cenário`, `panorama`, `paradigma`, `sinergia`, `farol`, `testemunho`.
   - Adjetivos inflados (`robusto`, `abrangente`, `transformador`, `crucial`, `fundamental`, `ímpar`, `multifacetado`) e advérbios vazios (`silenciosamente`, `profundamente`, `fundamentalmente`, `notavelmente`).
   - Conectivos engessados (`Além disso` repetido, `Ademais`, `Vale ressaltar que`, `Cabe destacar que`, `Em suma`, `Por conseguinte`, `Em última análise`).
2. **Vícios sintáticos e gramaticais:**
   - **Gerúndio pendurado no fim da frase** para simular análise profunda (*"...destacando sua importância"*, *"...contribuindo para..."*, *"...garantindo que..."*).
   - **Evitação de verbos simples (`é`, `são`, `tem`):** uso artificial de *"serve como"*, *"atua como"*, *"representa um"*, *"ostenta"*, *"dispõe de"*.
   - **Nominalizações excessivas:** abuso de substantivos abstratos derivados (*implementação*, *robustez*, *sustentabilidade*) em vez de verbos diretos.
   - **Paralelismos negativos:** *"Não se trata apenas de X — trata-se de Y"*, *"Não é X, é Y"*, *"Não X. Não Y. Apenas Z."*
   - **Perguntas retóricas com resposta imediata:** *"O resultado? Surpreendente."*, *"A verdade? ..."*, *"O segredo? ..."*.
   - **Regra de Três:** agrupamento mecânico em trios (*"<adj>, <adj> e <adj>"*, *"3 pilares"*).
3. **Retórica inflada e conteúdo vago:**
   - Ênfase artificial em legado, impacto histórico ou *"moldar discussões/debates"*.
   - Expressões vagas de associação (*"em conexão com"*, *"associado a"*) no lugar do fato direto.
   - Atribuições vagas (*"Especialistas apontam"*, *"Relatórios do setor"*) sem fonte real.
   - Seções ou parágrafos no formato *"Desafios e Perspectivas Futuras"*.
4. **Aberturas, fechamentos e simetria artificial:**
   - Aberturas clichê (*"No cenário digital acelerado de hoje..."*, *"Em um mundo onde..."*).
   - Conclusões moralizantes ou otimistas (*"Assim, pavimentamos o caminho para..."*).
   - Parágrafos todos do mesmo tamanho ou listas disfarçadas (*"O primeiro... O segundo... O terceiro..."*).
5. **Pontuação e formatação robótica:**
   - Excesso de **travessões (`—`)** no meio das frases, dois-pontos seguidos de maiúscula sem necessidade, excesso de negrito na prosa, listas com `**Palavra-chave:** ...`, *Title Case* em títulos, emojis decorativos e vazamento de Markdown/fala de assistente.
6. **Clichês de ficção (se for texto narrativo):**
   - Nomes padrão (*Elara*, *Kael*, *Vael*, *Cassian*), cheiro de *ozônio*, reações físicas repetitivas (*"arrepio na espinha"*, *"respiração falhou"*, *"olhos se arregalaram"*, *"sorriso predatório"*) e metáforas como *"sinfonia de caos"*.

### 2. Reescrita e Humanização
Ao reescrever o texto, aplique estas substituições obrigatórias:

- **Use verbos diretos:** troque *"atua como um catalisador"* por *"impulsiona"* ou *"causa"*; troque *"serve como"* por *"é"*; troque *"ostenta"* por *"tem"*.
- **Corte o gerúndio analítico:** transforme `"...destacando a relevância do projeto."` em uma frase direta com fato concreto (ou remova o preenchimento).
- **Substitua abstrações por fatos concretos:** em vez de adjetivos genéricos (`robusto`, `inovador`), diga *o que* o objeto faz ou *como* funciona na prática.
- **Quebre a simetria:** varie o comprimento das frases (misture frases bem curtas com frases médias) e o tamanho dos parágrafos.
- **Elimine o "ar de palestra":** remova introduções grandiosas e conclusões moralizantes; comece direto no ponto e termine quando a informação acabar.
- **Preserve a voz do autor:** mantenha o sentido original, o registro (formal, técnico, informal) e os dados do usuário, sem inventar informações.

### 3. Verificação Final (Checklist Antes de Entregar)
Antes de apresentar o texto revisado ao usuário, confirme que:
- [ ] Nenhuma palavra da lista proibida apareceu sem necessidade técnica literal.
- [ ] Não há nenhum paralelismo negativo (*"Não apenas X, mas Y"* / *"Não é X, é Y"*).
- [ ] Não há gerúndios pendurados no fim de frases para "dar importância".
- [ ] Não há pergunta retórica seguida de resposta curta dramática.
- [ ] Não há excesso de travessões (`—`) ou listas com negrito mecânico.
- [ ] A abertura e o fechamento são diretos e naturais.

### 4. Formato da Entrega ao Usuário
Ao responder ao usuário após revisar um texto:
1. **Diagnóstico breve:** liste objetivamente quais padrões de IA foram encontrados e removidos.
2. **Texto revisado:** entregue a versão limpa, natural e pronta para uso.
