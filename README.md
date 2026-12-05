# carrossel

> Skill para agentes de IA (Claude Code, Codex, Antigravity e outros que leem `SKILL.md`) · grupo **Design e visual**
> Autor: **Dionatha Rodrigues - Club Martech** · licença MIT

Cria, revisa e organiza carrosséis para Instagram e LinkedIn, escolhendo universo, formato editorial e estilo a partir de referências com páginas internas verificadas; usa o gerador existente e confere preview e exportação.

**Quando usar.** Use para carrossel, slides para Instagram, post com várias imagens, avaliar modelos ou exportar slides. Não usar para peça única (infograficos), capa de artigo (imagens-de-destaque) ou vídeo.

**Quando não usar.** —

Funciona para qualquer empresa, nicho, mercado e país: o que é do seu negócio vem da configuração abaixo,
não do texto da skill.

## Como usar

1. Abra o agente na raiz do projeto, onde estão o CONTEXTO-DO-PROJETO.md e o marca.json (sem marca.json, a skill deriva uma identidade provisória e avisa).
2. Peça o carrossel dizendo tema, canal (Instagram ou LinkedIn), objetivo e o conteúdo ou os fatos que já tem; indique o universo (marca, pessoa ou cliente).
3. Aprove a sequência proposta (função de cada página) antes da composição; para pessoa real, forneça a foto original autorizada.
4. Confira todas as páginas exportadas, na ordem, em tamanho de celular; publicar é uma autorização à parte.

## Exemplo

**Pedido ao agente:**

> Faz um carrossel de Instagram para a minha padaria artesanal em Lisboa: por que o pão fica duro no segundo dia e como conservar. Tom caloroso, fotos do meu acervo.

**O que você recebe:**

Roteiro de 7 páginas com a dor na capa ("O pão de ontem já não é pão?"), contexto, mecanismo da retrogradação do amido, três formas de conservar, exemplo visual e fecho com convite para guardar o post; paleta e fontes tiradas do marca.json; uma foto de origem por página, sem repetição; exportação em 1080x1350 conferida página a página, com lista de limitações.

## O que vem no repositório

```
SKILL.md
agents/
  openai.yaml
references/
  biblioteca-de-prompts.md
  contexto-do-projeto.md
  especializacoes-por-conteudo.md
  interface.md
  preservacao-de-identidade.md
  produtos-e-personalidades.md
  referencias-de-sequencias.md
  universo-sem-identidade.md
```

## Configuração

## Contexto do projeto

A skill se adapta ao seu negócio, mercado e país pelo arquivo `CONTEXTO-DO-PROJETO.md` na raiz do projeto
(ou o caminho em `CONTEXTO_PROJETO`). O modelo completo vem neste repositório
(`CONTEXTO-DO-PROJETO.modelo.md`); a skill lê só os campos abaixo. Se faltar algum, o agente pergunta só o que
a tarefa precisa e oferece gravar — nunca inventa.

| Campo | O que é / exemplo |
| --- | --- |
| `marca.nome` | Empresa Exemplo |
| `marca.config_visual` | caminho do `marca.json` (paleta, fontes, logo) |
| `marca.tom_de_voz` | ex.: direto e próximo; técnico e sóbrio; divertido |
| `marca.palavras_evitar` | termos que a marca não usa |
| `mercado.idioma` | ex.: pt-BR, pt-PT, es-MX, en-US |
| `publico.principal` | quem compra/usa, em uma frase |
| `publico.dores` | 3 a 5 dores |
| `canais.ativos` | site, blog, e-mail, Instagram, LinkedIn, YouTube, WhatsApp, comunidade, mídia paga… |
| `operacao.repositorio_ativos` | onde ficam imagens, vídeos, sons (ver `ATIVOS_DIR`) |
| `operacao.aprovacao` | quem aprova antes de publicar |

Detalhes, exemplos e o que acontece sem cada campo: `references/contexto-do-projeto.md` dentro da skill.

### Variáveis de ambiente

Esta skill **não lê variável de ambiente**.

## Identidade visual (`marca.json`)

Os scripts e modelos visuais leem cores, fontes e logo do `marca.json` (caminho em `MARCA_CONFIG`; padrão
`marca.json` na raiz do projeto). Sem ele, usam uma paleta neutra e avisam. Partida: `marca.exemplo.json`
deste repositório. Para criar a identidade do zero, use a skill
[`identidade-de-marca`](https://github.com/clubmartech/skill-identidade-de-marca).

## Requisitos

Nenhum programa extra: a skill é método em Markdown que o agente lê e aplica.

## Instalação

```bash
gh repo clone clubmartech/skill-carrossel
cd skill-carrossel
./instalar.sh                                  # Claude Code, para você (~/.claude/skills)
./instalar.sh claude --projeto ~/meu-projeto   # só num projeto (recomendado: já prepara o contexto)
```

Outros agentes: `./instalar.sh codex` (`~/.agents/skills`), `./instalar.sh antigravity`
(`~/.antigravity/skills`) ou `./instalar.sh todos`. Qualquer agente que leia `SKILL.md` com frontmatter
`name` + `description` funciona: copie a pasta da skill para onde ele procura skills.

Versão já instalada é guardada ao lado como `.<nome>.antes-<data>`; nada é apagado.

Com `--projeto`, o instalador também cria no projeto o `CONTEXTO-DO-PROJETO.md` (a partir do modelo) e o
`marca.json` (a partir do exemplo), **só se ainda não existirem**. Preencha os dois com os dados do seu negócio.

Depois, abra uma sessão nova do agente.

## Como conferir

1. Abra uma sessão nova e peça algo que case com "Quando usar".
2. O agente deve carregar a skill `carrossel` (no Claude Code, `/skills` lista as instaladas).


## Skills relacionadas

Da mesma suíte (cada uma tem repositório próprio e todas estão em [`Skills`](https://github.com/clubmartech/Skills)). Sem elas, esta skill funciona e só não encaminha:

- [`acervo-de-midia`](https://github.com/clubmartech/skill-acervo-de-midia)
- [`carrossel-direcao-visual`](https://github.com/clubmartech/skill-carrossel-direcao-visual)
- [`carrossel-estruturas`](https://github.com/clubmartech/skill-carrossel-estruturas)
- [`componentes-visuais-layout`](https://github.com/clubmartech/skill-componentes-visuais-layout)
- [`identidade-de-marca`](https://github.com/clubmartech/skill-identidade-de-marca)
- [`imagens-de-destaque`](https://github.com/clubmartech/skill-imagens-de-destaque)
- [`infograficos`](https://github.com/clubmartech/skill-infograficos)
- [`redacao-editorial`](https://github.com/clubmartech/skill-redacao-editorial)
- [`roteador-de-skills`](https://github.com/clubmartech/skill-roteador-de-skills)

---

**Autor:** Dionatha Rodrigues - Club Martech · [clubmartech.com.br](https://clubmartech.com.br) · Licença [MIT](LICENSE): use, adapte e redistribua mantendo o aviso de copyright.
