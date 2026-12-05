# Contexto do projeto — campos que esta skill usa

Esta skill se adapta ao seu negócio pelo `CONTEXTO-DO-PROJETO.md` (ou o caminho em `CONTEXTO_PROJETO`) e pelo `marca.json` (`MARCA_CONFIG`). Ela não define a marca: aplica a que existir.

| Campo | Para que serve | Exemplo neutro | Obrigatório? |
|---|---|---|---|
| `marca.nome` | Assinatura do slide e do handle | Empresa Exemplo | sim |
| `marca.config_visual` | Caminho do `marca.json` (paleta, fontes, logo) | `./marca.json` | sim (sem ele: `universo-sem-identidade.md`) |
| `marca.tom_de_voz` | Voz dos títulos e legendas | direto, segunda pessoa | recomendado |
| `marca.palavras_evitar` | Vocabulário proibido nos slides | "revolucionário" | opcional |
| `mercado.idioma` | Idioma, formato de número e data | pt-PT, es-MX, en-US | sim |
| `publico.principal` / `publico.dores` | Título que nomeia a dor de quem lê | contadores de PME; fechamento do mês tarde | sim para peça social |
| `canais.ativos` | Canal de destino (Instagram, LinkedIn) e seus formatos | Instagram feed 4:5, LinkedIn documento | sim |
| `operacao.repositorio_ativos` | Onde ficam referências, prompts, modelos e peças (`ATIVOS_DIR`) | `./ativos/carrosseis` | recomendado |
| `operacao.aprovacao` | Quem aprova antes de publicar | a gerente de comunicação | sim |

## Universos

Um projeto pode ter mais de um universo visual: a **marca** (empresa, dado, produto, logo) e, se for o caso, a **pessoa** (rosto, autoria, opinião, direção pessoal) ou um **cliente**. Declare no contexto qual universo cada peça usa e onde está a identidade de cada um. Não imponha a fonte, a cor ou a CTA de um universo ao outro; universo sem identidade documentada segue [`universo-sem-identidade.md`](universo-sem-identidade.md).

## Repertório e executor

- **Repertório**: pasta de carrosséis aprovados, referências de terceiros (com a origem registrada), prompts ([`biblioteca-de-prompts.md`](biblioteca-de-prompts.md)) e modelos editáveis, em `$ATIVOS_DIR`. Cada fonte tem papel distinto (modelo, referência, apoio, peça própria); registre o papel no índice. Um catálogo antigo não representa todo o acervo, e registros de cartaz, retrato ou ícone não são carrosséis completos.
- **Executor**: o gerador/Studio do projeto (builders por tema, exportador). Verifique os temas realmente implementados e a renderização antes de chamar um tema de "implementado"; nomes históricos de builders podem diferir dos nomes na galeria.
- **Exportação**: o executor de referência usa viewport 420 × 525 e escala 1080/420 para PNG 1080 × 1350. Outras dimensões exigem recomposição e executor validado. Aguarde `document.fonts.ready` e as imagens carregadas, desative transições e confira cada arquivo final. Evite gerar `__pycache__` em pasta sincronizada.
- Exportação local já pedida não exige nova aprovação; prévia pedida isoladamente entrega prévia; publicação é outra ação.
- Fundo gradiente, barra de progresso e seta são componentes de um modelo, não obrigação de toda família visual.

## Sem o campo

- **Sem `marca.json`**: siga [`universo-sem-identidade.md`](universo-sem-identidade.md) e registre a identidade derivada como provisória.
- **Sem `canais.ativos`**: pergunte o canal; Instagram e LinkedIn têm proporções e densidades diferentes.
- **Sem `operacao.aprovacao`**: gere e exporte localmente; não publique.
- **Sem `mercado.idioma`**: pergunte; não assuma.
