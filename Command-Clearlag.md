🧹 Sistema ClearLag - Documentação para GitHub Wiki
# 🚀 ClearLag Command System

> Sistema avançado de gerenciamento de entidades e performance para servidores Minecraft

## 📋 Comandos Disponíveis

### 🛠️ Comandos Principais
| Comando | Permissão | Descrição | Exemplo |
|---------|-----------|-----------|---------|
| `/Lagg clear` | OP+ | Remove entidades inúteis | `/Lagg clear` |
| `/Lagg killmobs` | OP+ | Remove mobs não protegidos | `/Lagg killmobs` |
| `/Lagg area <raio>` | OP+ | Limpa área ao redor | `/Lagg area 50` |
| `/Lagg reload` | OP++ | Recarrega configurações | `/Lagg reload` |

### 📊 Monitoramento
| Comando | Descrição | Saída Exemplo |
|---------|-----------|---------------|
| `/Lagg check` | Verifica entidades no mundo | "O mundo tem 142 entidades" |
| `/Lagg lista` | Top 10 coordenadas com mais itens | Lista detalhada de locais |
| `/Lagg tps` | Verifica TPS do servidor | "TPS atual: 19.85" |
| `/Lagg ping` | Mostra seu ping | "Seu ping: 42 ms" |

### ⚙️ Configuração
| Comando | Função |
|---------|--------|
| `/Lagg whitelist add` | Adiciona item segurado à whitelist |
| `/Lagg whitelist remove` | Remove item da whitelist |
| `/Lagg whitelist list` | Lista itens protegidos |

## ⚡ Funcionalidades Avançadas

📌 Exemplos Práticos
1. Limpeza manual:
/Lagg clear
> [ClearLag] Foram removidas 142 entidades
2. Proteger item atual:
Segure um diamante e digite:
/Lagg whitelist add
> Item minecraft:diamond adicionado à whitelist!
3. Verificar performance:
/Lagg tps
> TPS atual: 19.85
/Lagg ping
> Seu ping: 42 ms
⚙️ Configuração
Edite config/guardapanda/clearlag_config.json:

{
  "auto_removal": {
    "enabled": true,
    "interval": 300,
    "clear_entities": true,
    "clear_items": true
  },
  "protected_items": [
    "minecraft:diamond",
    "minecraft:nether_star"
  ]
}
❓ FAQ
Q: Como desativar a limpeza automática?
A: Edite o config e defina "enabled": false

Q: Meu item foi removido por engano
A: Use /Lagg whitelist add segurando o item

Q: Como ver itens protegidos?
A: Use /Lagg whitelist list

### 🔄 Limpeza Automática
```mermaid
graph TD
    A[Início] --> B{Intervalo atingido?}
    B -->|Sim| C[Enviar avisos]
    C --> D[Remover entidades]
    D --> E[Notificar jogadores]
    B -->|Não| F[Continuar monitorando]
