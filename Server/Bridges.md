# S6 Server Events (Bridges)

Documentacao para clientes: callbacks Lua chamados pelo GameServer.

> Verified on 2026-02-02. Atualizado em 2026-05-23.

## System & Main Loops

### GameServer

```lua
GameServer()
```

Chamado quando o servidor termina de carregar.

```lua
function GameServer() LogAdd(1, "Server loaded.") end
```

### TimerSystem

```lua
TimerSystem()
```

Executado a cada segundo (loop de timer).

```lua
function TimerSystem() LogAddTD("Tick") end
```

## Character Management

### EnterCharacter

```lua
EnterCharacter(aIndex)
```

Chamado quando o personagem entra no jogo (antes de aparecer no mundo).

```lua
function EnterCharacter(aIndex) SendMessage("Bem-vindo!", aIndex, 1) end
```

### GM_OnCharacterEntry

```lua
GM_OnCharacterEntry(aIndex)
```

Executado quando o personagem entra no mundo. Helpers: `GetObjectAuthority(Index)`, `CommandSend(Index, "comando")`, `LogColor(Tipo, "msg")`.

```lua
function GM_OnCharacterEntry(aIndex)
    local auth = GetObjectAuthority(aIndex)
    if auth == 32 or auth == 8 then
        CommandSend(aIndex, "/hide")
        LogColor(3, ">> Admin oculto ativado.")
    end
end
```

### PlayerLogout

```lua
PlayerLogout(aIndex, Name, Account)
```

Chamado quando o jogador desconecta.

```lua
function PlayerLogout(aIndex, Name, Account) LogAdd(1, Name .. " saiu.") end
```

### DeleteCharacter

```lua
DeleteCharacter(aIndex, Name)
```

Chamado ao deletar personagem. Retorno 1 = permite, 0 = bloqueia.

```lua
function DeleteCharacter(aIndex, Name) return 1 end
```

### RespawnUser

```lua
RespawnUser(aIndex)
```

Chamado ao respawnar o jogador.

```lua
function RespawnUser(aIndex) end
```

### AutoResetPlayerProc

```lua
AutoResetPlayerProc(aIndex)
```

Chamado na logica de auto-reset.

```lua
function AutoResetPlayerProc(aIndex) end
```

### CharacterSet

```lua
CharacterSet(aIndex)
```

Chamado quando os dados do personagem sao definidos.

```lua
function CharacterSet(aIndex) end
```

### LevelUpPointAdd

```lua
LevelUpPointAdd(aIndex, Type)
```

Chamado ao adicionar ponto de level up. Retorno 0 = bloqueia, outro = permite.

```lua
function LevelUpPointAdd(aIndex, Type) return 0 end
```

## Combat & Damage

### PlayerAttack

```lua
PlayerAttack(aIndex, TargetIndex)
```

Chamado no ataque jogador vs jogador. Retorno 1 = permite, 0 = bloqueia.

```lua
function PlayerAttack(aIndex, TargetIndex) return 1 end
```

### OnBasicAttack

```lua
OnBasicAttack(UserIndex, TargetIndex)
```

Permite bloquear ataques basicos (hit/soco). Retorno 0 = Bloqueia, 1 = Permite.

```lua
function OnBasicAttack(UserIndex, TargetIndex) return 0 end
```

### OnSkillAttack

```lua
OnSkillAttack(UserIndex, TargetIndex, SkillID)
```

Permite bloquear skills via script. Retorno 0 = Bloqueia, 1 = Permite.

```lua
function OnSkillAttack(UserIndex, TargetIndex, SkillID)
    if SkillID == 22 then return 0 end
    return 1
end
```

### OnUserDamage

```lua
OnUserDamage(aIndex, TargetIndex, damage, skill, combo, flag)
```

Chamado quando o jogador causa dano. Retornar outro valor altera o dano aplicado.

```lua
function OnUserDamage(aIndex, TargetIndex, damage, skill, combo, flag) return damage end
```

### PlayerDie

```lua
PlayerDie(aIndex, TargetIndex)
```

Chamado quando o jogador morre (atacante = TargetIndex).

```lua
function PlayerDie(aIndex, TargetIndex) end
```

### PlayerAttackFenrirSkill

```lua
PlayerAttackFenrirSkill(aIndex, TargetIndex)
```

Chamado no ataque de skill Fenrir. Retorno 1 = permite.

```lua
function PlayerAttackFenrirSkill(aIndex, TargetIndex) return 1 end
```

## Items & Inventory

### PlayerDropItem

```lua
PlayerDropItem(aIndex, x, y, Slot)
```

Chamado ao dropar item. Retorno 0 = bloqueia o drop.

```lua
function PlayerDropItem(aIndex, x, y, Slot) return 1 end
```

