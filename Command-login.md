# 🔐 Sistema de Autenticação GuardaPanda

<html>
<body>
<!--StartFragment--><h3 style="font-weight: 500; font-size: 18.288px; line-height: 1.5; margin: 18.288px 0px 13.716px; color: rgb(248, 250, 255); font-family: DeepSeek-CJK-patch, Inter, system-ui, -apple-system, BlinkMacSystemFont, &quot;Segoe UI&quot;, Roboto, &quot;Noto Sans&quot;, Ubuntu, Cantarell, &quot;Helvetica Neue&quot;, Oxygen, &quot;Open Sans&quot;, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; white-space: normal; background-color: rgb(41, 42, 45); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">📋 Tabela de Comandos do Sistema de Login</h3>
Ícone | Comando | Permissão | Descrição | Exemplo
-- | -- | -- | -- | --
📝 | /register <senha> | Todos | Registra uma nova conta no servidor | /register panda123
🔑 | /login <senha> | Todos | Autentica o jogador no servidor | /login panda123
🔄 | /changepassword <nova_senha> | Todos | Altera a senha da sua própria conta | /changepassword panda456
👨‍💼 | /changepasswordStaff <jogador> <nova_senha> | OP | Altera a senha de outro jogador (staff) | /changepasswordStaff Notch segur@123
❌ | /unregister <jogador> | OP | Remove o registro de um jogador | /unregister Herobrine
⚡ | /forcelogin <jogador> | OP | Força o login de um jogador | /forcelogin Steve
⏱️ | /lastlogin <jogador> | OP | Mostra data do último login do jogador | /lastlogin Alex
📊 | /system recent | OP | Lista os últimos logins no servidor | /system recent
🔄 | /system reload | OP | Recarrega as configurações do sistema | /system reload

<!--EndFragment-->
</body>
</html>


❓ FAQ
❓ Como resetar a senha de um jogador?
✅ Use /changepasswordStaff <jogador> <nova_senha>

❓ Onde vejo os jogadores registrados?
✅ Verifique config/guardapanda/registered-players.json

❓ Como desativar as mensagens de entrada/saída?
✅ Altere enableJoinMessage e enableLeaveMessage para false no config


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

