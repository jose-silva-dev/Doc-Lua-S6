# S6 Client Functions

Documentacao para clientes: funcoes Lua disponiveis no Main (cliente).

> Verified on 2026-02-02. Atualizado em 2026-05-23.

## Interface & Rendering

### RenderText

```lua
RenderText(text, x, y, width, color, align)
```

Desenha texto na tela (color = ARGB, align = alinhamento).

```lua
RenderText("Hello", 100, 100, 0, 0xFFFFFFFF, 1)
```

### RenderText2

```lua
RenderText2(x, y, text, width, align)
```

Desenha texto na tela (variacao 2).

```lua
RenderText2(100, 100, "Hello", 0, 1)
```

### RenderText3

```lua
RenderText3(x, y, text, width, align)
```

Desenha texto na tela (variacao 3).

```lua
RenderText3(100, 100, "Hello", 0, 1)
```

### DrawBar

```lua
DrawBar(x, y, w, h)
```

```lua
DrawBar(10, 10, 100, 20)
```

### EndDrawBar

```lua
EndDrawBar()
```

```lua
EndDrawBar()
```

### RenderImage

```lua
RenderImage(ImageID, x, y, w, h)
```

```lua
RenderImage(100, 0, 0, 100, 100)
```

### RenderImage2

```lua
RenderImage2(ImageID, x, y, w, h, u, v, uw, vh, scale, startscale, alpha)
```

```lua
RenderImage2(100, 0, 0, 32, 32, 0, 0, 1, 1, 1, 1, 1.0)
```

### EnableAlphaTest

```lua
EnableAlphaTest()
```

```lua
EnableAlphaTest()
```

### DisableAlphaBlend

```lua
DisableAlphaBlend()
```

```lua
DisableAlphaBlend()
```

### SetBlend

```lua
SetBlend(bool)
```

```lua
SetBlend(true)
```

### GLSwitchBlend

```lua
GLSwitchBlend()
```

```lua
GLSwitchBlend()
```

### GLSwitch

```lua
GLSwitch()
```

```lua
GLSwitch()
```

### glColor3f

```lua
glColor3f(r, g, b)
```

```lua
glColor3f(1.0, 0.0, 0.0)
```

### glColor4f

```lua
glColor4f(r, g, b, a)
```

```lua
glColor4f(1.0, 1.0, 1.0, 0.8)
```

### SetFontType

```lua
SetFontType(type)
```

```lua
SetFontType(1) -- 1: Bold, 2: Big, 3: Fix, 0: Normal
```

### SetTextBg

```lua
SetTextBg(r, g, b, a)
```

```lua
SetTextBg(0, 0, 0, 150)
```

### SetTextColor

```lua
SetTextColor(r, g, b, a)
```

```lua
SetTextColor(255, 255, 255, 255)
```

### SetLockInterfaces

```lua
SetLockInterfaces()
```

```lua
SetLockInterfaces()
```

### SetUnlockInterfaces

```lua
SetUnlockInterfaces()
```

```lua
SetUnlockInterfaces()
```

### LockPlayerWalk

```lua
LockPlayerWalk()
```

```lua
LockPlayerWalk()
```

### UnlockPlayerWalk

```lua
UnlockPlayerWalk()
```

```lua
UnlockPlayerWalk()
```

### CheckClickClient

```lua
CheckClickClient()
```

```lua
local clicked = CheckClickClient()
```

### DisableClickClient

```lua
DisableClickClient()
```

```lua
DisableClickClient()
```

### HideAllInterface

```lua
HideAllInterface()
```

```lua
HideAllInterface()
```

### CheckWindowOpen

```lua
CheckWindowOpen(WindowID)
```

```lua
local isOpen = CheckWindowOpen(1)
```

### CheckWindowOpenCustom

```lua
CheckWindowOpenCustom(WindowID)
```

```lua
local isOpen = CheckWindowOpenCustom(100)
```

### CheckWindowCloseCustom

```lua
CheckWindowCloseCustom(WindowID)
```

```lua
CheckWindowCloseCustom(100)
```

### CloseWindow

```lua
CloseWindow(WindowID)
```

```lua
CloseWindow(1)
```

### OpenWindow

```lua
OpenWindow(WindowID)
```

```lua
OpenWindow(1)
```

### CreateGuildMark

```lua
CreateGuildMark(MarkIndex)
```

```lua
CreateGuildMark(15)
```

### CreateItem

```lua
CreateItem(x, y, w, h, ItemID, Level, Ancient, Unk)
```

```lua
CreateItem(100, 100, 50, 50, 22, 0, 0, 0)
```

### ShowItemDescription