### PlayerUseItem

```lua
PlayerUseItem(aIndex, SourceSlot, TargetSlot)
```

Chamado ao usar item. Retorno 1 = permite.

```lua
function PlayerUseItem(aIndex, SourceSlot, TargetSlot) return 1 end
```

### PlayerMoveItem

```lua
PlayerMoveItem(aIndex, SourceSlot, TargetSlot)
```

Chamado ao mover item no inventario.

```lua
function PlayerMoveItem(aIndex, SourceSlot, TargetSlot) end
```

### PlayerSellItem

```lua
PlayerSellItem(aIndex, Slot)
```

Chamado ao vender item. Retorno 1 = permite.

```lua
function PlayerSellItem(aIndex, Slot) return 1 end
```

### PlayerRepairItem

```lua
PlayerRepairItem(aIndex, Slot)
```

Chamado ao reparar item. Retorno 1 = permite.

```lua
function PlayerRepairItem(aIndex, Slot) return 1 end
```

### PlayerCanEquipItem

```lua
PlayerCanEquipItem(aIndex, Slot, ItemID)
```

Chamado ao equipar item. Retorno 1 = permite, 0 = bloqueia.

```lua
function PlayerCanEquipItem(aIndex, Slot, ItemID) return 1 end
```

### CanEquipElementSlot

```lua
CanEquipElementSlot(aIndex, Slot)
```

Chamado ao equipar no slot elemental. Retorno 1 = permite.

```lua
function CanEquipElementSlot(aIndex, Slot) return 1 end
```

### PlayerRingEquiped

```lua
PlayerRingEquiped(aIndex)
```

Chamado ao equipar anel.

```lua
function PlayerRingEquiped(aIndex) end
```

## Movement

### PlayerMove

```lua
PlayerMove(aIndex, Map, X, Y, TargeX, TargetY)
```

Chamado quando o jogador se move.

```lua
function PlayerMove(aIndex, Map, X, Y, TX, TY) end
```

### CharacterMove

```lua
CharacterMove(aIndex, Map, X, Y)
```

Chamado no movimento do personagem (gate/teleporte). Retorno 0 = bloqueia.

```lua
function CharacterMove(aIndex, Map, X, Y) return 0 end
```

## NPC & Monsters

### NpcTalk

```lua
NpcTalk(NpcIndex, PlayerIndex)
```

Chamado quando o jogador fala com NPC. Retorno 0 = bloqueia dialogo.

```lua
function NpcTalk(NpcIndex, PlayerIndex) return 0 end
```

### MonsterDie

```lua
MonsterDie(aIndex, TargetIndex)
```

Chamado quando monstro morre (aIndex = monstro, TargetIndex = jogador que matou).

```lua
function MonsterDie(aIndex, TargetIndex) end
```

### MonsterDieGiveItem

```lua
MonsterDieGiveItem(aIndex, TargetIndex)
```

Chamado ao dar item do monstro ao jogador.

```lua
function MonsterDieGiveItem(aIndex, TargetIndex) end
```

### MonsterReload

```lua
MonsterReload()
```

Chamado ao recarregar monstros.

```lua
function MonsterReload() end
```

### ReloadLuaMonster

```lua
ReloadLuaMonster()
```

Chamado ao recarregar Lua de monstros.

```lua
function ReloadLuaMonster() end
```

## Trade, Shops & Warehouse

### PlayerSendTrade

```lua
PlayerSendTrade(aIndex, TargetIndex)
```

Chamado ao enviar pedido de trade. Retorno 1 = permite.

```lua
function PlayerSendTrade(aIndex, TargetIndex) return 1 end
```

### PlayerTradeOk

```lua
PlayerTradeOk(aIndex, TargetIndex)
```

Chamado ao aceitar trade. Retorno 1 = permite.

```lua
function PlayerTradeOk(aIndex, TargetIndex) return 1 end
```

### PlayerSendTradeX

```lua
PlayerSendTradeX(aIndex, TargetIndex)
```

Chamado ao enviar trade com moedas (WC/WP/GP). Retorno 1 = permite.

```lua
function PlayerSendTradeX(aIndex, TargetIndex) return 1 end
```

### PlayerTradeXOk

```lua
PlayerTradeXOk(aIndex, TargetIndex)
```

Chamado ao aceitar trade com moedas. Retorno 1 = permite.

```lua
function PlayerTradeXOk(aIndex, TargetIndex) return 1 end
```

### TradeXReceiveCoins

```lua
TradeXReceiveCoins(aIndex, Value)
```

Chamado quando o jogador recebe moedas no trade.

```lua
function TradeXReceiveCoins(aIndex, Value) end
```

### PlayerOpenShop

```lua
PlayerOpenShop(aIndex)
```

