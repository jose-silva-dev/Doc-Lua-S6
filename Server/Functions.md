# S6 Server Functions & Classes

Documentacao para clientes: funcoes Lua disponiveis no GameServer.

> Verified on 2026-02-02. Atualizado em 2026-05-23.

## Messaging & Logs

### LogAdd

```lua
LogAdd(type, str)
```

Escreve no log do servidor (tipo = nivel/cor).

```lua
LogAdd(1, "Normal Log")
```

### LogAddC

```lua
LogAddC(type, str)
```

Escreve no log com cor (tipo = cor).

```lua
LogAddC(2, "Red Log")
```

### LogAddTD

```lua
LogAddTD(str)
```

Escreve no log com data/hora.

```lua
LogAddTD("Time/Date Log")
```

### LogColor

```lua
LogColor(Type, Message)
```

Escreve no log com cor (Type = tipo de cor).

```lua
LogColor(3, "Green Log")
```

### SendMessage

Alias: `SendMessageUser`.

```lua
SendMessage(str, aIndex, type)
```

Envia mensagem ao jogador (type = tipo de exibicao).

```lua
SendMessage("Welcome", aIndex, 1)
```

### SendMessageGlobal

```lua
SendMessageGlobal(str, type)
```

Envia mensagem global no mapa.

```lua
SendMessageGlobal("Server Event!", 0)
```

### SendMessageAllServer

```lua
SendMessageAllServer(str, type)
```

Envia mensagem para todo o servidor.

```lua
SendMessageAllServer("Global Announcement", 0)
```

### SendMessagePlayer

Alias de `SendMessage`.

```lua
SendMessagePlayer(aIndex, Type, msg)
```

```lua
SendMessagePlayer(aIndex, 1, "Hello")
```

### ChatTargetSend

```lua
ChatTargetSend(aIndex, str, monster)
```

Envia mensagem como se viesse de um monstro/NPC.

```lua
ChatTargetSend(aIndex, "Hello from Monster", MonsterIndex)
```

### MessageGet

```lua
MessageGet(Value)
```

Obtem texto do Message (Text.bmd, etc.) pelo indice.

```lua
local msg = MessageGet(100)
```

## Player Utilities & Info

### GetIndex

```lua
GetIndex(Name)
```

Retorna o indice do jogador pelo nome.

```lua
local idx = GetIndex("PlayerName")
```

### GetObjectAuthority

```lua
GetObjectAuthority(Index)
```

Retorna o nivel de autoridade do jogador (ex.: 32 = Admin, 8 = GM).

```lua
local auth = GetObjectAuthority(aIndex)
```

### CommandSend

```lua
CommandSend(Index, Command)
```

Executa comando no cliente do jogador (ex.: /move, /hide).

```lua
CommandSend(aIndex, "/move Lorencia")
```

### MoneySend

```lua
MoneySend(aIndex)
```

```lua
MoneySend(aIndex) -- Refresh Money
```

### LevelUpSend

```lua
LevelUpSend(aIndex)
```

```lua
LevelUpSend(aIndex) -- Refresh Level
```

### PkLevelSend

```lua
PkLevelSend(aIndex, Level)
```

```lua
PkLevelSend(aIndex, 3)
```

### LifeUpdate

```lua
LifeUpdate(aIndex)
```

```lua
LifeUpdate(aIndex) -- Refresh HP
```

### ManaUpdate

```lua
ManaUpdate(aIndex)
```

```lua
ManaUpdate(aIndex) -- Refresh Mana
```

### SetBP

```lua
SetBP(aIndex)
```

```lua
SetBP(aIndex) -- Refresh AG/BP
```

### NextExpCalc

```lua
NextExpCalc(aIndex)
```

```lua
NextExpCalc(aIndex) -- Recalc Exp for next level
```

### CharacterInfoSend

```lua
CharacterInfoSend(aIndex, Name)
```

```lua
CharacterInfoSend(aIndex, "Name")
```

### AccountInfoSend

```lua
AccountInfoSend(aIndex, Account, Pass)
```

```lua
AccountInfoSend(aIndex, "Acc", "Pass")
```

### RefreshCharacter

```lua
RefreshCharacter(aIndex)
```

```lua
RefreshCharacter(aIndex)
```

### StateInfoSend

```lua
StateInfoSend(aIndex, state, effect)
```

