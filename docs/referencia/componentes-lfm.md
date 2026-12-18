# Componentes de formulário (.lfm / .xml) — SDK3

> **Gerado automaticamente** a partir das declarações `props` / `eves` do arquivo `sdk/rrpgGUI.lua` (SDK 3.7b).
> Se um atributo ou evento **não está aqui**, ele provavelmente não existe — não invente. Confirme no `sdk/rrpgGUI.lua`.
> Os nomes dos atributos são *case-sensitive* (`fontSize`, não `fontsize`).

## Tags que não são componentes

Processadas pelo compilador (`rdk`), não pelo `rrpgGUI.lua`:

- `<script>` — código Lua do formulário (use `<![CDATA[ ... ]]>`).
- `<event name="onX">` — dentro de um componente, define o código Lua de um evento.
- `<import file="Arquivo.xml"/>` — insere outro arquivo de formulário (caminho relativo ao arquivo atual).
- `<template name="nome">` — bloco reutilizável; usado como uma tag `<nome param="..."/>`, e `$(param)` é substituído dentro dele.

## Atributos comuns a todos os controles visuais

`align` — enum, none \| top \| left \| right \| bottom \| client \| contents \| scale, `anchors` — set, left \| top \| right \| bottom, `bottom` — double, `cacheMode` — enum, none \| time, `canFocus` — bool, `cursor` — enum, `enabled` — bool, `grid` — table, somente leitura, `height` — double, `hint` — string, `hitTest` — bool, `left` — double, `margins` — bounds, `name` — string, `opacity` — double, `padding` — bounds, `parent` — table, `right` — double, `rotationAngle` — double, `rotationCenterX` — double, `rotationCenterY` — double, `scale` — double, `scaleX` — double, `scaleY` — double, `tabOrder` — int, `top` — double, `visible` — bool, `width` — double

Valores de `align`: none \| top \| left \| right \| bottom \| client \| contents \| scale

`margins` / `padding` usam tabela Lua: `margins="{left=10, top=5, right=10, bottom=5}"`.

**Eventos comuns:** `onClick(event)`, `onDblClick(event)`, `onEnter()`, `onExit()`, `onKeyDown(event)`, `onKeyUp(event)`, `onMouseDown(event)`, `onMouseEnter()`, `onMouseLeave()`, `onMouseMove(event)`, `onMouseUp(event)`, `onResize()`

## Componentes

### `<form>`

Formulário. O raiz da ficha usa formType="sheetTemplate" e dataType = id do module.xml. Abas importadas também são <form>.

Herança: Component → HierarchyObject → Control → Layout → Form

**Atributos próprios:** `dataType` — string, `description` — string, `formType` — enum, undefined \| sheetTemplate \| tablesDock, `frameRegion` — string, `frameStyle` — url, `isShowing` — bool, somente leitura, `lockWhileNodeIsLoading` — bool, `maxWidth` — double, `minWidth` — double, `scopeNode` — table, `theme` — enum, default \| light \| dark \| firecast, `title` — string

**Eventos próprios:** `onHide()`, `onNodeChanged()`, `onNodeReady()`, `onNodeUnready()`, `onScopeNodeChanged()`, `onShow()`

### `<tabControl>`

Conjunto de abas.

Herança: Component → HierarchyObject → Control → TabControl

### `<tab>`

Uma aba dentro do tabControl (title = nome da aba).

Herança: Component → HierarchyObject → Control → TabItem

**Atributos próprios:** `text` — string, `title` — string

### `<scrollBox>`

Área com rolagem.

Herança: Component → HierarchyObject → Control → ScrollBox

### `<layout>`

Contêiner invisível para agrupar e posicionar controles.

Herança: Component → HierarchyObject → Control → Layout

**Atributos próprios:** `frameRegion` — string, `frameStyle` — url

### `<flowLayout>`

Contêiner que organiza filhos (flowPart) em fluxo, útil para layout responsivo.

Herança: Component → HierarchyObject → Control → Layout → FlowPart → FlowLayout

**Atributos próprios:** `adjustHeightToLine` — bool, `autoHeight` — bool, `avoidScale` — bool, `contentHeight` — double, somente leitura, `contentWidth` — double, somente leitura, `frameRegion` — string, `frameStyle` — url, `horzAlign` — enum, leading \| center \| trailing \| justify, `lineSpacing` — double, `maxColumns` — int, `maxControlsPerLine` — int, `maxScaledWidth` — double, `maxWidth` — double, `minScaledWidth` — double, `minWidth` — double, `orientation` — enum, horizontal \| vertical, `stepSizes` — table, `vertAlign` — enum, leading \| center \| trailing