Chamado ao abrir loja pessoal. Retorno 1 = permite.

```lua
function PlayerOpenShop(aIndex) return 1 end
```

### PlayerCloseShop

```lua
PlayerCloseShop(aIndex)
```

Chamado ao fechar loja pessoal.

```lua
function PlayerCloseShop(aIndex) end
```

### PlayerVaultOpen

```lua
PlayerVaultOpen(aIndex)
```

Chamado ao abrir o bau.

```lua
function PlayerVaultOpen(aIndex) end
```

### PlayerVaultClose

```lua
PlayerVaultClose(aIndex)
```

Chamado ao fechar o bau.

```lua
function PlayerVaultClose(aIndex) end
```

### CheckPersonalShopValue

```lua
CheckPersonalShopValue(aIndex, Slot)
```

Chamado ao verificar valor do item na loja. Retorno 1 = permite.

```lua
function CheckPersonalShopValue(aIndex, Slot) return 1 end
```

### PersonalShopDecreaseValue

```lua
PersonalShopDecreaseValue(aIndex, Value)
```

Chamado ao diminuir valor (venda na loja).

```lua
function PersonalShopDecreaseValue(aIndex, Value) end
```

### PersonalShopAddValue

```lua
PersonalShopAddValue(aIndex, Value)
```

Chamado ao adicionar valor (venda na loja).

```lua
function PersonalShopAddValue(aIndex, Value) end
```

### ItemBuyCheckCoins

```lua
ItemBuyCheckCoins(aIndex, Value)
```

Chamado ao comprar item (verificacao de moedas). Retorno 1 = permite.

```lua
function ItemBuyCheckCoins(aIndex, Value) return 1 end
```

### ItemBuyBuyError

```lua
ItemBuyBuyError(aIndex)
```

Chamado quando ha erro na compra.

```lua
function ItemBuyBuyError(aIndex) end
```

### ItemBuyDecreaseCoins

```lua
ItemBuyDecreaseCoins(aIndex, Coin1, Coin2, Coin3)
```

Chamado ao descontar moedas na compra.

```lua
function ItemBuyDecreaseCoins(aIndex, Coin1, Coin2, Coin3) end
```

### ItemSellAddCoins

```lua
ItemSellAddCoins(aIndex, Coin1, Coin2, Coin3)
```

Chamado ao adicionar moedas na venda.

```lua
function ItemSellAddCoins(aIndex, Coin1, Coin2, Coin3) end
```

## Chaos Box

### CheckCustomChaosBox

```lua
CheckCustomChaosBox(aIndex)
```

Chamado na verificacao da Chaos Box custom.

```lua
function CheckCustomChaosBox(aIndex) end
```

### ChaosMachineGenesisMix

```lua
ChaosMachineGenesisMix(aIndex)
```

Chamado na mix da Chaos Machine Genesis.

```lua
function ChaosMachineGenesisMix(aIndex) end
```

## Party & Guild

### PlayerSendParty

```lua
PlayerSendParty(aIndex, TargetIndex)
```

Chamado ao enviar convite de party. Retorno 1 = permite.

```lua
function PlayerSendParty(aIndex, TargetIndex) return 1 end
```

### GuildWarProc

```lua
GuildWarProc(G1, P1, G2, P2)
```

Chamado no processo de guerra de guild.

```lua
function GuildWarProc(G1, P1, G2, P2) end
```

### DeclareWar

```lua
DeclareWar(aIndex)
```

Chamado ao declarar guerra. Retorno 1 = permite.

```lua
function DeclareWar(aIndex) return 1 end
```

## Other System Events

### QueryAsyncProcess

```lua
QueryAsyncProcess(QueryName, Identification, aIndex)
```

Chamado no processamento assincrono de queries.

```lua
function QueryAsyncProcess(QueryName, Identification, aIndex) end
```

### ChatProc

```lua
ChatProc(aIndex, Message)
```

Chamado ao processar mensagem de chat. Retorno 0 = bloqueia a mensagem.

```lua
function ChatProc(aIndex, Message) return 0 end
```

### MacAddressPlayer

```lua
MacAddressPlayer(aIndex, MacAddress)
```

Chamado quando o MAC do jogador e recebido.

```lua
function MacAddressPlayer(aIndex, MacAddress) end
```

### GameServerProtocol

```lua
GameServerProtocol(aIndex, Head, PacketName)
```

Chamado ao processar pacote custom (Head + PacketName).

```lua
function GameServerProtocol(aIndex, Head, PacketName) end
```

### ReceiveEventReward

```lua
ReceiveEventReward(aIndex, EventID)
```

Chamado quando o jogador recebe recompensa de evento.

```lua
function ReceiveEventReward(aIndex, EventID) end
```
