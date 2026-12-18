# Referência do SDK3 do Firecast

Material de consulta para quem desenvolve (humano ou agente). **Consulte aqui antes de usar qualquer componente,
atributo ou função do SDK3.** Se algo não estiver documentado aqui nem em `plugin/sdk/`, não invente: pergunte.

| Arquivo | Conteúdo |
|---|---|
| [comandos-rdk.md](comandos-rdk.md) | Ferramenta `rdk`: compilar, instalar, o que entra no `.rpk` |
| [estrutura-de-uma-ficha.md](estrutura-de-uma-ficha.md) | Conceitos (sheet, field, nós) e padrões prontos: abas, templates, cálculos, listas, rolagens |
| [componentes-lfm.md](componentes-lfm.md) | Todos os componentes de formulário com atributos e eventos (gerado do `rrpgGUI.lua`) |
| [bibliotecas-lua.md](bibliotecas-lua.md) | Funções Lua disponíveis: NDB, Dialogs, Firecast, Internet, Plugins, System, Utils |
| [exemplos-ambesek/](exemplos-ambesek/) | Arquivos reais da Ficha T20 do Ambesek, para ver os padrões em uso |

## Fontes

- Documentação oficial do SDK3: https://firecast.app/sdk3/RRPG%20SDK%203.html?Introducao.html
- Código da API Lua (a fonte mais confiável): pasta `plugin/sdk/` deste projeto, copiada pelo `rdk p`
- Repositório oficial com plugins de exemplo: https://github.com/rrpgfirecast/firecast (licença Apache 2.0)
