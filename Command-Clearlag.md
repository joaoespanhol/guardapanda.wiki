<html>
<body>
<!--StartFragment--><h1 style="font-weight: 500; font-size: 27.432px; line-height: 1.5; margin: 18.288px 0px 13.716px; color: rgb(248, 250, 255); font-family: DeepSeek-CJK-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Noto Sans&quot;, Ubuntu, Cantarell, &quot;Helvetica Neue&quot;, Oxygen, &quot;Open Sans&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(41, 42, 45); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">🚀 ClearLag Command System - Documentação Completa</h1><h2 style="font-weight: 500; font-size: 22.86px; line-height: 1.5; margin: 18.288px 0px 13.716px; color: rgb(248, 250, 255); font-family: DeepSeek-CJK-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Noto Sans&quot;, Ubuntu, Cantarell, &quot;Helvetica Neue&quot;, Oxygen, &quot;Open Sans&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(41, 42, 45); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">📋 Comandos Disponíveis</h2><h3 style="font-weight: 500; font-size: 18.288px; line-height: 1.5; margin: 18.288px 0px 13.716px; color: rgb(248, 250, 255); font-family: DeepSeek-CJK-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Noto Sans&quot;, Ubuntu, Cantarell, &quot;Helvetica Neue&quot;, Oxygen, &quot;Open Sans&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(41, 42, 45); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">🛠️ Comandos Principais (Expandido)</h3>
Comando | Permissão | Descrição | Exemplo
-- | -- | -- | --
/Lagg clear | OP+ | Limpeza geral de entidades | /Lagg clear
/Lagg killmobs | OP+ | Remove mobs não protegidos | /Lagg killmobs
/Lagg area <raio> | OP+ | Limpa área específica | /Lagg area 50
/Lagg reload | OP++ | Recarrega configurações | /Lagg reload
/Lagg halt | OP++ | Congela spawns e eventos | /Lagg halt

<h2 style="font-weight: 500; font-size: 22.86px; line-height: 1.5; margin: 18.288px 0px 13.716px; color: rgb(248, 250, 255); font-family: DeepSeek-CJK-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Noto Sans&quot;, Ubuntu, Cantarell, &quot;Helvetica Neue&quot;, Oxygen, &quot;Open Sans&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(41, 42, 45); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">⚡ Funcionalidades Avançadas</h2><!--EndFragment-->
</body>
</html>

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