```lua
ShowItemDescription(x, y, ItemID, Level, Op1, Op2, Op3, Exc, Ancient, JoH, SockBonus, Sock1, Sock2, Sock3, Sock4, Sock5)
```

```lua
ShowItemDescription(100, 100, 22, 0, 0, 0, 0, 0, 0, 0, 0, 255, 255, 255, 255, 255)
```

### ShowDescriptionComplete

```lua
ShowDescriptionComplete(x, y, ItemID, Level, Op1, Op2, Op3, Exc, Ancient, JoH, Socket, Sock1, Sock2, Sock3, Sock4, Sock5)
```

```lua
ShowDescriptionComplete(100, 100, ...)
```

### GetImageWidth

```lua
GetImageWidth(ImageID)
```

```lua
local w = GetImageWidth(100)
```

### GetImageHeight

```lua
GetImageHeight(ImageID)
```

```lua
local h = GetImageHeight(100)
```

### GetWideX

```lua
GetWideX()
```

```lua
local x = GetWideX()
```

### getPing

```lua
getPing()
```

```lua
local ping = getPing()
```

### getFPS

```lua
getFPS()
```

```lua
local fps = getFPS()
```

### CheckCursorFocus

```lua
CheckCursorFocus(Active)
```

```lua
CheckCursorFocus(1)
```

## Input

### MousePosX

```lua
MousePosX()
```

Retorna a posicao X do mouse na tela.

```lua
local x = MousePosX()
```

### MousePosY

```lua
MousePosY()
```

Retorna a posicao Y do mouse na tela.

```lua
local y = MousePosY()
```

### CheckRepeatKey

```lua
CheckRepeatKey(KeyCode)
```

Verifica se a tecla esta pressionada (repeticao). Retorno 1 = pressionada.

```lua
if CheckRepeatKey(65) == 1 then end
```

### CheckPressedKey

```lua
CheckPressedKey(KeyCode)
```

Verifica se a tecla foi pressionada (um frame).

```lua
if CheckPressedKey(65) == 1 then end
```

### CheckReleasedKey

```lua
CheckReleasedKey(KeyCode)
```

Verifica se a tecla foi solta.

```lua
if CheckReleasedKey(65) == 1 then end
```

## Inventory

### SetDisableRightClickEquip

```lua
SetDisableRightClickEquip(value)
```

Bloqueia/libera equipar item com clique direito no inventario. 1 = bloqueia, 0 = libera (padrao).

```lua
SetDisableRightClickEquip(1)
```

### GetDisableRightClickEquip

```lua
GetDisableRightClickEquip()
```

Retorna o estado atual: 1 se bloqueado, 0 se liberado.

```lua
local locked = GetDisableRightClickEquip()
```

### SetDisableRightClickUnequip

```lua
SetDisableRightClickUnequip(value)
```

Bloqueia/libera desequipar item com clique direito no inventario. 1 = bloqueia, 0 = libera (padrao).

```lua
SetDisableRightClickUnequip(1)
```

### GetDisableRightClickUnequip

```lua
GetDisableRightClickUnequip()
```

Retorna o estado atual: 1 se bloqueado, 0 se liberado.

```lua
local locked = GetDisableRightClickUnequip()
```

## Character & World Info

### CharacterGetName

```lua
CharacterGetName(Index)
```

Retorna o nome do personagem pelo indice no viewport.

```lua
local name = CharacterGetName(aIndex)
```

### CharacterGetIndex

```lua
CharacterGetIndex(Index)
```

Retorna o indice/chave do personagem no viewport.

```lua
local key = CharacterGetIndex(aIndex)
```

### CharacterGetIsLive

```lua
CharacterGetIsLive(Index)
```

```lua
local live = CharacterGetIsLive(aIndex)
```

### CharacterGetType

```lua
CharacterGetType(Index)
```

```lua
local type = CharacterGetType(aIndex)
```

### CharacterGetX

Alias: `CharacterGetPositionX`.

```lua
CharacterGetX(Index)
```

```lua
local x = CharacterGetX(aIndex)
```

### CharacterGetY

Alias: `CharacterGetPositionY`.

```lua
CharacterGetY(Index)
```

```lua
local y = CharacterGetY(aIndex)
```

### CharacterGetPositionZ

```lua
CharacterGetPositionZ(Index)
```

```lua
local z = CharacterGetPositionZ(aIndex)
```

### CharacterGetLevel

```lua
CharacterGetLevel(Index)
```

```lua
local lvl = CharacterGetLevel(aIndex)
```

### CharacterGetClass

```lua
CharacterGetClass(Index)
```

```lua
local class = CharacterGetClass(aIndex)
```

