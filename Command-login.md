# 🔐 Sistema de Autenticação GuardaPanda

> Sistema avançado de autenticação para servidores Minecraft com recursos de segurança e administração

## 📋 Comandos Disponíveis

### 🎯 Comandos Básicos (Jogadores)

| Comando               | Descrição                          | Exemplo                     | Detalhes                                                                 |
|-----------------------|------------------------------------|-----------------------------|--------------------------------------------------------------------------|
| `/register <senha>`   | Registra uma nova conta            | `/register S3nh@_F0rt3!`    | • Mínimo 8 caracteres<br>• Criptografia SHA-256<br>• Registra IP e dispositivo |
| `/login <senha>`      | Autentica no sistema              | `/login S3nh@_F0rt3!`       | • Bloqueio após 3 falhas<br>• Timeout de 5 minutos                       |
| `/changepassword <nova>` | Altera sua senha               | `/changepassword N0v@2024!` | • Exige confirmação da senha atual<br>• Notificação por e-mail (opcional) |

### 🛡️ Comandos de Administração

| Comando                           | Permissão | Descrição                          | Caso de Uso Típico                  |
|-----------------------------------|-----------|------------------------------------|--------------------------------------|
| `/changepasswordStaff <jogador> <senha>` | OP+  | Redefine senha de outro jogador    | Recuperação de conta comprometida    |
| `/unregister <jogador>`           | OP++      | Remove registro permanentemente    | Banimento de jogadores               |
| `/forcelogin <jogador>`           | OP+       | Ignora sistema de autenticação     | Resolução de problemas técnicos      |

### 📊 Ferramentas de Monitoramento

| Comando               | Saída Esperada                  | Utilidade Principal               |
|-----------------------|---------------------------------|-----------------------------------|
| `/lastlogin <jogador>` | `Alex - 15/03 14:30 (BR)`      | Verificar acesso suspeito         |
| `/system recent`      | Lista dos últimos 10 logins     | Monitoramento geral               |
| `/system reload`      | `✅ Configurações recarregadas` | Aplicar mudanças sem reiniciar    |

⚙️ Configuração
Edite config/guardapanda/system.yml:
security:
  min_password_length: 8
  max_attempts: 3
  block_time: 300 # segundos

messages:
  welcome: "Bem-vindo, {player}!"
  register_success: "✅ Conta criada com sucesso"

❓ FAQ
Q: Como resetar uma conta?
A: Use /unregister <jogador> seguido de novo registro

## 🔄 Fluxo de Autenticação

```mermaid
graph TD
    A[Jogador Entra] --> B{Registrado?}
    B -->|Não| C[Exige /register]
    B -->|Sim| D[Exige /login]
    C --> E[Valida Credenciais]
    D --> E
    E -->|Sucesso| F[Acesso Completo]
    E -->|Falha| G[Restrições Aplicadas]

