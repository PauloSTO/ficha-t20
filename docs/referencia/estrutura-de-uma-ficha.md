# Estrutura de uma ficha SDK3 — conceitos e padrões

Padrões extraídos da Ficha T20 do Ambesek (arquivos completos em [exemplos-ambesek/](exemplos-ambesek/)) e do código da API em `plugin/sdk/`.

## Conceitos

- **Nó (node / NodeDatabase):** os dados da ficha ficam numa árvore de nós. Cada ficha é um nó; listas (ataques, magias) são nós filhos.
- **`sheet`:** dentro dos eventos, `sheet` é o nó de dados do formulário atual. `sheet.nivel` lê/grava o campo `nivel`. Pode ser `nil` enquanto a ficha carrega → sempre comece com `if sheet == nil then return end`.
- **`field`:** liga um componente a um campo do nó. O dado é salvo automaticamente — não há "salvar".
- **`self`:** o formulário atual; dá acesso a componentes pelo `name` (ex.: `self.rcl_magias`).
- **Valores são texto:** campos vindos de `edit` chegam como string. Use `tonumber(sheet.x) or 0` em contas.
- **Nomes de campo são contrato:** renomear um `field` depois de publicado faz as fichas existentes "perderem" o dado.

## Arquivo raiz e abas

```xml
<form name="frmFichaT20" formType="sheetTemplate" dataType="Paulo.FichaT20" title="Ficha T20" align="client" theme="dark">
    <tabControl align="client">
        <tab title="Principal">
            <import file="Principal.xml"/>
        </tab>
    </tabControl>
</form>
```

- O raiz é `.lfm`; as abas são `.xml` incluídas com `<import>` (não são compiladas sozinhas).
- Cada aba é um `<form name="frmX" align="client" theme="dark">` — normalmente com um `<scrollBox align="client">` por dentro.

## Campo calculado com `dataLink`

```xml
<dataLink fields="{'defesa_armadura', 'defesa_outros'}">
    <event name="onChange">
        <![CDATA[
        if sheet == nil then return end
        sheet.defesa = 10 + (tonumber(sheet.defesa_armadura) or 0) + (tonumber(sheet.defesa_outros) or 0)
        ]]>
    </event>
</dataLink>
<label field="defesa" .../>   <!-- exibe o resultado; label não deixa o usuário editar -->
```

- `field="x"` para um campo, `fields="{'a','b'}"` para vários. Parâmetros do evento: `field, oldValue, newValue`.
- Também existe `onChange` direto em `<edit>`, mas `dataLink` é mais claro para cálculos que dependem de vários campos.
- Cuidado com ciclos (A recalcula B que recalcula A).

## Componente reutilizável com `<template>`

```xml
<template name="atrBox">
    <edit field="$(field)_mod" width="100" height="84" horzTextAlign="center" fontSize="48"/>
</template>

<atrBox field="str"/>   <!-- gera um edit com field="str_mod" -->
<atrBox field="dex"/>
```

`$(param)` é substituído textualmente em atributos e no código Lua de dentro do template.

## Lista de itens com `recordList` + form de item

Na aba:
```xml
<button text="+" onClick="self.rcl_ataques:append()"/>
<recordList name="rcl_ataques" field="rcl_ataques" templateForm="frmAtaque" layout="vertical" align="client"/>
```

Form do item (arquivo `.lfm` próprio, ex.: `Ataque.lfm`):
```xml
<form name="frmAtaque" width="423" height="57" theme="dark">
    <edit field="nome" .../>
    <button text="x">
        <event name="onClick">
            Dialogs.confirmYesNo("Apagar este ataque?", function(ok) if ok then NDB.deleteNode(sheet) end end)
        </event>
    </button>
</form>
```

- Dentro do form do item, `sheet` é o **nó do item**, não a ficha inteira.
- `onCompare(nodeA, nodeB)` no recordList define a ordenação (retorna -1, 0, 1).
- Para o item enxergar valores da ficha (ex.: modificadores), o Ambesek **copia** os valores para cada item:
  `for _, n in ipairs(NDB.getChildNodes(sheet.rcl_ataques)) do n.str_mod = sheet.str_mod end`.
  Alternativa: `NDB.getParent(sheet)` a partir do item. Decidir na arquitetura.

## Painel de detalhes do item selecionado (`dataScopeBox`)

```xml
<recordList name="rcl_magias" field="rcl_magias" templateForm="frmItemNome" selectable="true">
    <event name="onSelect">
        local node = self.rcl_magias.selectedNode
        self.dsb_magia.node = node
        self.dsb_magia.visible = (node ~= nil)
    </event>
</recordList>

<dataScopeBox name="dsb_magia" visible="false">
    <edit field="nome"/>          <!-- campos do nó selecionado -->
    <textEditor field="descricao"/>
</dataScopeBox>
```

## Rolagem de dados no chat

```lua
local mesa = Firecast.getMesaDe(sheet)
if mesa == nil then return end            -- ficha aberta fora de uma mesa
local rolagem = Firecast.interpretarRolagem("1d20+" .. (tonumber(sheet.total) or 0))
mesa.activeChat:rolarDados(rolagem, "Ataque com espada")
```

Coloque o código num `<button>` (`onClick`). Um truque do Ambesek: botão semitransparente (`opacity="0.5"`) por cima do `label` do total.

## Outros componentes úteis

- `<comboBox items="{'For','Des'}" values="{'for','des'}" field="atributo_chave"/>` — `items` = o que aparece, `values` = o que grava.
- `<imageCheckBox checkedImage="/imagens/marcado.png" uncheckedImage="/imagens/desmarcado.png" field="treinado"/>`
- `<checkBox field="treinado" text="Treinado"/>`
- `<image field="avatar" editable="true" style="autoFit"/>` — imagem que o usuário pode trocar.
- `<richEdit field="historia"/>` — texto com formatação.

## Fundo com imagem (estilo do Ambesek)

O Ambesek desenha cada aba como uma imagem de 1000×1000 (`<image src="/imagens/1-Principal.png"/>`) e posiciona
`edit`s transparentes (`transparent="true"`) por cima, com `left`/`top` absolutos. Fica bonito, mas qualquer mudança
de layout exige editar a imagem. A alternativa é montar o visual com `layout`, `rectangle` e `label`. Decisão de UX/arquitetura.

## Verificação de nova versão

O `Main.lfm` do Ambesek, no `onNodeReady`, baixa o `.rpk` do GitHub (`Internet.download`), lê a versão com
`Firecast.Plugins.getRPKDetails` e compara com `Firecast.Plugins.getInstalledPlugins()`; se houver versão nova,
oferece abrir o link. Ver `exemplos-ambesek/Main.lfm`.