```lua
StateInfoSend(aIndex, 1, 1)
```

### ClearAllBuff

```lua
ClearAllBuff(aIndex)
```

```lua
ClearAllBuff(aIndex)
```

### CheckBuffPlayer

```lua
CheckBuffPlayer(aIndex, BuffIndex)
```

```lua
local active = CheckBuffPlayer(aIndex, 10)
```

### AddEffect

```lua
AddEffect(aIndex, type, index, count, value1, value2, value3, value4)
```

```lua
AddEffect(aIndex, 0, 10, 0, 0, 0, 0, 0)
```

### RemoveEffect

```lua
RemoveEffect(aIndex, index)
```

```lua
RemoveEffect(aIndex, 10)
```

### CalCharacter

```lua
CalCharacter(aIndex)
```

```lua
CalCharacter(aIndex) -- Recalculate stats
```

### SkillSend

```lua
SkillSend(aIndex, skill, TargetIndex, type)
```

```lua
SkillSend(aIndex, 1, Target, 0)
```

### ResetSkills

```lua
ResetSkills(aIndex)
```

```lua
ResetSkills(aIndex)
```

### MasterLevelInfoSend

```lua
MasterLevelInfoSend(aIndex)
```

```lua
MasterLevelInfoSend(aIndex)
```

### RebuildMasterSkillTree

Alias: `gObjRebuildMasterSkillTree`.

```lua
RebuildMasterSkillTree(aIndex)
```

```lua
RebuildMasterSkillTree(aIndex)
```

### CheckUserIsMasterSkill

```lua
CheckUserIsMasterSkill(aIndex)
```

```lua
local isMaster = CheckUserIsMasterSkill(aIndex)
```

### TrocarBauPlayer

```lua
TrocarBauPlayer(aIndex, vaultNumber)
```

```lua
TrocarBauPlayer(aIndex, 1)
```

### UserGuildNumber

```lua
UserGuildNumber(aIndex)
```

```lua
local gNum = UserGuildNumber(aIndex)
```

### UserGuildName

```lua
UserGuildName(aIndex)
```

```lua
local gName = UserGuildName(aIndex)
```

### GetGuildRelationShip

```lua
GetGuildRelationShip(aIndex, TargetIndex)
```

```lua
local rel = GetGuildRelationShip(aIndex, Target)
```

### AddCoins

```lua
AddCoins(aIndex, Coin1, Coin2, Coin3)
```

```lua
AddCoins(aIndex, 100, 0, 0)
```

### RemoveCoins

```lua
RemoveCoins(aIndex, Coin1, Coin2, Coin3)
```

```lua
RemoveCoins(aIndex, 50, 0, 0)
```

### GetMapObject

```lua
GetMapObject(aIndex)
```

```lua
local map = GetMapObject(aIndex)
```

### GetLanguageObject

```lua
GetLanguageObject(aIndex)
```

```lua
local lang = GetLanguageObject(aIndex)
```

### GetNameObject

```lua
GetNameObject(aIndex)
```

```lua
local name = GetNameObject(aIndex)
```

### GetAccountObject

```lua
GetAccountObject(aIndex)
```

```lua
local acc = GetAccountObject(aIndex)
```

### gObjAdd

```lua
gObjAdd(socket, ipAddr, aIndex)
```

```lua
gObjAdd(sock, "127.0.0.1", aIndex)
```

### gObjDel

```lua
gObjDel(aIndex)
```

```lua
gObjDel(aIndex)
```

### gObjIsConnectedGP

```lua
gObjIsConnectedGP(aIndex)
```

```lua
local connected = gObjIsConnectedGP(aIndex)
```

### gObjCheckOffAttack

```lua
gObjCheckOffAttack(aIndex)
```

```lua
local isOff = gObjCheckOffAttack(aIndex)
```

### gObjCheckOffStore

```lua
gObjCheckOffStore(aIndex)
```

```lua
local isOff = gObjCheckOffStore(aIndex)
```

### KillPlayer

```lua
KillPlayer(aIndex)
```

```lua
KillPlayer(aIndex)
```

### DamageSend

```lua
DamageSend(aIndex, TargetIndex, reflet, damage, type, shieldDamage)
```

```lua
DamageSend(aIndex, Target, 0, 100, 0, 10)
```

### MakePreview

```lua
MakePreview(aIndex)
```