**Eventos próprios:** `onAfterLayoutCalc()`, `onBeforeLayoutCalc()`

### `<flowPart>`

Bloco dentro de um flowLayout.

Herança: Component → HierarchyObject → Control → Layout → FlowPart

**Atributos próprios:** `adjustHeightToLine` — bool, `avoidScale` — bool, `frameRegion` — string, `frameStyle` — url, `maxScaledWidth` — double, `maxWidth` — double, `minScaledWidth` — double, `minWidth` — double, `stepSizes` — table, `vertAlign` — enum, leading \| center \| trailing

### `<flowLineBreak>`

Força quebra de linha dentro de um flowLayout.

Herança: Component → HierarchyObject → Control → FlowLineBreak

**Atributos próprios:** `horzAlign` — enum, leading \| center \| trailing \| justify, `lineSpacing` — double

### `<popupForm>`

Formulário exibido como popup.

Herança: Component → HierarchyObject → Control → Layout → Form → PopupForm

**Atributos próprios:** `cancelable` — bool, `dataType` — string, `description` — string, `drawContainer` — bool, `formType` — enum, undefined \| sheetTemplate \| tablesDock, `frameRegion` — string, `frameStyle` — url, `isShowing` — bool, somente leitura, `lockWhileNodeIsLoading` — bool, `maxWidth` — double, `minWidth` — double, `movable` — bool, `placement` — enum, center \| bottom \| top \| left \| right \| topLeft \| topRight \| bottomLeft \| bottomRight \| mouse \| mouseCenter, `resizable` — bool, `scopeNode` — table, `theme` — enum, default \| light \| dark \| firecast, `title` — string

**Eventos próprios:** `onCancelRequest()`, `onHide()`, `onNodeChanged()`, `onNodeReady()`, `onNodeUnready()`, `onScopeNodeChanged()`, `onShow()`

### `<popup>`

Painel popup.

Herança: Component → HierarchyObject → Control → Layout → Popup

**Atributos próprios:** `autoScopeNode` — bool, `backOpacity` — double, `cancelable` — bool, `drawContainer` — bool, `frameRegion` — string, `frameStyle` — url, `node` — bool, `nodeObject` — table, `scopeNode` — bool

**Eventos próprios:** `onCalculateSize(dueToResize, width, height)`, `onCanClose(canceled)`, `onClose(canceled)`, `onNodeChanged()`, `onNodeReady()`, `onNodeUnready()`

### `<label>`

Texto não editável. Com field, exibe o valor de um campo (bom para valores calculados).

Herança: Component → HierarchyObject → Control → TextControl → Label

**Atributos próprios:** `autoSize` — bool, `field` — string, `fontColor` — color, `fontFamily` — string, `fontSize` — double, `fontStyle` — set, bold \| italic \| underline \| strikeout, `format` — string, `formatFloat` — string, `frameRegion` — string, `horzTextAlign` — enum, center \| leading \| trailing, `styledSettings` — set, family \| size \| style \| fontcolor \| other, `text` — string, `textTrimming` — enum, none \| character \| word, `vertTextAlign` — enum, center \| leading \| trailing, `wordWrap` — bool

### `<edit>`

Campo de texto de uma linha ligado a um field. type="number" restringe a números.

Herança: Component → HierarchyObject → Control → TextControl → Edit

**Atributos próprios:** `asNumber` — double, `decimalPlaces` — int, `enterKeyType` — enum, default \| done \| go \| next \| search \| send, `field` — string, `fontColor` — color, `fontFamily` — string, `fontSize` — double, `fontStyle` — set, bold \| italic \| underline \| strikeout, `frameRegion` — string, `horzTextAlign` — enum, center \| leading \| trailing, `isPasswordEdit` — bool, `keyboardType` — enum, default \| numbersAndPunctuation \| numberPad \| phonePad \| alphabet \| url \| email, `max` — double, `min` — double, `readOnly` — bool, `styledSettings` — set, family \| size \| style \| fontcolor \| other, `text` — string, `textPrompt` — string, `textTrimming` — enum, none \| character \| word, `transparent` — bool, `type` — enum, text \| number \| float, `vertTextAlign` — enum, center \| leading \| trailing, `wordWrap` — bool

**Eventos próprios:** `onChange()`, `onUserChange()`

### `<textEditor>`

Texto multilinha simples ligado a um field.

Herança: Component → HierarchyObject → Control → TextControl → TextEditor

