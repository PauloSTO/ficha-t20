# Ficha T20 — Plugin de ficha para Firecast

Plugin de ficha de personagem do sistema **Tormenta 20** para o **RRPG Firecast**, feito com o **SDK3 (RDK 3.7b)**.
Projeto pessoal e de aprendizado, versionado no GitHub e conduzido com o **BMAD Method**.

Referência de inspiração (não copiar sem dar crédito): ficha T20 do Ambesek, em
https://github.com/rrpgfirecast/firecast/tree/master/Plugins/Sheets/Ficha%20T20 (licença Apache 2.0 do repositório).

## Ambiente

- Windows. Pasta do projeto: `D:\Paulo\Projetos\Ficha T20`
- **Firecast SDK 3.7b (RDK)**, instalado pelo instalador oficial (https://firecast.app/para-programadores/). Fornece o comando `rdk`.
- **Firecast desktop**, para testar a ficha.
- Node.js 22+, usado só pelo BMAD (`npx bmad-method`). O plugin em si não usa Node.

Não há gerenciador de pacotes para o plugin. As bibliotecas Lua do Firecast (NDB, GUI, Dialogs, Firecast, Utils, VHD, Internet etc.)
já vêm com o SDK/Firecast. A pasta `plugin/sdk/` é só a ponte Lua para o código binário do Firecast e é **gerada pelo `rdk p`**.

## Comandos

Rodar sempre **dentro de `plugin/`** (onde está o `module.xml`), por exemplo `cd plugin && rdk c`:

| Comando | O que faz |
|---|---|
| `rdk c` | Compila: valida o `module.xml`, a sintaxe dos `.lua` e as tags e atributos dos `.lfm`, converte `.lfm` → `.lua` e gera `plugin\output\plugin.rpk` |
| `rdk i` | Compila e instala no Firecast (recarrega na hora se ele estiver aberto; se estiver fechado, instala na próxima abertura) |
| `rdk p` | Cria/atualiza o projeto e recopia a pasta `sdk/` |

**Regra:** depois de qualquer alteração em `.lfm`, `.xml` ou `.lua`, rode `rdk c` e só considere a tarefa pronta se compilar sem erros.
O teste visual e funcional no Firecast (`rdk i`) é feito pelo Paulo, então peça para ele testar e descreva o que deve ser verificado.

## Estrutura

```
CLAUDE.md, README.md, .gitignore
.claude/              skills do BMAD e settings.json (permissões do Claude Code)
docs/                 artefatos do BMAD (brief, PRD, arquitetura, histórias)
docs/referencia/      referência do SDK3: componentes, bibliotecas Lua, padrões, exemplos do Ambesek
plugin/               ← o projeto do rdk. Só o que está aqui entra no .rpk
  module.xml          manifesto (id, versão, nome, autor)
  forms/Main.lfm      formulário raiz (sheetTemplate)
  forms/*.xml         abas, incluídas no Main.lfm com <import>
  forms/*.lfm         forms de itens de lista (recordList)
  imagens/            imagens da ficha (referenciar como src="/imagens/x.png")
  sdk/                ponte Lua do SDK3, gerada pelo rdk p. NÃO editar
  output/             .rpk compilado. Não versionar
```

O plugin fica isolado em `plugin/` porque o `rdk c` empacota tudo da pasta do projeto: `docs/`, `.claude/` e `.git/`
não podem entrar no `.rpk`. Material de trabalho dentro de `plugin/` vai em pasta iniciada por `__` (o rdk ignora).

## Como uma ficha SDK3 funciona

- O formulário raiz tem `formType="sheetTemplate"` e `dataType="<id do module.xml>"`. O `dataType` precisa ser **idêntico** ao `<id>`.
- Cada aba é um `<form>` em arquivo próprio, incluído no formulário principal.
- Os campos se ligam aos dados da ficha por `field="nomeDoCampo"`. No Lua, o valor fica em `sheet.nomeDoCampo`.
- A lógica fica em `<script><![CDATA[ ... ]]></script>` e em `<event name="onChange">` / `<dataLink>`.
- Para repetir blocos visuais, use `<template name="...">` com parâmetros `$(param)`. Para listas (ataques, magias, itens), use `recordList` com um form de item.
- Em eventos, sempre proteja com `if sheet == nil then return end`.

## Regras para o agente

1. **Não invente componentes, atributos ou funções do SDK3.** A IA conhece pouco o Firecast. Antes de usar algo novo, consulte
   `docs/referencia/` — `componentes-lfm.md` (todos os componentes, atributos e eventos), `bibliotecas-lua.md` (funções Lua),
   `estrutura-de-uma-ficha.md` (padrões) e `exemplos-ambesek/`. Na dúvida, confira em `plugin/sdk/rrpgGUI.lua` ou na documentação
   oficial (https://firecast.app/sdk3/RRPG%20SDK%203.html?Introducao.html). Se não encontrar, diga que não tem certeza e pergunte.
2. **O `<id>` do `module.xml` é definido uma vez e nunca muda**, porque mudar quebra as fichas já salvas. Ele precisa ser exclusivo
   ter de 5 a 40 caracteres e usar só letras, números, `_` e `.`. **O id deste plugin é `Paulo.FichaT20`** (igual ao `dataType` do `Main.lfm`).
3. **Nomes de `field` são contrato.** Depois de publicado, renomear um campo apaga o dado nas fichas existentes. Siga a convenção
   definida na arquitetura (`docs/`) e, se precisar renomear, escreva migração.
4. **Não edite `plugin/sdk/` nem `plugin/output/`.**
5. Ao lançar versão, incremente `<version>` no `module.xml`.
6. Textos da interface em **português do Brasil**. Não copie texto dos livros de Tormenta 20 (propriedade da Jambô): use só nomes e
   regras resumidas.
7. Prefira mudanças pequenas, uma aba ou funcionalidade por vez, compilando a cada passo.

## Regras de Tormenta 20

- A ficha atual (`Principal.xml`, `Anotacoes.xml`) é só um **teste mínimo**; seus nomes de campo são provisórios.
- Edição seguida: **(a definir no brief/PRD: edição Jogo do Ano, que usa só o modificador do atributo, ou a regra antiga
  com valor + modificador)**.
- As fórmulas (perícias, Defesa, PV/PM por classe, carga etc.) ficam documentadas no PRD em `docs/`. Use o PRD como fonte da
  verdade, e não a memória do modelo.

## BMAD

- Fluxo completo: analista (brief) → PM (PRD) → UX → arquiteto → PO/SM (histórias) → dev → code review.
- Os artefatos ficam em `docs/`. Antes de implementar, leia o PRD, a arquitetura e a história atual.
- Para dúvidas sobre o próximo passo, use a skill `bmad`.

## Git

- Repositório pessoal no GitHub. Commits pequenos, **um assunto por commit**: se a mudança mistura tipos (ex.: funcionalidade +
  documentação), faça commits separados com `git add <caminhos>`.
- `.gitignore` deve conter `output/`. Publique o `.rpk` nas Releases do GitHub, e não no repositório.
- Antes de commitar, rode `git status` e confira que nada de `output/` ou `.rpk` foi incluído.
- Commit e push só quando o Paulo pedir.

### Mensagens de commit

Convenção: https://dev.to/ishanmakadia/git-commit-message-convention-that-you-can-follow-1709

```
<tipo>(<escopo>): <assunto>
```

- **Tipo** (em inglês, sempre minúsculo):
  - `feat` — funcionalidade nova na ficha (aba, campo, cálculo, botão de rolagem)
  - `fix` — correção de bug
  - `docs` — só documentação (`docs/`, `README.md`, `CLAUDE.md`)
  - `refactor` — muda o código sem mudar comportamento (renomear, reorganizar)
  - `style` — só visual/formatação (cores, posições, fontes, indentação)
  - `perf` — desempenho
  - `test` — testes
  - `build` — empacotamento e versão (`module.xml`, SDK, `rdk`)
  - `chore` — manutenção que o jogador não vê (`.gitignore`, `.claude/`, BMAD)
- **Escopo** (opcional, um substantivo): a parte afetada. Use os nomes das abas ou áreas, por exemplo
  `ficha`, `principal`, `pericias`, `poderes`, `magias`, `equipamento`, `anotacoes`, `plugin`, `referencia`, `bmad`.
- **Assunto** em **português**, no **imperativo** ("adicione", "corrija", "remova" — não "adicionado" nem "adiciona"),
  começando com **minúscula**, **sem ponto final**, de preferência com até 72 caracteres.
- Se precisar explicar o porquê, deixe uma linha em branco e escreva um corpo curto em português.

Exemplos:

```
feat(pericias): adicione cálculo de bônus de treinamento por nível
fix(principal): corrija Defesa quando o campo de armadura está vazio
docs(referencia): documente o uso de dataScopeBox
style(magias): alinhe os campos do painel de detalhes
build: suba a versão para 0.2.0
chore: ignore arquivos temporários do editor
```
