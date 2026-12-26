# Evidências sanitizadas

Registro documental dos resultados observados no laboratório em 25–26/12/2026 (datas locais variam conforme o fuso das VMs).

Os registros abaixo são **transcrições resumidas e sanitizadas** das saídas de terminal e capturas apresentadas durante o exercício. Não são os arquivos brutos exportados da VM, nem foram gerados por uma nova execução. Senhas, valores de cookies, endereços MAC, PIDs e outros identificadores desnecessários foram omitidos.

## E01 — Ambiente e reconhecimento

- Kali: 192.168.56.102/24; Metasploitable 2: 192.168.56.101/24.
- Conectividade inicial: 4 pacotes enviados e recebidos, 0% de perda; média de 2,497 ms.
- Nmap 7.991: host ativo; 23 portas TCP abertas e 977 fechadas entre as 1.000 verificadas; segunda varredura em 12,01 s.
- Medusa: versão 2.3; módulos FTP, web-form e smbnt presentes.
- DVWA 1.0.7 acessível pela rede de laboratório.

| Portas TCP | Serviço observado |
|---|---|
| 21, 2121 | FTP (vsftpd e ProFTPD) |
| 22, 23 | SSH e Telnet |
| 80, 8180 | HTTP |
| 139, 445 | Samba/SMB |
| 3306, 5432 | MySQL e PostgreSQL |
| Outras 11 portas | Serviços adicionais, não explorados neste exercício |

Observação: o Nmap detectou serviços e versões; isso não confirma, por si só, vulnerabilidades exploráveis.

## E02 — FTP

| Execução | Tentativas | Resultado confirmado |
|---|---:|---|
| 1 | 3 | Nenhuma credencial encontrada |
| 2 | 3 | 1 confirmação de autenticação |

O primeiro teste teve uma divergência de maiúsculas/minúsculas entre a senha da conta fictícia e a lista de testes. Corrigida a divergência, o Medusa registrou ACCOUNT FOUND e SUCCESS na terceira tentativa da segunda execução.

Trechos normalizados do log do servidor para a conta fictícia labftp:

| Hora exibida pelo servidor | Evento | Origem |
|---|---|---|
| 22:46:09 | FAIL LOGIN | 192.168.56.102 |
| 22:46:12 | FAIL LOGIN | 192.168.56.102 |
| 22:46:16 | FAIL LOGIN | 192.168.56.102 |
| 22:50:03 | FAIL LOGIN | 192.168.56.102 |
| 22:50:05 | FAIL LOGIN | 192.168.56.102 |
| 22:50:06 | OK LOGIN | 192.168.56.102 |

O servidor estava em fuso diferente do Kali. As horas da tabela foram preservadas como exibidas; não constituem uma linha do tempo sincronizada em UTC.

## E03 — DVWA

| Entrada de teste | Status HTTP | Redirecionamento |
|---|---:|---|
| Incorreta 1 | 302 | /dvwa/login.php |
| Incorreta 2 | 302 | /dvwa/login.php |
| Válida de laboratório | 302 | /dvwa/index.php |

O primeiro teste automatizado com Medusa web-form terminou na primeira tentativa com erro de processamento HTTP 302. O teste alternativo com curl permitiu observar os três redirecionamentos. O acesso ao DVWA também foi visualmente validado no navegador com a conta de laboratório.

Limitação: os redirecionamentos são indicadores de estado, não prova isolada de sessão autenticada; a validação pelo navegador complementa a observação. O identificador de sessão foi omitido.

## E04 — SMB

Samba identificado pelo cliente: 3.0.20-Debian. Grupo: WORKGROUP.

| Conta fictícia | Resultado observado |
|---|---|
| labftp | Listagem de compartilhamentos e diretório pessoal labftp |
| labsmb2 | Listagem de compartilhamentos e diretório pessoal labsmb2 |

Compartilhamentos observados: print$, tmp, opt, IPC$, ADMIN$ e o diretório pessoal correspondente a cada conta. O cliente informou reconexão SMB1 para listagem do grupo de trabalho. Isso não identifica necessariamente o dialeto da primeira sessão.

A comparação foi manual, por SMBClient. As saídas não incluem as senhas digitadas; portanto, não comprovam sozinhas se a mesma senha foi reutilizada nem uma campanha automatizada de password spraying. Não houve teste de leitura/escrita ou acesso a arquivos de terceiros.

## Proveniência dos registros

Os arquivos originais informados no terminal do Kali incluem initial-scan.nmap, initial-scan.xml, initial-scan.gnmap, network-config.txt, medusa-version.txt, medusa-modules.txt, lab-date.txt, ftp-test-02.txt, dvwa-medusa.txt, dvwa-curl-test.txt e smb-test-01/02.txt. Permanecem na VM do laboratório; não foram copiados para este repositório público. Capturas originais também não foram anexadas. Os resultados acima são derivados dos registros exibidos, sem inventar medições ausentes.
