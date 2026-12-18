# Ferramenta `rdk`

O `rdk` é a ferramenta de linha de comando do SDK3 (instalador Windows: https://firecast.app/para-programadores/, versão 3.7b).
**Todos os comandos rodam dentro de `plugin/`**, onde está o `module.xml`.

| Comando | O que faz |
|---|---|
| `rdk p` | Transforma a pasta atual num projeto de plugin: cria o `module.xml` (se não existir) e copia a API Lua para `sdk/`. |
| `rdk c` | Compila. Valida `module.xml`, sintaxe dos `.lua`, sintaxe/tags/atributos dos `.lfm`; converte `.lfm` → `.lua`; empacota tudo em `output/<nome-da-pasta>.rpk` (aqui: `plugin/output/plugin.rpk`). |
| `rdk i` | Compila e instala no Firecast. Com o Firecast aberto, descarrega, instala e recarrega o plugin; fechado, a instalação vale na próxima abertura. Se houver erro de compilação, não instala. |
| `rdk pdf` | Ferramenta para gerar ficha a partir de PDF editável (não usamos). |
| `rdk lfm` | Utilitário relacionado a arquivos `.lfm` (não documentado aqui). |

## O que entra no `.rpk`

O `rdk c` empacota **o conteúdo da pasta do projeto** — por isso o plugin fica isolado em `plugin/`, longe de
`docs/`, `.claude/` e `.git/`.

Observado no `.rpk` da ficha do Ambesek: entraram os forms, `imagens/`, `sdk/` e o `README.md`; a pasta
`__Material Plugin T20` **ficou de fora** (pastas iniciadas por `_` parecem ser ignoradas) e `output/` também.
→ Material de trabalho que precisar ficar dentro de `plugin/` vai numa pasta começando com `__`.

Para conferir o conteúdo de um `.rpk`: ele é um arquivo ZIP (copie e renomeie para `.zip`).

## Fluxo de trabalho

1. Editar forms em `plugin/forms/`.
2. `rdk c` — precisa compilar sem erros (o agente faz isso a cada mudança).
3. `rdk i` — o Paulo instala e testa no Firecast.
4. Ao lançar versão: incrementar `<version>` no `module.xml` e publicar o `.rpk` nas Releases do GitHub.

## Erros comuns

- **`dataType` diferente do `<id>`** do `module.xml` → a ficha não aparece/não abre.
- **Nome na lista de criação de fichas** = atributo `title` do formulário raiz (`Main.lfm`), e não o `<name>` do `module.xml` (esse aparece na lista de plugins).
- **`<` ou `&` em código Lua fora de CDATA** quebra o XML. Envolva o Lua em `<![CDATA[ ... ]]>` ou use `&lt;` / `&amp;`.
- **Atributo com nome errado** (ex.: `fontsize`) → erro do `rdk c`. Confira em [componentes-lfm.md](componentes-lfm.md).
- **`id` inválido**: precisa ter 5 a 40 caracteres, apenas letras, números, `_` e `.`.
