# Password Security Lab

Laboratório prático de segurança de credenciais com Kali Linux, Medusa, Metasploitable 2 e DVWA, desenvolvido para o desafio de cibersegurança da DIO.

> **Projeto educacional — ambiente próprio e isolado.** Os testes ocorreram exclusivamente em VMs locais conectadas por uma rede Host-only. Nenhum serviço de terceiros foi utilizado como alvo.

**Autor:** José Airton de Carvalho Neto  
**Data:** 25–26 de dezembro de 2026  
**Desafio:** Criando um ataque Brute Force de senhas com Medusa e Kali Linux.

## Objetivos

- Configurar um laboratório isolado e validar a conectividade entre duas máquinas virtuais.
- Reconhecer serviços de rede e compreender a exposição de autenticação FTP, Web e SMB.
- Realizar verificações controladas com credenciais fictícias e comparar resultados.
- Identificar limitações de ferramentas e adaptar a metodologia sem inventar resultados.
- Correlacionar eventos de autenticação e propor medidas defensivas.

## Arquitetura

```mermaid
flowchart LR
    subgraph HOST["Windows 11 — Oracle VirtualBox"]
        subgraph LAN["Rede Host-only: 192.168.56.0/24"]
            K["Kali Linux 2026.4<br/>192.168.56.102"]
            M["Metasploitable 2<br/>192.168.56.101"]
            K -->|"FTP / HTTP / SMB"| M
        end
    end
    M --> LOG["Logs locais de autenticação"]
    K --> E["Evidências de testes"]
```

| Componente | Configuração observada |
|---|---|
| Hipervisor | Oracle VirtualBox, Windows 11 |
| Estação de auditoria | Kali Linux 2026.4 |
| Servidor de treinamento | Metasploitable 2, BIOS Legacy, VMDK |
| Rede | Host-only, 192.168.56.0/24 |
| Aplicação web | DVWA 1.0.7 |
| Ferramentas empregadas | Nmap 7.991, Medusa 2.3, curl, SMBClient |

Durante a implantação, houve uma tentativa inicial com firmware UEFI incompatível com o disco legado. A inicialização foi corrigida com BIOS Legacy. A rede Kali foi alterada de NAT para Host-only antes das varreduras do projeto.

## Metodologia

1. Preparação das VMs e conferência do escopo de rede.
2. Teste de conectividade e identificação de serviços.
3. Criação de contas e entradas de teste fictícias.
4. Auditoria de autenticação por serviço, com número limitado de tentativas.
5. Análise das respostas e, no FTP, correlação com os registros do servidor.
6. Redação de recomendações e sanitização da documentação pública.

A descoberta e a identificação de versões foram realizadas com Nmap. O uso da opção de desabilitar resolução DNS contornou uma falha do resolvedor observada no Nmap 7.991. As 1.000 portas TCP padrão foram verificadas: **23 abertas, 977 fechadas**. As portas 21, 80, 139 e 445 foram selecionadas pelo escopo do desafio.

## Resultados

| Cenário | Ferramentas | Resultado |
|---|---|---|
| FTP | Medusa | Duas execuções de três tentativas; uma autenticação confirmada na segunda execução; evidências no servidor |
| DVWA | Medusa e curl | Medusa não processou o HTTP 302; curl diferenciou duas rejeições de uma provável aceitação, com acesso validado no navegador |
| SMB | SMBClient | Listagem de compartilhamentos para duas contas fictícias; diretórios pessoais específicos observados |

### 01 — FTP: auditoria e correlação de logs

A primeira execução não encontrou credenciais válidas porque a senha de laboratório e a entrada da lista diferiam em uma letra maiúscula/minúscula. Após corrigir a lista, a segunda execução registrou sucesso na terceira tentativa. O log do servidor apresentou cinco falhas seguidas de uma autenticação bem-sucedida na janela dos dois testes.

**Aprendizado:** senhas previsíveis e autenticação exposta representam riscos; correlacionar a origem das tentativas com o resultado observado pelo servidor fornece evidência mais forte que a saída de uma ferramenta isolada.

### 02 — Web: DVWA e limitação do Medusa

O formulário de login identificava usuário e senha por POST. A versão de Medusa utilizada interrompeu a execução diante do redirecionamento HTTP 302. Como o desafio admite ferramentas alternativas, foi adotado curl para observar, em três tentativas controladas, o destino do redirecionamento.

As duas entradas inválidas retornaram ao formulário; a entrada válida direcionou a página inicial. O acesso ao DVWA foi também observado no navegador.

**Aprendizado:** o código de status, sozinho, não comprova sucesso de autenticação. É necessário interpretar a resposta e validar o acesso por um meio independente.

### 03 — SMB: enumeração e verificação de autenticação

O servidor Samba apresentou compartilhamentos por SMBClient. Foram cadastradas duas contas fictícias de laboratório, e os resultados exibiram os diretórios pessoais correspondentes. Também houve reconexão SMB1 durante a listagem de grupo de trabalho.

**Limitação:** foi uma verificação manual; não há evidência registrada de uma campanha automatizada nem confirmação independente de que a mesma senha foi utilizada nas duas contas. O password spraying é abordado conceitualmente como a tentativa de uma senha candidata contra várias contas. A atividade realizada não comprova uma campanha de spraying.

## Perspectiva SOC / MITRE ATT&CK

| Técnica | Identificador | Relação com o estudo |
|---|---|---|
| Brute Force | T1110 | Contexto de auditoria de autenticação |
| Password Guessing | T1110.001 | Simulações FTP e Web com pequenas listas de teste |
| Password Spraying | T1110.003 | Conceito discutido no cenário SMB, não confirmado como campanha automatizada |

Os resultados não demonstram exploração de uma CVE específica nem comprometimento de sistemas reais. A investigação defensiva correlacionou falhas e sucesso FTP, preservando a diferença de fuso dos registros.

## Evidências e mitigação

- [Evidências sanitizadas e proveniência](evidence/README.md)
- [Recomendações e fluxo de investigação SOC](docs/mitigacao.md)

A documentação pública contém transcrições resumidas dos resultados observados. Os arquivos brutos e capturas permanecem na VM ou no histórico de trabalho; não foram transferidos para o GitHub. Foram omitidas credenciais, cookies de sessão, endereços MAC e identificadores desnecessários. O arquivo .gitignore evita a inclusão acidental de vários formatos de evidência bruta e listas privadas de senhas.

## Conclusão

O laboratório demonstrou o ciclo de preparação de infraestrutura, reconhecimento, testes controlados, troubleshooting e análise de logs. O estudo permitiu compreender que políticas de senha, atualização de protocolos, monitoramento e configuração segura de serviços devem atuar em conjunto. As mitigações propostas são recomendações, ainda não validadas em um teste de hardening.

## Referências

- [Desafio DIO — material de aula](https://hermes.dio.me/files/assets/2dd3d3ad-b7e5-4325-8d1d-ddd8e7205fea.pdf)
- [Kali Linux](https://www.kali.org/)
- [Kali — Medusa](https://www.kali.org/tools/medusa/)
- [Metasploitable 2](https://sourceforge.net/projects/metasploitable/)
- [DVWA](https://github.com/digininja/DVWA)
- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [MITRE ATT&CK](https://attack.mitre.org/techniques/T1110/)