**Atributos próprios:** `field` — string, `fontColor` — color, `fontFamily` — string, `fontSize` — double, `fontStyle` — set, bold \| italic \| underline \| strikeout, `horzTextAlign` — enum, center \| leading \| trailing, `readOnly` — bool, `styledSettings` — set, family \| size \| style \| fontcolor \| other, `text` — string, `textTrimming` — enum, none \| character \| word, `transparent` — bool, `vertTextAlign` — enum, center \| leading \| trailing, `wordWrap` — bool

**Eventos próprios:** `onChange()`

### `<richEdit>`

Editor de texto rico (formatação) ligado a um field.

Herança: Component → HierarchyObject → Control → RichEdit

**Atributos próprios:** `animateImages` — bool, `backgroundColor` — color, `defaultFontColor` — color, `defaultFontSize` — double, `field` — string, `hideSelection` — bool, `readOnly` — bool, `showToolbar` — bool

### `<comboBox>`

Lista de opções. items = textos exibidos, values = valores gravados no field.

Herança: Component → HierarchyObject → Control → ComboBox

**Atributos próprios:** `field` — string, `fontColor` — color, `fontFamily` — string, `fontSize` — double, `fontStyle` — set, bold \| italic \| underline \| strikeout, `frameRegion` — string, `horzTextAlign` — enum, center \| leading \| trailing, `items` — table, `text` — string, `textTrimming` — enum, none \| character \| word, `transparent` — bool, `value` — string, `values` — table, `vertTextAlign` — enum, center \| leading \| trailing, `wordWrap` — bool

**Eventos próprios:** `onChange()`

### `<checkBox>`

Caixa de marcação ligada a um campo booleano.

Herança: Component → HierarchyObject → Control → TextControl → CheckBox

**Atributos próprios:** `checked` — bool, `field` — string, `fontColor` — color, `fontFamily` — string, `fontSize` — double, `fontStyle` — set, bold \| italic \| underline \| strikeout, `horzTextAlign` — enum, center \| leading \| trailing, `styledSettings` — set, family \| size \| style \| fontcolor \| other, `text` — string, `textTrimming` — enum, none \| character \| word, `vertTextAlign` — enum, center \| leading \| trailing, `wordWrap` — bool

**Eventos próprios:** `onChange()`

### `<radioButton>`

Botão de opção.

Herança: Component → HierarchyObject → Control → TextControl → RadioButton

**Atributos próprios:** `checked` — bool, `field` — string, `fieldValue` — string, `fontColor` — color, `fontFamily` — string, `fontSize` — double, `fontStyle` — set, bold \| italic \| underline \| strikeout, `groupName` — string, `horzTextAlign` — enum, center \| leading \| trailing, `styledSettings` — set, family \| size \| style \| fontcolor \| other, `text` — string, `textTrimming` — enum, none \| character \| word, `vertTextAlign` — enum, center \| leading \| trailing, `wordWrap` — bool

**Eventos próprios:** `onChange()`

### `<imageCheckBox>`

Checkbox desenhado com imagens (checkedImage / uncheckedImage).

Herança: Component → HierarchyObject → Control → ImageCheckBox

**Atributos próprios:** `autoChange` — bool, `checked` — bool, `checkedImage` — url, `field` — string, `imageChecked` — url, `imageUnchecked` — url, `optimize` — bool, `uncheckedImage` — url

**Eventos próprios:** `onChange()`

### `<image>`

Imagem fixa (src) ou ligada a um campo (field + editable="true" para o usuário trocar, ex.: avatar).

Herança: Component → HierarchyObject → Control → Image

**Atributos próprios:** `URLWhileLoading` — url, `animate` — bool, `center` — bool, `editable` — bool, `field` — string, `imageURL` — url, `naturalAnimated` — bool, somente leitura, `naturalHeight` — double, somente leitura, `naturalWidth` — double, somente leitura, `optimize` — bool, `optimizeQuality` — bool, `showProgress` — bool, `showStyle` — enum, proportional \| autoFit \| originalSize \| stretch, `src` — url, `style` — enum, proportional \| autoFit \| originalSize \| stretch, `url` — url

**Eventos próprios:** `onLoad()`, `onPictureLoadedChange()`

### `<button>`

Botão clicável (use o evento onClick).

Herança: Component → HierarchyObject → Control → TextControl → Button

**Atributos próprios:** `fontColor` — color, `fontFamily` — string, `fontSize` — double, `fontStyle` — set, bold \| italic \| underline \| strikeout, `horzTextAlign` — enum, center \| leading \| trailing, `styledSettings` — set, family \| size \| style \| fontcolor \| other, `text` — string, `textTrimming` — enum, none \| character \| word, `vertTextAlign` — enum, center \| leading \| trailing, `wordWrap` — bool