### CharacterGetFullClass

```lua
CharacterGetFullClass(Index)
```

```lua
local class = CharacterGetFullClass(aIndex)
```

### GetClassName

```lua
GetClassName(ClassID)
```

```lua
local cName = GetClassName(1)
```

### CharacterGetGuild

```lua
CharacterGetGuild(Index)
```

```lua
local guild = CharacterGetGuild(aIndex)
```

### CharacterGuildGetName

```lua
CharacterGuildGetName(Index)
```

```lua
local gName = CharacterGuildGetName(aIndex)
```

### CharacterGetGuildStatus

```lua
CharacterGetGuildStatus(Index)
```

```lua
local status = CharacterGetGuildStatus(aIndex)
```

### CharacterGetVisible

```lua
CharacterGetVisible(Index)
```

```lua
local vis = CharacterGetVisible(aIndex)
```

### SetCharacterAction

```lua
SetCharacterAction(Index, AnimationID)
```

```lua
SetCharacterAction(aIndex, 12)
```

### GetPosFromPlayer

```lua
GetPosFromPlayer(Index)
```

```lua
local pos = GetPosFromPlayer(aIndex)
```

### GetTargetCharacter

```lua
GetTargetCharacter()
```

```lua
local target = GetTargetCharacter()
```

### FindCharacterStack

```lua
FindCharacterStack(Index)
```

```lua
local stackIdx = FindCharacterStack(Index)
```

### CheckDistance

```lua
CheckDistance(Key, Dist)
```

```lua
local inRange = CheckDistance(Key, 10.0)
```

## Character Equipment

### CharacterGetHelper

```lua
CharacterGetHelper(Index)
```

```lua
local item = CharacterGetHelper(aIndex)
```

### CharacterGetWing

```lua
CharacterGetWing(Index)
```

```lua
local item = CharacterGetWing(aIndex)
```

### CharacterGetSword

```lua
CharacterGetSword(Index)
```

```lua
local item = CharacterGetSword(aIndex)
```

### CharacterGetShield

```lua
CharacterGetShield(Index)
```

```lua
local item = CharacterGetShield(aIndex)
```

### CharacterGetHelm

```lua
CharacterGetHelm(Index)
```

```lua
local item = CharacterGetHelm(aIndex)
```

### CharacterGetArmor

```lua
CharacterGetArmor(Index)
```

```lua
local item = CharacterGetArmor(aIndex)
```

### CharacterGetPants

```lua
CharacterGetPants(Index)
```

```lua
local item = CharacterGetPants(aIndex)
```

### CharacterGetGloves

```lua
CharacterGetGloves(Index)
```

```lua
local item = CharacterGetGloves(aIndex)
```

### CharacterGetBoots

```lua
CharacterGetBoots(Index)
```

```lua
local item = CharacterGetBoots(aIndex)
```

## Actions & Packets

### SendPlayerChat

```lua
SendPlayerChat(Message)
```

Envia mensagem no chat (como se o jogador tivesse digitado).

```lua
SendPlayerChat("Hello World")
```

### SendTradePlayer

```lua
SendTradePlayer(Index)
```

Envia pedido de trade ao jogador alvo.

```lua
SendTradePlayer(TargetIndex)
```

### SendPartyPlayer

```lua
SendPartyPlayer(Index)
```

```lua
SendPartyPlayer(TargetIndex)
```

### SendGuildPlayer

```lua
SendGuildPlayer(Index)
```

```lua
SendGuildPlayer(TargetIndex)
```

### SendShopPlayer

```lua
SendShopPlayer(Index)
```

```lua
SendShopPlayer(TargetIndex)
```

## Effects (Visual)

### CreateSprite

```lua
CreateSprite(BMDStruct, Bitmap, Link, Scale, R, G, B, ObjectStruct)
```

```lua
CreateSprite(bmd, 32002, 1, 1.0, 1.0, 0.5, 0.0, obj)
```

### CreateParticle

```lua
CreateParticle(BMDStruct, Bitmap, SubType, Link, Scale, R, G, B, ObjectStruct)
```

```lua
CreateParticle(bmd, 32002, 1, 1, 1.0, 1.0, 1.0, 1.0, obj)
```

## Utils & File System

### OpenFolder

```lua
OpenFolder(FolderName)
```

```lua
OpenFolder("MyFolder")
```

### OpenFile

```lua
OpenFile(FilePath)
```

```lua
OpenFile("MyScript")
```

### LogDebug

```lua
LogDebug(Message)
```

```lua
LogDebug("Debug info")
```

### Console

```lua
Console(Message)
```

```lua
Console("Log to console")
```
