📋 Tabela de Comandos Organizada
🎮 Comandos para Jogadores
Ícone	Comando	Descrição	Exemplo	Detalhes Técnicos
📝	/register <senha>	Registra nova conta	/register S3nh@F0rt3!	- Mínimo 8 caracteres
- Criptografia SHA-256
- Registra IP e dispositivo
🔑	/login <senha>	Autentica no sistema	/login S3nh@F0rt3!	- Bloqueio após 3 falhas
- Timeout de 5 minutos
🔄	/changepassword <nova_senha>	Altera credenciais	/changepassword N0v@S3nh@2024	- Exige senha complexa
- Sincronização imediata
🛡️ Comandos de Administração
Ícone	Comando	Permissão	Descrição	Caso de Uso
👨💻	/changepasswordStaff <jogador> <senha>	OP+	Redefine senha de jogador	Recuperação de conta comprometida
⚠️	/unregister <jogador>	OP++	Remove registro permanentemente	Banimento definitivo
🚀	/forcelogin <jogador>	OP+	Bypass de autenticação	Emergências técnicas
📊 Ferramentas de Monitoramento
Ícone	Comando	Saída	Utilidade
🔍	/lastlogin <jogador>	Data/Hora/IP	Investigação de segurança
📈	/system recent	Últimos 10 acessos	Monitoramento de atividade
🔧	/system reload	Recarrega configurações	Atualizações sem downtime