```lua
MakePreview(aIndex)
```

### ClearViewPort

```lua
ClearViewPort(aIndex)
```

```lua
ClearViewPort(aIndex)
```

### CloseChar

```lua
CloseChar(aIndex, type)
```

```lua
CloseChar(aIndex, 0)
```

### FireWorks

```lua
FireWorks(aIndex, map, x, y)
```

```lua
FireWorks(aIndex, 0, 125, 125)
```

## Movement & World

### Teleport

```lua
Teleport(aIndex, map, x, y)
```

Teleporta o jogador para o mapa e coordenadas.

```lua
Teleport(aIndex, 0, 125, 125)
```

### TeleportMap

```lua
TeleportMap(aIndex, range)
```

Teleporta o jogador dentro do mapa (range).

```lua
TeleportMap(aIndex, 5)
```

### TeleportMapRange

```lua
TeleportMapRange(aIndex, map, x, y, range)
```

Teleporta o jogador para mapa/x/y com range de posicao.

```lua
TeleportMapRange(aIndex, 0, 125, 125, 10)
```

### MoveObject

```lua
MoveObject(aIndex)
```

```lua
MoveObject(aIndex)
```

### MoveGate

```lua
MoveGate(aIndex, gate)
```

```lua
MoveGate(aIndex, 1)
```

### gObjSetPosition

```lua
gObjSetPosition(aIndex, x, y)
```

```lua
gObjSetPosition(aIndex, 125, 125)
```

### SetMapMonster

```lua
SetMapMonster(aIndex, map, x, y)
```

```lua
SetMapMonster(aIndex, 0, 125, 125)
```

### GetMapAttr

```lua
GetMapAttr(map, x, y, attr)
```

```lua
local val = GetMapAttr(0, 125, 125, 1)
```

## Items & Inventory

### ItemSerialCreate

```lua
ItemSerialCreate(aIndex, map, x, y, ItemID, Level, Dur, Op1, Op2, Op3, Exc)
```

```lua
ItemSerialCreate(aIndex, 0, 125, 125, 30, 0, 0, 0, 0, 0, 0)
```

### ItemSerialCreatePeriodic

```lua
ItemSerialCreatePeriodic(aIndex, map, ...args...)
```

```lua
ItemSerialCreatePeriodic(aIndex, map, ...)
```

### ItemSerialCreateComplete

```lua
ItemSerialCreateComplete(aIndex, map, x, y, ItemIndex, level, dur, op1, op2, op3, ownerIndex, exc, ancient, timer)
```

```lua
ItemSerialCreateComplete(...)
```

### CreateItemInventory

```lua
CreateItemInventory(aIndex, ItemID, Level, Op1, Op2, Op3, Exc, Ancient, JoH, SockBonus, Sock1, Sock2, Sock3, Sock4, Sock5, Timer)
```

Cria item no inventario do jogador (parametros completos).

```lua
CreateItemInventory(aIndex, 22, 15, 1, 1, 1, 63, 0, 0, 0, 255, 255, 255, 255, 255, 0)
```

### CreateItemInventory2

```lua
CreateItemInventory2(aIndex, ItemID, Level, Op1, Op2, Op3, Exc, Ancient, JoH, socket, Timer)
```

```lua
CreateItemInventory2(...)
```

### CreateItemMap

```lua
CreateItemMap(aIndex, Map, X, Y, ItemIndex, level, op1, op2, op3, exc, Ancient, JoH, socket, Timer)
```

```lua
CreateItemMap(aIndex, 0, 125, 125, 22, 0, 0, 0, 0, 0, 0, 0, 0, 0)
```

### InventoryDeleteItem

```lua
InventoryDeleteItem(aIndex, slot)
```

```lua
InventoryDeleteItem(aIndex, 0)
```

### SendInventoryDeleteItem

```lua
SendInventoryDeleteItem(aIndex, slot)
```

```lua
SendInventoryDeleteItem(aIndex, 0)
```

### CreateInventoryItem

```lua
CreateInventoryItem(aIndex, ItemIndex, level, dur, op1, op2, op3, exc)
```

```lua
CreateInventoryItem(aIndex, 22, 0, 0, 0, 0, 0, 0)
```

### ItemListSend

```lua
ItemListSend(aIndex)
```

```lua
ItemListSend(aIndex)
```

