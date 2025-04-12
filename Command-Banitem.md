🚫 Sistema BanItems - Documentação para GitHub Wiki
# 🛡️ Sistema de Banimento de Itens

> Sistema avançado para controle e restrição de itens em servidores Minecraft

## 📋 Comandos Disponíveis

### 👮‍♂️ Comandos de Administração
| Comando | Permissão | Descrição | Exemplo |
|---------|-----------|-----------|---------|
| `/banitems add <flag> [mensagem]` | OP+ | Bane o item na mão | `/banitems add pickup "Não pode pegar!"` |
| `/banitems remove` | OP+ | Remove banimento do item na mão | `/banitems remove` |
| `/banitems remove <item>` | OP+ | Remove banimento de item específico | `/banitems remove minecraft:diamond` |
| `/banitems reload` | OP+ | Recarrega configurações | `/banitems reload` |

### 🔍 Comandos de Consulta
| Comando | Descrição | Exemplo |
|---------|-----------|---------|
| `/banitems list` | Lista itens banidos | `/banitems list` |
| `/banitems flags` | Mostra todas as flags disponíveis | `/banitems flags` |

### 🔓 Permissões Temporárias
| Comando | Descrição | Exemplo |
|---------|-----------|---------|
| `/banitems perm <jogador> <tempo>` | Concede permissão temporária | `/banitems perm Notch 2h` |

## 🏷️ Flags Disponíveis
hold, use, craft, wear, own, drop, pickup, place,
break, attack, interact, consume, enchant, rename, glide,
smith, mend, fill, unfill, dispense, armorstand_place,
armorstand_take, book_edit, brew, hanging_place, sweeping_edge,
entity_drop, inventory_click, transfer, delete

⚙️ Configuração
Edite config/guardapanda/banitems.json:
{
  "blacklist": {
    "world": {
      "dimensions": {
        "overworld": {
          "items": {
            "minecraft:diamond": {
              "flags": {
                "pickup": {"message": "Diamantes estão banidos!"}
              }
            }
          }
        }
      }
    }
  }
}
📌 Exemplos Práticos
1. Banir item com mensagem personalizada:
/banitems add pickup "Este item está banido!"
> Item minecraft:diamond banido com a flag pickup!
2. Dar permissão temporária:
/banitems perm Notch 3d
> Permissão concedida para Notch usar diamond até: 15/03/2025
3. Ver itens banidos:
/banitems list
=== Itens Banidos ===
- minecraft:diamond (Flags: pickup, drop)

❓ FAQ
Q: Como banir um item completamente?
A: Use a flag delete - /banitems add delete

Q: Como permitir um item apenas para certos jogadores?
A: Use /banitems perm <jogador> <tempo>

Q: Como banir em todos os mundos?
A: Adicione o item na seção "global" do config

Q: Como ver todas as ações que posso banir?
A: Use /banitems flags

🔄 Fluxo de Funcionamento
graph TD
    A[Jogador tenta ação com item] --> B{Item está na lista de banidos?}
    B -->|Não| C[Ação permitida]
    B -->|Sim| D{Flag específica está ativa?}
    D -->|Não| C
    D -->|Sim| E[Bloqueia ação]
    E --> F[Remove item se flag 'delete' ativa]
    E --> G[Mostra mensagem personalizada]
    F --> H[Limpa item do inventário/ambiente]
    G --> I[Feedback visual para jogador]
    
    style A fill:#f9f,stroke:#333
    style B fill:#bbf,stroke:#333
    style D fill:#bbf,stroke:#333
    style E fill:#f96,stroke:#333
    style F fill:#f96,stroke:#333
    style G fill:#6f9,stroke:#333
    style H fill:#6f9,stroke:#333
    style I fill:#6f9,stroke:#333