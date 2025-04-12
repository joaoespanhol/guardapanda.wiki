# 🎮 Sistema de Autenticação GuardaPanda - Comandos Completos

## 📜 Tabela de Comandos Principais

| Ícone | Comando | Permissão | Descrição | Exemplo | Detalhes |
|-------|---------|-----------|-----------|---------|----------|
| <i class="fas fa-user-plus"></i>📝 | `/register <senha>` | Todos | Cria uma nova conta no sistema | `/register @Panda2024!` | • Senha mínima: 6 caracteres<br>• Criptografia SHA-256<br>• Registra IP automático |
| <i class="fas fa-key"></i>🔑 | `/login <senha>` | Todos | Acessa sua conta registrada | `/login @Panda2024!` | • 3 tentativas antes de kick<br>• Bloqueia comandos até autenticar |
| <i class="fas fa-sync-alt"></i>🔄 | `/changepassword <nova_senha>` | Autenticado | Altera sua senha atual | `/changepassword Novo@1234` | • Exige login prévio<br>• Atualiza todos os dispositivos |

## 🛡️ Comandos de Administração

| <i class="fas fa-user-shield"></i>👨‍💼 | `/changepasswordStaff <player> <senha>` | OP (Nível 2+) | Redefine senha de qualquer jogador | `/changepasswordStaff Notch Temp#123` | • Registra quem alterou<br>• Notifica o alvo |
| <i class="fas fa-user-times"></i>❌ | `/unregister <player>` | OP (Nível 3) | Remove registro permanentemente | `/unregister Herobrine` | • Exige confirmação<br>• Backup em logs |
| <i class="fas fa-bolt"></i>⚡ | `/forcelogin <player>` | OP (Nível 2) | Bypass do sistema de login | `/forcelogin Steve` | • Emergências apenas<br>• Registra em log |

## 📊 Comandos de Monitoramento

| <i class="fas fa-history"></i>⏱️ | `/lastlogin <player>` | OP (Nível 1) | Mostra histórico de acesso | `/lastlogin Alex` | • Data/Hora/IP<br>• Formato: `DD/MM HH:mm` |
| <i class="fas fa-clipboard-list"></i>📋 | `/system recent` | OP (Nível 2) | Lista últimos 10 logins | `/system recent` | • Ordenado por recência<br>• Mostra localização aproximada |
| <i class="fas fa-redo"></i>♻️ | `/system reload` | OP (Nível 3) | Recarrega configurações | `/system reload` | • Atualiza sem reiniciar<br>• Verifica erros |

## 🔄 Fluxo de Funcionamento

```mermaid
graph LR
    A[Novo Jogador] --> B{/register}
    B --> C[Armazena Hash SHA-256]
    C --> D[Limita Movimento]
    D --> E{/login}
    E --> F[Libera Acesso]
    G[Jogador Existente] --> H{/login}
    H --> F
    F --> I[Ativa Todas Funcionalidades]

💡 Recursos Avançados
<i class="fas fa-lock"></i> Proteção Contra Bruteforce

Bloqueio temporário após 5 tentativas falhas

Registro de tentativas suspeitas

<i class="fas fa-map-marker-alt"></i> Geolocalização

Registro aproximado por IP

Alertas para logins suspeitos (país diferente)

<i class="fas fa-archive"></i> Backup Automático

Cópia diária dos registros

Formato JSON para fácil recuperação

📌 Exemplo de Uso Completo
markdown
Copy
1. Primeiro Acesso:
   /register Su@Senha123
   > ✅ Registro completo! Agora faça login.

2. Login Diário:
   /login Su@Senha123
   > ✅ Autenticado com sucesso! Bem-vindo.

3. Alteração Segura:
   /changepassword N0v@Senha456
   > ✅ Senha atualizada. Anote em local seguro!

4. Administração:
   /changepasswordStaff Novato SenhaTemporaria
   > 🛡️ [STAFF] Senha de Novato alterada por Admin
<center>
⚠️ Importante: Todos os comandos registram logs com:

<i class="fas fa-user"></i> Executor

<i class="fas fa-clock"></i> Timestamp

<i class="fas fa-globe"></i> Localização

<i class="fas fa-desktop"></i> Client ID

</center> ```
Como Usar Esta Tabela:
Para Jogadores: Ensine os 3 comandos básicos (register/login/changepassword)

Para Staff: Adicione à wiki interna com os comandos OP

Para Desenvolvedores: Use os detalhes técnicos para integrações