### GetWarehouseList

```lua
GetWarehouseList(aIndex, string)
```

```lua
GetWarehouseList(aIndex, "ListData")
```

### InventoryCheckSpaceByItem

```lua
InventoryCheckSpaceByItem(aIndex, ItemIndex)
```

```lua
local ok = InventoryCheckSpaceByItem(aIndex, 22)
```

### InventoryCheckSpaceBySize

```lua
InventoryCheckSpaceBySize(aIndex, width, height)
```

```lua
local ok = InventoryCheckSpaceBySize(aIndex, 2, 2)
```

### GetStackItem

```lua
GetStackItem(ItemIndex)
```

```lua
local stack = GetStackItem(7181)
```

### GetInventoryEmptySlotCount

```lua
GetInventoryEmptySlotCount(aIndex)
```

```lua
local count = GetInventoryEmptySlotCount(aIndex)
```

### GetInventoryItemCount

```lua
GetInventoryItemCount(aIndex, ItemIndex, level)
```

```lua
local count = GetInventoryItemCount(aIndex, 22, 0)
```

### DeleteItemCount

```lua
DeleteItemCount(aIndex, ItemIndex, level, count)
```

```lua
DeleteItemCount(aIndex, 22, 0, 5)
```

### PersonalShopBuyItem

```lua
PersonalShopBuyItem(aIndex, TargetIndex, name, slot)
```

```lua
PersonalShopBuyItem(aIndex, Target, "ItemName", 0)
```

### DropEventItemBag

```lua
DropEventItemBag(aIndex, SpecialValue)
```

```lua
DropEventItemBag(aIndex, 1)
```

### SetElementSlot

```lua
SetElementSlot(stack, x, y, width, height, active, pet)
```

```lua
SetElementSlot(0, 0, 0, 50, 50, 1, 0)
```

### setVisualInventory

```lua
setVisualInventory(active)
```

```lua
setVisualInventory(1)
```

### SetDarkSpirit

```lua
SetDarkSpirit(ItemIndex, modelName, objectName)
```

```lua
SetDarkSpirit(22, "Model", "Obj")
```

## Monsters & NPCs

### AddMonster

```lua
AddMonster(map)
```

```lua
local idx = AddMonster(0)
```

### SetPositionMonster

Alias: `SetPositionMonsterLua`.

```lua
SetPositionMonster(aIndex, map)
```

```lua
SetPositionMonster(aIndex, 0)
```

### SetMonster

```lua
SetMonster(aIndex, MonsterClass)
```

```lua
SetMonster(aIndex, 0)
```

### gObjMonsterTopHitDamageUser

```lua
gObjMonsterTopHitDamageUser(aIndex)
```

```lua
local topHitter = gObjMonsterTopHitDamageUser(aIndex)
```

### ReloadMonsterMap

```lua
ReloadMonsterMap(map)
```

```lua
ReloadMonsterMap(0)
```

## Party

### CreateParty

```lua
CreateParty(aIndex)
```

```lua
CreateParty(aIndex)
```

### DestroyParty

```lua
DestroyParty(aIndex)
```

```lua
DestroyParty(aIndex)
```

### GetMemberCountParty

```lua
GetMemberCountParty(index)
```

```lua
local count = GetMemberCountParty(PartyIndex)
```

### AddMemberParty

```lua
AddMemberParty(PartyNumber, TargetIndex)
```

```lua
AddMemberParty(pNum, Target)
```

### IsLeaderParty

```lua
IsLeaderParty(index, aIndex)
```

```lua
local isLeader = IsLeaderParty(PartyIndex, aIndex)
```

### IsMemberParty

```lua
IsMemberParty(index, aIndex)
```

```lua
local isMember = IsMemberParty(PartyIndex, aIndex)
```

### IsParty

```lua
IsParty(index)
```

```lua
local isP = IsParty(index)
```

### GetMemberIndexParty

```lua
GetMemberIndexParty(index, number)
```

```lua
local pIdx = GetMemberIndexParty(PartyIndex, 0)
```

### GCPartyResultSend

```lua
GCPartyResultSend(aIndex, result)
```

```lua
GCPartyResultSend(aIndex, 1)
```

### GCPartyDelMemberSend

```lua
GCPartyDelMemberSend(aIndex)
```

```lua
GCPartyDelMemberSend(aIndex)
```

