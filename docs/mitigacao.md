# Análise defensiva e recomendações

## Escopo

Recomendações para ambientes reais, derivadas de observações de um laboratório deliberadamente vulnerável. Não representam controles já implantados ou validados neste exercício.

| Risco observado | Recomendação | Forma de validar |
|---|---|---|
| FTP aceita senhas previsíveis | Substituir por SFTP; restringir origens; exigir credenciais únicas | Serviço FTP indisponível quando desnecessário; teste de autenticação autorizada |
| DVWA aceita credencial de demonstração | Remover credenciais padrão; usar MFA quando aplicável, limitação de tentativas e TLS | Contas padrão removidas; política de autenticação e logs revisados |
| Compartilhamentos SMB e software legado | Atualizar Samba; desabilitar SMB1; restringir protocolos e permissões | Conferir versões, ACLs e configuração de protocolo |
| Possível reutilização de senhas | Senhas únicas e fortes, MFA quando disponível, auditoria de identidade | Revisão de políticas e testes controlados com contas fictícias |
| Diferença de fuso entre VMs | Sincronizar relógios e normalizar timestamps em UTC | Correlacionar eventos em uma linha do tempo única |

## Fluxo de investigação SOC

1. Identificar origem, destino, serviço e conta associada aos eventos.
2. Correlacionar tentativas rejeitadas com autenticações posteriores bem-sucedidas.
3. Validar se a atividade é autorizada e avaliar o risco.
4. Em evento real confirmado, conter a origem, revisar a conta, preservar evidências e redefinir credenciais conforme a política de resposta a incidentes.
5. Registrar lições aprendidas e monitorar reincidências.

Apenas a correlação dos logs FTP foi demonstrada neste laboratório; não foram testadas regras SIEM, alertas automáticos, bloqueios ou eficácia das mitigações.

## Referências

- [MITRE ATT&CK — Brute Force (T1110)](https://attack.mitre.org/techniques/T1110/)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [Samba Documentation](https://www.samba.org/samba/docs/)
