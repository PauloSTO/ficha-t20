# Bibliotecas Lua do SDK3

> Lista **gerada a partir do código** em `plugin/sdk/` (SDK 3.7b). Se uma função não está aqui, confira no `sdk/` antes de usar.
> Documentação oficial das bibliotecas: https://firecast.app/sdk3/BibliotecasLUA.html

Todas são **globais** nos forms — não precisa de `require`: `NDB`, `Dialogs`, `Firecast`, `GUI`, `Internet`, `Utils`, `System`, `VHD`, `Locale`, `FireDrive`.

## NDB — dados da ficha (nós)

Ex.: `NDB.getChildNodes(sheet.rcl_ataques)`, `NDB.deleteNode(sheet)`, `NDB.getParent(sheet)`.

- `NDB.openNodeDatabaseFromHandle(nodeDatabaseHandle)`
- `NDB.load(fileName, userName)`
- `NDB.newMemNodeDatabase(initialContent)`
- `NDB.getRoot(node)`
- `NDB.getParent(node)`
- `NDB.openNodeFacade(nodeHandle)`
- `NDB.getChildNodes(nodeObj)`
- `NDB.getAttributes(nodeObj)`
- `NDB.isNodeObject(value)`
- `NDB.getNodeHandle(nodeObject)`
- `NDB.createChildNode(nodeObj, childName)`
- `NDB.deleteNode(nodeObj)`
- `NDB.clearNode(nodeObj)`
- `NDB.getNodeName(nodeObj)`
- `NDB.getPersistedAttributeValue(nodeObj, attributeName)`
- `NDB.exportXML(nodeObj)`
- `NDB.importXML(nodeObj, xmlString)`
- `NDB.copy(destNodeObj, srcNodeObj)`
- `NDB.beginUpdate(nodeObj)`
- `NDB.endUpdate(nodeObj)`
- `NDB.getState(nodeObj)`
- `NDB.newObserver(nodeObj)`
- `NDB.setPermission(node, selKind, selId, permission, allowance)`
- `NDB.getPermission(node, selKind, selId, permission)`
- `NDB.testPermission(node, permission)`
- `NDB.enumPermissions(node)`
- `NDB.resetPermissions(node)`
- `NDB.newTransaction(nodeObj)`
- `NDB.pushTransaction(nodeObj, transaction)`
- `NDB.popTransaction(nodeObj)`
- `NDB.getServerUTCTime(nodeObj)`
- `NDB.editPermissions(nodeObj)`
- `NDB.loadNodeFromLocalID(localNodeID)`
- `NDB.broadcastMessage(nodeObj, messageId, message, loopBack)`
- `NDB.newBroadcastListener(nodeObj, messageId, callback)`
- `NDB.onReady(nodeObj, callback, failCallback)`

## Dialogs — mensagens e perguntas

Ex.: `Dialogs.confirmYesNo("Apagar?", function(ok) ... end)`, `Dialogs.choose("Opção", {"A","B"}, function(sel, idx, txt) ... end)`.

- `Dialogs.newMessageDialog()`
- `Dialogs.showMessageDlg(message, dialogType, dialogButtons, funcCallback)`
- `Dialogs.confirmYesNo(question, callback)`
- `Dialogs.confirmOkCancel(question, callback)`
- `Dialogs.showMessage(msg, callback)`
- `Dialogs.showErrorMessage(msg, callback)`
- `Dialogs.alert(msg, callback)`
- `Dialogs.newInputQueryDialog()`
- `Dialogs.inputQuery(caption, prompt, initialValue, confirmCallback, cancelCallback, allowEmptyString)`
- `Dialogs.openFile(prompt, accept, multiple, callback, cancelCallback)`
- `Dialogs.asyncOpenFile(prompt, accept, multiple)`
- `Dialogs.saveFile(prompt, stream, suggestedFileName, mimeType, callback, cancelCallback)`
- `Dialogs.o(prompt, multiple, callback, cancelCallback)`
- `Dialogs.selectImageURL(defaultURL, callback, cancelCallback)`
- `Dialogs.choose(prompt, options, callback, defaultIndex, shortCircuit)`
- `Dialogs.chooseMultiple(prompt, options, callback)`
- `Dialogs.asyncSelectTalemarkColor(initialColor)`

## Firecast — mesas, rolagens, usuário

Ex.: `Firecast.getMesaDe(sheet)`, `Firecast.interpretarRolagem("1d20+5")`.

- `Firecast.getMesas()`
- `Firecast.interpretarRolagem(stringDaRolagem)`
- `Firecast.contextObjectFromID(objectID)`
- `Firecast.objectFromID(objectID)`
- `Firecast.getMesaFromNodeDataBase()`
- `Firecast.getMesaFromSheet(sheet)`
- `Firecast.findMesa(codigoInterno)`
- `Firecast.getMesaDe(object)`
- `Firecast.getBibliotecaItemDe(object)`
- `Firecast.getPersonagemDe(object)`
- `Firecast.getCurrentUser()`
- `Firecast.ouvir(eventos)`
- `Firecast.on(eventName, callbackFunction)`
- `Firecast.dispatch(eventName, ...)`
- `Firecast.registrarDataType(dt)`
- `Firecast.registrarForm(frm)`
- `Firecast.registrarSpecialForm(frm)`
- `Firecast.registerChatToolButton(params)`
- `Firecast.unregisterChatToolButton(toolButtonId)`
- `Firecast.asyncOpenUserNDB(name, options)`
- `Firecast.parseTalemark(text, talemarkOptions)`

## Chat da mesa (`mesa.activeChat`)

Obtido com `Firecast.getMesaDe(sheet).activeChat`. Use `:` (método). Ex.: `chat:rolarDados(rolagem, "Ataque")`, `chat:enviarMensagem("texto")`.