### GCPartyListSend

```lua
GCPartyListSend(aIndex)
```

```lua
GCPartyListSend(aIndex)
```

## Quests & Events

### CheckQuestListState

```lua
CheckQuestListState(Value1, Value2, Value3)
```

```lua
local state = CheckQuestListState(aIndex, 1, 1)
```

### AddQuestList

```lua
AddQuestList(Value1, Value2, Value3)
```

```lua
AddQuestList(aIndex, 1, 1)
```

### InsertQuestReward

```lua
InsertQuestReward(Value1, Value2)
```

```lua
InsertQuestReward(aIndex, 1)
```

### GCQuestInfoSend

```lua
GCQuestInfoSend(Value1)
```

```lua
GCQuestInfoSend(aIndex)
```

### ResetQuest

```lua
ResetQuest(aIndex)
```

```lua
ResetQuest(aIndex)
```

### SendQuestPrize

```lua
SendQuestPrize(aIndex, reward, amount)
```

```lua
SendQuestPrize(aIndex, 1, 100)
```

### StartBC

```lua
StartBC()
```

```lua
StartBC()
```

### StartDS

```lua
StartDS()
```

```lua
StartDS()
```

### StartCC

```lua
StartCC()
```

```lua
StartCC()
```

### StartIT

```lua
StartIT()
```

```lua
StartIT()
```

### ReceiveEventReward

```lua
ReceiveEventReward(aIndex, EventID)
```

```lua
ReceiveEventReward(aIndex, 1)
```

## Timer (Callback Atrasado)

### Timer.TimeOut

```lua
Timer.TimeOut(Delay, Callback, aIndex, ...)
```

Executa uma funcao Lua apos um tempo (Delay em segundos). Compativel com Sol2 e Old Lua.

```lua
Timer.TimeOut(2, function(aIndex) LogAddC(3, "Timer OK!") end, aIndex)
```

## System & Server Info

### GetTick

```lua
GetTick()
```

```lua
local t = GetTick()
```

### GetTickGS

```lua
GetTickGS()
```

```lua
local t = GetTickGS()
```

### GetServerName

```lua
GetServerName()
```

```lua
local s = GetServerName()
```

### GetTimeDays

```lua
GetTimeDays(dOw, d, h, m, s)
```

```lua
local diff = GetTimeDays(0, 1, 12, 0, 0)
```

### SearchIndex

```lua
SearchIndex(ssocket, ipaddr)
```

```lua
local idx = SearchIndex(sock, "127.0.0.1")
```

### LevelExperience

```lua
LevelExperience(Level)
```

```lua
local exp = LevelExperience(400)
```

### SendCostTradeX

```lua
SendCostTradeX(aIndex, Type, coin)
```

```lua
SendCostTradeX(aIndex, 1, 1000)
```

### ChaosMixSend

```lua
ChaosMixSend(aIndex, result)
```

```lua
ChaosMixSend(aIndex, 1)
```

### ChaosBoxInit

```lua
ChaosBoxInit(aIndex)
```

```lua
ChaosBoxInit(aIndex)
```

### ChaosBoxSend

```lua
ChaosBoxSend(aIndex, type)
```

```lua
ChaosBoxSend(aIndex, 1)
```

### CheckCustomChaosBox

```lua
CheckCustomChaosBox(aIndex)
```

```lua
CheckCustomChaosBox(aIndex)
```

### OpenChaosMachineGenesis

```lua
OpenChaosMachineGenesis(aIndex)
```

```lua
OpenChaosMachineGenesis(aIndex)
```

### ChaosBoxGenesisInit

```lua
ChaosBoxGenesisInit(aIndex)
```

```lua
ChaosBoxGenesisInit(aIndex)
```

### ChaosBoxGenesisMixSend

```lua
ChaosBoxGenesisMixSend(aIndex, state)
```

```lua
ChaosBoxGenesisMixSend(aIndex, 1)
```

### ChaosBoxGenesisItemListSend

```lua
ChaosBoxGenesisItemListSend(aIndex)
```

```lua
ChaosBoxGenesisItemListSend(aIndex)
```

### ChaosBoxGenesisCreateItem

```lua
ChaosBoxGenesisCreateItem(aIndex, type, level, op1, op2, op3, exc, ...)
```

```lua
ChaosBoxGenesisCreateItem(aIndex, ...)
```

