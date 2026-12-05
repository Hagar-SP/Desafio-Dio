# Projeto de Segurança da Informação — Pentest em Laboratório (Kali Linux × Metasploitable 2)

## 1. Objetivo
Montar um ambiente de laboratório isolado para praticar as fases de um teste de intrusão (pentest) contra um alvo deliberadamente vulnerável, documentando reconhecimento, enumeração, exploração e pós-exploração. Todo o trabalho é **autorizado** e realizado em máquinas virtuais próprias, sem qualquer acesso a sistemas de terceiros.

## 2. Escopo
- **Em escopo:** a VM Metasploitable 2 (alvo) e a VM Kali Linux (atacante), na mesma rede virtual isolada.
- **Fora de escopo:** qualquer host, serviço ou rede externos ao laboratório; a máquina hospedeira (host); a internet.
- **Regra de ouro:** nada sai da rede virtual. As wordlists e técnicas deste projeto só devem ser usadas contra o alvo do laboratório.

## 3. Ambiente e topologia
| Item | Detalhe |
|------|---------|
| Hypervisor | VirtualBox / VMware (host-only ou rede interna) |
| VM 1 — Atacante | Kali Linux (ferramentas de pentest) |
| VM 2 — Alvo | Metasploitable 2 (Ubuntu 8.04 vulnerável, por Rapid7) |
| Rede | Adaptador **Host-Only** ou **Internal Network** — sem bridge/NAT para a internet |
| Faixa de IP sugerida | 192.168.56.0/24 (padrão host-only do VirtualBox) |

> **Importante:** configure a rede como *host-only* ou *internal* **antes** de ligar o Metasploitable 2. Ele roda serviços intencionalmente inseguros e não deve ficar exposto à rede real.

## 4. Ferramentas utilizadas
| Fase | Ferramenta | Uso |
|------|-----------|-----|
| Descoberta | `netdiscover`, `arp-scan` | Localizar o IP do alvo na rede |
| Varredura | `nmap` | Portas abertas, serviços, versões, scripts NSE |
| Enumeração web | `nikto`, `dirb`/`gobuster` | Falhas e diretórios em serviços HTTP |
| Enumeração SMB | `enum4linux`, `smbclient` | Compartilhamentos e usuários Samba |
| Exploração | `metasploit` (`msfconsole`), `searchsploit` | Exploração de serviços vulneráveis |
| Força bruta | `medusa` | Testar credenciais em SSH, FTP, Telnet, MySQL etc. |
| Quebra de hash | `john` (John the Ripper), `hashcat` | Quebrar hashes de `/etc/shadow` após acesso |
| Wordlists | `users.txt`, `pass.txt` | Listas deste projeto para ataques de credencial |

## 5. Arquivos relevantes
| Arquivo | Descrição |
|---------|-----------|
| `README.md` | Este documento: escopo, ambiente, metodologia e notas. |
| `users.txt` | Nomes de usuário típicos de uma instalação Metasploitable 2 + contas genéricas comuns. |
| `pass.txt` | Senhas mais frequentes segundo vazamentos/pesquisas públicas + credenciais padrão do alvo. |

### Exemplos de uso das wordlists (Medusa)
Sintaxe geral do Medusa: `-h` host alvo, `-U` arquivo de usuários, `-P` arquivo de senhas, `-M` módulo do serviço.
```bash
# Força bruta de SSH no alvo (ex.: 192.168.56.101)
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M ssh

# Força bruta de FTP
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M ftp

# Força bruta de Telnet
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M telnet

# Flags úteis:
#   -t 4   -> 4 tentativas em paralelo (acelera o ataque)
#   -f     -> para no primeiro par válido encontrado no host
#   -O medusa_resultados.log  -> salva a saída em arquivo
medusa -h 192.168.56.101 -U usuarios_comuns.txt -P senhas_comuns.txt -M ssh -t 4 -f -O medusa_resultados.log

# Listar os módulos disponíveis no Medusa
medusa -d

# Quebra de hashes após obter /etc/shadow
john --wordlist=pass.txt shadow.txt
```

## 6. Metodologia (fases do pentest)
1. **Reconhecimento / descoberta** — identificar o IP do alvo na rede isolada.
2. **Varredura** — `nmap -sV -sC -p- <alvo>` para mapear portas e versões.
3. **Enumeração** — aprofundar nos serviços encontrados (FTP vsftpd, SSH, Telnet, SMB/Samba, HTTP, MySQL, PostgreSQL, etc.).
4. **Exploração** — usar Metasploit/exploits conhecidos ou força bruta de credenciais com as wordlists.
5. **Pós-exploração** — escalonamento de privilégios, coleta de `/etc/passwd` e `/etc/shadow`, quebra de hashes.
6. **Documentação** — registrar comandos, evidências (prints) e resultados.

## 7. Notas e credenciais padrão conhecidas
O Metasploitable 2 possui contas padrão amplamente documentadas, úteis como ponto de partida:
- `msfadmin` / `msfadmin` (conta administrativa principal, com `sudo`)
- `user` / `user`
- `postgres` / `postgres`
- `klog`, `service`, `sys` — contas de serviço presentes no sistema

Serviços notoriamente vulneráveis no alvo: **vsftpd 2.3.4** (backdoor), **UnrealIRCd**, **distccd**, **Samba**, **Tomcat**, **PostgreSQL/MySQL** com credenciais fracas, e aplicações web (DVWA, Mutillidae, phpMyAdmin).

## 8. Aviso legal e ético
Este material é estritamente educacional e deve ser executado **somente** no ambiente de laboratório isolado descrito acima, em VMs de minha propriedade. Realizar varredura, força bruta ou exploração contra sistemas sem autorização explícita é ilegal. As wordlists servem para demonstrar o impacto de credenciais fracas e reforçar a importância de senhas fortes e autenticação robusta.

---
*Autor: Jaques Lopes Schroeder — Data: 2026 Dec 05
