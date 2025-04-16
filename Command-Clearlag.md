# 🚀 ClearLag Command System - Documentação Completa

## 📋 Comandos Disponíveis

### 🛠️ Comandos Principais (Expandido)

| Comando               | Permissão | Descrição                     | Exemplo         |
|-----------------------|-----------|-------------------------------|-----------------|
| `/Lagg clear`         | OP+       | Limpeza geral de entidades    | `/Lagg clear`   |
| `/Lagg killmobs`      | OP+       | Remove mobs não protegidos    | `/Lagg killmobs`|
| `/Lagg area <raio>`   | OP+       | Limpa área específica         | `/Lagg area 50` |
| `/Lagg reload`        | OP++      | Recarrega configurações       | `/Lagg reload`  |
| `/Lagg halt`          | OP++      | Congela spawns e eventos      | `/Lagg halt`    |

### 📊 Monitoramento de Performance

| Comando            | Descrição                          | Saída Exemplo                  |
|--------------------|------------------------------------|--------------------------------|
| `/Lagg check`      | Verifica entidades no mundo        | "O mundo tem 142 entidades"    |
| `/Lagg lista`      | Top 10 coordenadas com mais itens  | Lista detalhada de locais      |
| `/Lagg tps`        | Verifica TPS do servidor           | "TPS atual: 19.85"             |
| `/Lagg ping`       | Mostra seu ping                    | "Seu ping: 42 ms"              |
| `/Lagg memory`     | Mostra uso de memória              | "Uso: 1.2GB/4GB"               |
| `/Lagg gc`         | Força coleta de lixo               | "GC executado"                 |
| `/Lagg performance`| Visão geral de performance         | Relatório detalhado            |

### 🗂️ Controle de Chunks

| Comando                                | Descrição                          |
|----------------------------------------|------------------------------------|
| `/Lagg chunkcontrol enable/disable`    | Ativa/desativa sistema             |
| `/Lagg chunkcontrol list`              | Lista chunks forçados              |
| `/Lagg chunkcontrol limit <n>`         | Define limite por jogador          |
| `/Lagg chunkcontrol unloadall`         | Descarrega chunks inativos         |
| `/Lagg chunkcontrol info`              | Informações detalhadas             |

### ⚙️ Sistemas de Limitação

| Comando                              | Descrição                          |
|--------------------------------------|------------------------------------|
| `/Lagg chunklimiter enable/disable`  | Limitação global de chunks         |
| `/Lagg chunklimiter setlimit <n>`    | Define limite máximo               |
| `/Lagg hopperlimiter enable/disable` | Controle de hoppers                |
| `/Lagg hopperlimiter setlimit <n>`   | Limite de transferências           |
| `/Lagg speedlimiter enable/disable`  | Limitação de velocidade            |
| `/Lagg speedlimiter setspeed <m> <f>`| Configura velocidades              |

### 🔐 Whitelist

| Comando                  | Função                          |
|--------------------------|---------------------------------|
| `/Lagg whitelist add`    | Adiciona item à proteção        |
| `/Lagg whitelist remove` | Remove item da proteção         |
| `/Lagg whitelist list`   | Lista itens protegidos          |

### 🛡️ Proteções Especiais
Filtros avançados: Controle por tipo (itens, mobs passivos/agressivos)

Whitelist inteligente: Proteção para entidades e itens específicos

Fallback seguro: Mecanismos anti-crash para operações críticas

### 📊 Otimizações
Gerenciamento inteligente de memória

Controle de chunks baseado em atividade

Limitação automática de hoppers

Prevenção de movimento anormal

### ⚙️ Configuração
Edite config/guardapanda/clearlag_config.json:

{
  "auto_removal": {
    "enabled": true,
    "interval": 300,
    "clear_entities": true,
    "clear_items": true,
    "warning_messages": ["Limpeza em 1 minuto!", "30 segundos!"]
  },
  "protected_items": [
    "minecraft:diamond",
    "minecraft:nether_star"
  ],
  "chunk_limits": {
    "player_limit": 10,
    "global_limit": 500
  },
  "hopper_limits": {
    "transfers_per_minute": 1200,
    "check_interval": 100
  }
}

### 📌 Exemplos Práticos
Limpeza manual:
/Lagg clear

[ClearLag] Foram removidas 142 entidades

Proteger item atual:
Segure um diamante e digite:
/Lagg whitelist add

Item minecraft:diamond adicionado à whitelist!

Monitorar chunks:
/Lagg chunkcontrol info

Chunks carregados: 142 (12 forçados)

Limitar hoppers:
/Lagg hopperlimiter setlimit 1000

Limite de hoppers definido para 1000 transferências/minuto

### ❓ FAQ Expandido
Q: Como configurar a limpeza automática?
A: Edite o intervalo no config (em segundos) e mensagens de aviso

Q: Como proteger mobs específicos?
A: Use tags ou metadata para identificá-los no sistema

Q: O chunk limiter afeta o desempenho?
A: Na verdade melhora, reduzindo chunks desnecessários

Q: Posso desativar apenas itens ou mobs?
A: Sim, no config defina clear_entities ou clear_items separadamente

Q: Como ver chunks problemáticos?
A: Use /Lagg lista para áreas com muitas entidades

