# 🔐 Sistema de Autenticação GuardaPanda

![Banner](https://i.imgur.com/JQ7w3Rn.png) *(Espaço para banner personalizado)*

## 🛠️ Instalação
1. 📁 Coloque o arquivo `.jar` do mod na pasta `mods` do seu servidor
2. 🔄 Reinicie o servidor para carregar o sistema

## ⚙️ Configuração
Edite o arquivo `config/guardapanda/systemLogin.json`:

```json
{
  "💬 loginMessage": "§aBem-vindo! Use /login <senha>",
  "📝 registerMessage": "§aRegistre-se com /register <senha>",
  "✅ enableJoinMessage": true,
  "👋 joinMessage": "§aBem-vindo, %s!",
  "🚪 leaveMessage": "§c%s saiu do servidor"
}

<html>
<body>
<!--StartFragment--><h2 style="font-weight: 500; font-size: 22.86px; line-height: 1.5; margin: 18.288px 0px 13.716px; color: rgb(248, 250, 255); font-family: DeepSeek-CJK-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Noto Sans&quot;, Ubuntu, Cantarell, &quot;Helvetica Neue&quot;, Oxygen, &quot;Open Sans&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(41, 42, 45); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">🎮 Comandos para Jogadores</h2>
Ícone | Comando | Descrição | Exemplo
-- | -- | -- | --
📝 | /register <senha> | Cria nova conta | /register senha123
🔑 | /login <senha> | Autentica no servidor | /login senha123
🔄 | /changepassword <nova> | Altera sua senha | /changepassword nova456

<h2 style="font-weight: 500; font-size: 22.86px; line-height: 1.5; margin: 18.288px 0px 13.716px; color: rgb(248, 250, 255); font-family: DeepSeek-CJK-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Noto Sans&quot;, Ubuntu, Cantarell, &quot;Helvetica Neue&quot;, Oxygen, &quot;Open Sans&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(41, 42, 45); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">🔒 Recursos de Segurança</h2><ul style="margin: 13.716px 0px; padding-left: 27.432px; color: rgb(248, 250, 255); font-family: DeepSeek-CJK-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Noto Sans&quot;, Ubuntu, Cantarell, &quot;Helvetica Neue&quot;, Oxygen, &quot;Open Sans&quot;, sans-serif; font-size: 16.002px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(41, 42, 45); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><li><p style="margin-top: 0px; margin-right: 0px; margin-bottom: 0px !important; margin-left: 0px; font-size: 16.002px; line-height: 28.575px;">🔐<span> </span><strong>Criptografia SHA-256</strong><span> </span>para senhas</p></li><li style="margin-top: 4px;"><p style="margin: 0px 0px 4px; font-size: 16.002px; line-height: 28.575px;">🚫<span> </span><strong>Restrições para não autenticados</strong>:</p><ul style="margin: 4px 0px 0px; padding-left: 27.432px;"><li><p style="margin-top: 0px; margin-right: 0px; margin-bottom: 0px !important; margin-left: 0px; font-size: 16.002px; line-height: 28.575px;">🚷 Não pode mover</p></li><li style="margin-top: 4px;"><p style="margin-top: 0px; margin-right: 0px; margin-bottom: 0px !important; margin-left: 0px; font-size: 16.002px; line-height: 28.575px;">🔇 Não falar no chat</p></li><li style="margin-top: 4px;"><p style="margin-top: 0px; margin-right: 0px; margin-bottom: 0px !important; margin-left: 0px; font-size: 16.002px; line-height: 28.575px;">⛔ Não usar comandos (exceto login/register)</p></li><li style="margin-top: 4px;"><p style="margin-top: 0px; margin-right: 0px; margin-bottom: 0px !important; margin-left: 0px; font-size: 16.002px; line-height: 28.575px;">🛡️ Invulnerável a danos</p></li><li style="margin-top: 4px;"><p style="margin-top: 0px; margin-right: 0px; margin-bottom: 0px !important; margin-left: 0px; font-size: 16.002px; line-height: 28.575px;">✋ Sem interação com itens</p></li></ul></li></ul><h2 style="font-weight: 500; font-size: 22.86px; line-height: 1.5; margin: 18.288px 0px 13.716px; color: rgb(248, 250, 255); font-family: DeepSeek-CJK-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Noto Sans&quot;, Ubuntu, Cantarell, &quot;Helvetica Neue&quot;, Oxygen, &quot;Open Sans&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(41, 42, 45); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">📊 Fluxo do Sistema</h2><!--EndFragment-->
</body>
</html>
graph TD
    A[Jogador entra] --> B{Registrado?}
    B -->|Sim| C[/login <senha/]
    B -->|Não| D[/register <senha/]
    C --> E[Libera acesso completo]
    D --> E
❓ FAQ
❓ Como resetar a senha de um jogador?
✅ Use /changepasswordStaff <jogador> <nova_senha>

❓ Onde vejo os jogadores registrados?
✅ Verifique config/guardapanda/registered-players.json

❓ Como desativar as mensagens de entrada/saída?
✅ Altere enableJoinMessage e enableLeaveMessage para false no config