### SaveChaosBoxGenesis

```lua
SaveChaosBoxGenesis(aIndex)
```

```lua
SaveChaosBoxGenesis(aIndex)
```

### ReloadCashShop

```lua
ReloadCashShop()
```

```lua
ReloadCashShop()
```

### ReloadChaosMix

```lua
ReloadChaosMix()
```

```lua
ReloadChaosMix()
```

### ReloadCharacter

```lua
ReloadCharacter()
```

```lua
ReloadCharacter()
```

### ReloadCommon

```lua
ReloadCommon()
```

```lua
ReloadCommon()
```

### ReloadCustom

```lua
ReloadCustom()
```

```lua
ReloadCustom()
```

### ReloadEvent

```lua
ReloadEvent()
```

```lua
ReloadEvent()
```

### ReloadEventItemBag

```lua
ReloadEventItemBag()
```

```lua
ReloadEventItemBag()
```

### ReloadHack

```lua
ReloadHack()
```

```lua
ReloadHack()
```

### ReloadItem

```lua
ReloadItem()
```

```lua
ReloadItem()
```

### ReloadMonster

```lua
ReloadMonster()
```

```lua
ReloadMonster()
```

### ReloadMove

```lua
ReloadMove()
```

```lua
ReloadMove()
```

### ReloadQuest

```lua
ReloadQuest()
```

```lua
ReloadQuest()
```

### ReloadShop

```lua
ReloadShop()
```

```lua
ReloadShop()
```

### ReloadSkill

```lua
ReloadSkill()
```

```lua
ReloadSkill()
```

### ReloadUtil

```lua
ReloadUtil()
```

```lua
ReloadUtil()
```

### ReloadLua

```lua
ReloadLua()
```

```lua
ReloadLua()
```

### ReloadLua2

```lua
ReloadLua2()
```

```lua
ReloadLua2()
```

## Packet System

### SendPacketMain

```lua
SendPacketMain(aIndex, packet, size)
```

```lua
SendPacketMain(aIndex, pkt, size)
```

### CreatePacket

```lua
CreatePacket(PacketName, PacketID)
```

```lua
CreatePacket("MyPkt", 0xF1)
```

### SetBytePacket

```lua
SetBytePacket(PacketName, Value)
```

```lua
SetBytePacket("MyPkt", 0x01)
```

### SetWordPacket

```lua
SetWordPacket(PacketName, Value)
```

```lua
SetWordPacket("MyPkt", 0x100)
```

### SetDwordPacket

```lua
SetDwordPacket(PacketName, Value)
```

```lua
SetDwordPacket("MyPkt", 123456)
```

### SetCharPacket

```lua
SetCharPacket(PacketName, String)
```

```lua
SetCharPacket("MyPkt", "Hello")
```

### SetCharPacketLength

```lua
SetCharPacketLength(PacketName, String, Length)
```

```lua
SetCharPacketLength("MyPkt", "Hello", 5)
```

### GetBytePacket

```lua
GetBytePacket(PacketName, Offset)
```

```lua
local b = GetBytePacket("MyPkt", 0)
```

### GetWordPacket

```lua
GetWordPacket(PacketName, Offset)
```

```lua
local w = GetWordPacket("MyPkt", 0)
```

### GetDwordPacket

```lua
GetDwordPacket(PacketName, Offset)
```

```lua
local dw = GetDwordPacket("MyPkt", 0)
```

### GetCharPacket

```lua
GetCharPacket(PacketName, Offset)
```

```lua
local c = GetCharPacket("MyPkt", 0)
```

### GetCharPacketLength

```lua
GetCharPacketLength(PacketName, Offset, Length)
```

```lua
local s = GetCharPacketLength("MyPkt", 0, 5)
```

### SendPacket

```lua
SendPacket(PacketName, aIndex)
```

```lua
SendPacket("MyPkt", aIndex)
```

### ClearPacket

```lua
ClearPacket(PacketName)
```

```lua
ClearPacket("MyPkt")
```

## Object Classes (Reference)

Os metodos abaixo estao disponiveis em instancias de `User`/`Object`.

```lua
local player = User.new(aIndex)
player:getName()
player:setLevel(100)
```

Para a lista completa de metodos de classe, consulte docs anteriores. Para uso simples, prefira os getters globais como `GetNameObject(aIndex)`.
