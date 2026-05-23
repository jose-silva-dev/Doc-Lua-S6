# S6 Client Events (Bridges)

Documentacao para clientes: callbacks Lua chamados pelo Main (cliente).

> Verified on 2026-02-02. Atualizado em 2026-05-23.

## Core Interface Loops

### MainProc

```lua
MainProc()
```

Loop principal da interface (chamado a cada frame).

```lua
function MainProc() end
```

### UpdateProc

```lua
UpdateProc()
```

Loop de atualizacao da interface.

```lua
function UpdateProc() end
```

### BeforeMainProc

```lua
BeforeMainProc()
```

Chamado antes do MainProc.

```lua
function BeforeMainProc() end
```

### FinalBoot

```lua
FinalBoot()
```

Chamado apos o jogo carregar completamente.

```lua
function FinalBoot() end
```

### LoadImages

```lua
LoadImages()
```

Chamado ao carregar imagens (BMD, etc.).

```lua
function LoadImages() end
```

### StartLoadImages

```lua
StartLoadImages()
```

Chamado no inicio do carregamento de imagens.

```lua
function StartLoadImages() end
```

## Input Events

### InterfaceClickEvent

```lua
InterfaceClickEvent()
```

Chamado ao clicar na interface. Retorno 1 = consumiu o clique (nao propaga).

```lua
function InterfaceClickEvent() return 1 end
```

### InterfaceClickRightEvent

```lua
InterfaceClickRightEvent()
```

Chamado ao clicar com botao direito na interface.

```lua
function InterfaceClickRightEvent() return 1 end
```

### UpdateMouse

```lua
UpdateMouse()
```

Chamado na atualizacao do mouse.

```lua
function UpdateMouse() end
```

### UpdateKey

```lua
UpdateKey()
```

Chamado na atualizacao do teclado.

```lua
function UpdateKey() end
```

### MainProcWorldKey

```lua
MainProcWorldKey(Key)
```

Chamado ao pressionar tecla no mundo (Key = codigo da tecla).

```lua
function MainProcWorldKey(Key) if Key == 65 then end end
```

### ScrollMouse

```lua
ScrollMouse(Value)
```

Chamado ao usar scroll do mouse (Value = delta).

```lua
function ScrollMouse(Value) end
```

## Render Model (3D)

### RenderModelBody

```lua
RenderModelBody(BMDStruct, ObjectStruct, ItemIndex)
```

Chamado ao renderizar o corpo do modelo 3D.

```lua
function RenderModelBody(bmd, obj, item) end
```

### RenderModelBodyColor

```lua
RenderModelBodyColor(BMDStruct, ObjectStruct, ItemIndex)
```

Chamado ao renderizar corpo com cor.

```lua
function RenderModelBodyColor(bmd, obj, item) end
```

### RenderModelBodyColor2

```lua
RenderModelBodyColor2(BMDStruct, ObjectStruct, ItemIndex)
```

Chamado ao renderizar corpo com cor (variacao 2).

```lua
function RenderModelBodyColor2(bmd, obj, item) end
```

## Item Description

### SetDescriptions

```lua
SetDescriptions(Line, ItemIndex, ItemObject, kills, colorByRank, rankName)
```

Callback ao montar linhas da tooltip do item. Usado pelo Contador de Mortes (CustomKillCount): rankName = nome do rank por faixa de kills.

```lua
function SetDescriptions(line, ItemIndex, ItemObject, kills, colorByRank, rankName)
    if kills > 0 and rankName and rankName ~= "" then
        -- exibir "[Nome do Rank] X kills" na tooltip
    end
end
```

## Custom System: Chaos Machine Genesis

### ChaosMachineRender

```lua
ChaosMachineRender()
```

Chamado ao renderizar a Chaos Machine Genesis.

```lua
function ChaosMachineRender() end
```

### ChaosMachineUpdate

```lua
ChaosMachineUpdate()
```

Chamado na atualizacao da Chaos Machine Genesis.

```lua
function ChaosMachineUpdate() end
```

### ChaosMachineUpdateMouse

```lua
ChaosMachineUpdateMouse()
```

Chamado na atualizacao do mouse na Chaos Machine Genesis.

```lua
function ChaosMachineUpdateMouse() end
```

### ChaosMachineScrolling

```lua
ChaosMachineScrolling(Value)
```

Chamado ao fazer scroll na Chaos Machine Genesis.

```lua
function ChaosMachineScrolling(Value) end
```

### ChaosMachineOpenning

```lua
ChaosMachineOpenning()
```

Chamado ao abrir a Chaos Machine Genesis.

```lua
function ChaosMachineOpenning() end
```

### ChaosMachineCheckCanMoveItem

```lua
ChaosMachineCheckCanMoveItem(ItemIndex)
```

Chamado para verificar se item pode ser movido na Genesis. Retorno 1 = permite.

```lua
function ChaosMachineCheckCanMoveItem(ItemIndex) return 1 end
```

### ChaosMachineMixResult

```lua
ChaosMachineMixResult(State)
```

Chamado ao exibir resultado do mix na Genesis.

```lua
function ChaosMachineMixResult(State) end
```

## Network

### ClientProtocol

```lua
ClientProtocol(Head, PacketName)
```

Chamado ao processar pacote custom no cliente (Head + PacketName).

```lua
function ClientProtocol(Head, PacketName) end
```
