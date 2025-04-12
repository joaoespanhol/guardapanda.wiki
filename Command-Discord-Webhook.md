📢 Sistema de Webhooks
# 🌐 Sistema de Integração com Discord

> Sistema avançado para enviar notificações do servidor Minecraft para canais do Discord

## 📋 Webhooks Disponíveis

### 🔗 Configuração Básica
Edite `config/guardapanda_webhooks.json`:
```json
{
  "webhooks": {
    "death": "URL_WEBHOOK_MORTES",
    "join_leave": "URL_WEBHOOK_ENTRADA_SAIDA",
    "bans_kicks": "URL_WEBHOOK_BANIMENTOS",
    "chat": "URL_WEBHOOK_CHAT",
    "sign": "URL_WEBHOOK_PLACAS",
    "server_status": "URL_WEBHOOK_STATUS"
  },
  "commands": {
    "kick": "URL_WEBHOOK_COMANDOS_KICK",
    "ban": "URL_WEBHOOK_COMANDOS_BAN",
    "op": "URL_WEBHOOK_COMANDOS_OP",
    "deop": "URL_WEBHOOK_COMANDOS_DEOP"
  }
}

<html>
<body>
<!--StartFragment--><h2 style="font-weight: 500; font-size: 22.86px; line-height: 1.5; margin: 18.288px 0px 13.716px; color: rgb(248, 250, 255); font-family: DeepSeek-CJK-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Noto Sans&quot;, Ubuntu, Cantarell, &quot;Helvetica Neue&quot;, Oxygen, &quot;Open Sans&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(41, 42, 45); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">📌 Eventos Monitorados</h2>
Evento | Descrição | Exemplo de Saída
-- | -- | --
Mortes | Notifica quando jogadores morrem | "Jogador morreu para Creeper"
Entrada/Saída | Registra conexões e desconexões | "Notch entrou no servidor"
Chat | Encaminha mensagens do chat | "<Notch> Olá pessoal!"
Placas | Monitora conteúdo de placas | "Placa colocada por Notch: 'Loja aberta!'"
Status | Notifica ligar/desligar servidor | "Servidor ligado às 15:00"
Comandos | Registra comandos importantes | "Notch usou /ban Herobrine"

<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>

⚙️ Como Configurar
Crie webhooks no Discord:

Canal de administração → Configurações → Integrações → Webhooks

Copie a URL do webhook

Cole no arquivo de configuração

📝 Exemplo Completo
{
  "webhooks": {
    "death": "https://discord.com/api/webhooks/123456/abcdef",
    "join_leave": "https://discord.com/api/webhooks/789012/ghijkl",
    "chat": "https://discord.com/api/webhooks/345678/mnopqr",
    "sign": "https://discord.com/api/webhooks/901234/stuvwx",
    "server_status": "https://discord.com/api/webhooks/567890/yzabcd"
  },
  "commands": {
    "kick": "https://discord.com/api/webhooks/123456/efghij",
    "ban": "https://discord.com/api/webhooks/789012/klmnop"
  }
}

💡 Recursos Avançados
Monitoramento de Placas:

graph TD
    A[Jogador coloca placa] --> B[Sistema armazena conteúdo]
    B --> C[Verifica mudanças periódicas]
    C --> D[Envia atualizações para Discord]





❓ Perguntas Frequentes
Q: Como adicionar mais webhooks?
R: Basta adicionar novas entradas no arquivo JSON

Q: Posso customizar as mensagens?
R: Sim, edite o método sendToDiscord no código

Q: O sistema funciona com outros chats?
R: Atualmente só com o chat padrão do Minecraft