- `chat:escrever(texto, quebrarLinha, permitirSmileys)`
- `chat:enviarMensagem(msg, callback)`
- `chat:enviarMensagemNPC(npc, msg, callback)`
- `chat:enviarNarracao(msg, callback)`
- `chat:enviarAcao(acao, callback)`
- `chat:enviarRisada(callback)`
- `chat:rolarDados(rolagem, msg, callbackFunction)`
- `chat:getRoom()`
- `chat:asyncSendStd(content, params)`
- `chat:asyncSendAction(content, params)`
- `chat:asyncSendLaugh(params)`
- `chat:asyncRoll(expression, message, params)`
- `chat:readLogRecs()`
- `chat:getImpersonation()`
- `chat:setImpersonation(impersonation)`
- `chat:getTalemarkOptions()`
- `chat:setTalemarkOptions(options)`
- `chat:getMedium()`
- `chat:getParticipants()`
- `chat:asyncQueryLogRecs(params)`
- `chat:writeEx(text, talemarkOptions)`
- `chat:asyncInvite(logins)`

## Firecast.Plugins — plugins instalados

Usado no check de atualização: `getRPKDetails`, `getInstalledPlugins`.

- `Firecast.Plugins.getInstalledDataTypes()`
- `Firecast.Plugins.getInstalledPlugins()`
- `Firecast.Plugins.getRPKDetails(stream)`
- `Firecast.Plugins.installPlugin(stream, ignoreIfOlder)`
- `Firecast.Plugins.uninstallPlugin(moduleId)`
- `Firecast.Plugins.sendPM(moduleId, pmName, data, returnCallback, failureCallback)`
- `Firecast.Plugins.replyPM(message, data)`
- `Firecast.Plugins.replyPMFailure(message, failureData)`
- `Firecast.Plugins.setLatePMReply(message)`
- `Firecast.Plugins.listenPM(pmName, callback)`
- `Firecast.Plugins.unlistenPM(listenerId)`
- `Firecast.Plugins.requirePlugin(moduleId)`
- `Firecast.Plugins.getInstalledTablesDock()`
- `Firecast.Plugins.activateTablesDock(mesa, moduleId, name, storedInfo)`
- `Firecast.Plugins.deactivateTablesDock(mesa, moduleId, name)`
- `Firecast.Plugins.getIsTablesDockActive(mesa, moduleId, name)`
- `Firecast.Plugins.getActiveTablesDockStoredInfo(mesa, moduleId, name)`
- `Firecast.Plugins.getListOfActiveTablesDockOnMesa(mesa)`

## Internet

Ex.: `Internet.download(url, onFinish, onError, onProgress)`.

- `Internet.asyncDownload(url, cacheMode, progressCallback)`
- `Internet.download(url, finishCallback, errorCallback, progressCallback, cacheMode)`
- `Internet.stopDownload(downloadId)`
- `Internet.newHTTPRequest(method, url)`
- `Internet.httpEncode(str)`
- `Internet.httpDecode(str)`

## Utils

Ex.: `Utils.compareStringPtBr(a, b)` para ordenar listas em português.

- `Utils.tryFinally(tryCallback, finallyCallback)`
- `Utils.removerAcentos(str)`
- `Utils.removerFmtChat(str, removerSmileys)`
- `Utils.compareStringPtBr(strLeft, strRight)`
- `Utils.sortPtBrArray(array)`
- `Utils.setTimeout(callback, interval, ...)`
- `Utils.setInterval(callback, interval, ...)`
- `Utils.clearInterval(intervalId)`
- `Utils.clearTimeout(timeoutId)`
- `Utils.binaryEncode(destArray, format, value, startIndex)`
- `Utils.binaryDecode(sourceArray, format, startIndex, length)`
- `Utils.getBinarySize(format)`
- `Utils.streamFromHandle(handle)`
- `Utils.zlibCompress(sourceStream, destStream, level, qtBytesInSource)`
- `Utils.zlibDecompress(sourceStream, destStream)`
- `Utils.zlibCompressAsync(sourceStream, destStream, level, qtBytesInSource, onFinish, onError)`
- `Utils.zlibDecompressAsync(sourceStream, destStream, onFinish, onError)`
- `Utils.newMemoryStream()`
- `Utils.newTempFileStream()`
- `Utils.openSharedStream(sharedId)`
- `Utils.generateUniqueString()`
- `Utils.cloneTable(t, deep)`

## System

- `System.setClipboardText(text)`
- `System.getClipboardText()`
- `System.readClipboardAsDragNDrop(callback, options)`
- `System.getScreenSize()`
- `System.isMobile()`
- `System.getTickCount()`
- `System.checkAPIVersion(major, minor)`
- `System.getAPIVersion()`
- `System.makeAPIVersionNumber(major, minor)`

## VHD — arquivos do plugin

- `VHD.expandFileName(shortFileName)`
- `VHD.addSearchPath(directory)`
- `VHD.removeSearchPath(directory)`
- `VHD.fileExists(fileName)`
- `VHD.openFile(fileName, mode)`
- `VHD.forceDirectory(directoryPath)`
- `VHD.deleteFile(fileName)`
- `VHD.deleteDirectory(directoryPath)`
- `VHD.directoryExists(path)`
- `VHD.enumerateContent(directoryPath)`
- `VHD.registerAlias(aliases)`
- `VHD.copyFile(srcFileName, dstFileName)`

## GUI

- `GUI.openInBrowser(url)` — abre um link no navegador.
- `GUI.newForm("frmNome")` / `GUI.newPopupForm("frmNome")` — cria formulários dinamicamente.
- Componentes acessados via `self.<name>` (ver [componentes-lfm.md](componentes-lfm.md)).
