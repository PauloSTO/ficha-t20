# Exemplos da Ficha T20 do Ambesek

Cópia de alguns arquivos da Ficha T20 de **Ambesek**, do repositório oficial
https://github.com/rrpgfirecast/firecast/tree/master/Plugins/Sheets/Ficha%20T20
(licença Apache 2.0). Servem **só como referência** de padrões do SDK3 — não fazem parte do nosso plugin.

| Arquivo | O que ver nele |
|---|---|
| `Main.lfm` | Formulário raiz, abas com `<import>`, checagem de nova versão no `onNodeReady` |
| `Principal.xml` | `<template>` com parâmetro (`atrBox`), `dataLink` para Defesa, `onChange` do nível, imagem de fundo + edits transparentes |
| `Magias.xml` | `recordList` + `dataScopeBox` (lista + detalhes do selecionado), `onCompare`, `comboBox`, cálculo de CD |
| `Ataque.lfm` | Form de item de lista: `imageCheckBox`, botões de rolagem no chat, apagar item, `dataLink` com vários campos |
| `dbsSelector.lfm` | Form de item mínimo (nome + apagar) usado pela lista de magias/poderes |
| `Pericias.Pericia.lfm` | Item de perícia customizada |
| `Equipamento.xml` | Aba de equipamento |

Atenção: essa ficha segue a regra antiga de atributos (valor = mod × 2 + 10) e usa nomes de campo em inglês.
A nossa convenção é definida na arquitetura (`docs/`).