### `<rectangle>`

Retângulo desenhado (fundo de painéis, bordas).

Herança: Component → HierarchyObject → Control → Shape → Rectangle

**Atributos próprios:** `color` — color, `cornerType` — enum, round \| bevel \| innerRound \| innerLine, `corners` — set, topLeft \| topRight \| bottomLeft \| bottomRight, `sides` — set, top \| left \| bottom \| right, `strokeCap` — enum, flat \| round, `strokeColor` — color, `strokeDash` — enum, solid \| dash \| dot \| dashDot \| dashDotDot, `strokeJoin` — enum, miter \| round \| bevel, `strokeSize` — double, `xradius` — double, `yradius` — double

### `<horzLine>`

Linha horizontal.

Herança: Component → HierarchyObject → Control → Shape → HorzLine

**Atributos próprios:** `color` — color, `strokeCap` — enum, flat \| round, `strokeColor` — color, `strokeDash` — enum, solid \| dash \| dot \| dashDot \| dashDotDot, `strokeJoin` — enum, miter \| round \| bevel, `strokeSize` — double

### `<dataLink>`

Não visual. Observa um ou mais campos (field / fields) e dispara onChange quando mudam. Principal forma de fazer cálculos.

Herança: Component → HierarchyObject → DataLink

**Atributos próprios:** `defaultValue` — string, `defaultValues` — table, `field` — string, `fields` — table

**Eventos próprios:** `onChange(field, oldValue, newValue)`, `onChildAdded(node)`, `onChildRemoved(node)`, `onPersistedChange(field, oldValue, newValue)`, `onUserChange(field, oldValue, newValue)`

### `<recordList>`

Lista de registros (nós filhos) ligada a um field. Cada item é renderizado com o form indicado em templateForm.

Herança: Component → HierarchyObject → Control → Layout → RecordList

**Atributos próprios:** `autoHeight` — bool, `field` — string, `frameRegion` — string, `frameStyle` — url, `itemHeight` — double, `layout` — enum, vertical \| horizontal \| horizontalTiles \| verticalTiles, `minHeight` — double, `minQt` — int, `selectable` — bool, `selectedForm` — table, somente leitura, `selectedNode` — table, `templateForm` — string

**Eventos próprios:** `onBeginEnumeration()`, `onCompare(nodeA, nodeB)`, `onEndEnumeration()`, `onItemAdded(node, form)`, `onItemRemoved(node, form)`, `onSelect()`

### `<gridRecordList>`

Variante de recordList em grade.

Herança: Component → HierarchyObject → Control → Layout → GridRecordList

**Atributos próprios:** `field` — string, `filterFields` — table, `frameRegion` — string, `frameStyle` — url, `minQt` — int, `pageCount` — int, somente leitura, `pageIndex` — int, `pageSize` — int, `paging` — bool, `selectable` — bool, `selectedForm` — table, somente leitura, `selectedNode` — table, `templateForm` — string

**Eventos próprios:** `onBeginOrganization()`, `onCompare(left, right)`, `onEmptyState()`, `onEndOrganization()`, `onFilter(node)`, `onGroupCompare(left, right)`, `onGroupHeader(id)`, `onGroupHide(id, header)`, `onGroupId(node)`, `onGroupShow(id, header)`, `onItemAdded(node)`, `onItemFiltered(node)`, `onItemHide(node, form)`, `onItemRemoved(node)`, `onItemShow(node, form)`, `onItemUnfiltered(node)`, `onPagingStateChange()`, `onSelect()`

### `<dataScopeBox>`

Contêiner que muda o "escopo" dos campos para outro nó (ex.: detalhes do item selecionado num recordList).

Herança: Component → HierarchyObject → Control → Layout → DataScopeBox

**Atributos próprios:** `frameRegion` — string, `frameStyle` — url, `node` — table, `nodeObject` — table, `scopeNode` — table

**Eventos próprios:** `onNodeChanged()`, `onNodeReady()`, `onNodeUnready()`

### `<progressBar>`

Barra de progresso.

Herança: Component → HierarchyObject → Control → ProgressBar

**Atributos próprios:** `color` — color, `colorMode` — enum, default \| hl, `field` — string, `fieldMax` — string, `fieldMin` — string, `max` — double, `min` — double, `mouseGlow` — bool, `position` — double, `value` — double

### `<timer>`

Não visual. Dispara eventos em intervalos.

Herança: Component → HierarchyObject → Timer

**Atributos próprios:** `interval` — int

**Eventos próprios:** `onTimer()`
