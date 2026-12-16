# Data Engineering Portfolio

Três projetos em Python de automação de bancos de dados e análise de dados. Cada um é independente,
com o próprio README, dependências, `.env.example` e testes.

| Projeto | O que faz |
|---|---|
| [procurement-risk-analytics](procurement-risk-analytics/) | Auditoria contínua de compras: 8 regras em SQL, grafo de vínculos entre fornecedores e modelo de risco com validação temporal |
| [postgres-backup-restore](postgres-backup-restore/) | Baixa backups via SFTP com retomada, extrai e restaura no PostgreSQL em paralelo, com modo agendado e alertas no Teams |
| [oracle-datapump-automation](oracle-datapump-automation/) | Importações idempotentes com Oracle Data Pump (`impdp`): transferência FTP/SFTP, análise de erros `ORA-`, retenção e alertas no Teams |

## Como rodar

Entre na pasta do projeto e siga o README dele. Os comandos partem de dentro da pasta.

## Licença

[MIT](LICENSE)
