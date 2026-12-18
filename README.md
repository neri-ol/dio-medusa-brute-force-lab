# Projeto Prático: Simulação de Força Bruta com Medusa (Ambiente Isolado)

---

## 1. Objetivo
Implementar e documentar um laboratório controlado para simular cenários de ataque de força bruta e *password spraying* utilizando **Kali Linux** e a ferramenta **Medusa** contra alvos intencionalmente vulneráveis (**Metasploitable 2** e **DVWA**), além de analisar os logs e propor medidas de mitigação.

---

## 2. Arquitetura do Ambiente
* **Hypervisor:** Oracle VM VirtualBox
* **Rede:** Adaptador **Host-Only** (isolado da internet e da rede doméstica)
* **Máquina Atacante / Testadora:** Kali Linux (`IP: [ex: 192.168.56.101]`)
* **Máquina Alvo:** Metasploitable 2 / DVWA (`IP: [ex: 192.168.56.102]`)

### Validação de conectividade
Antes dos testes, a comunicação entre as VMs foi verificada:
```bash
# No Kali Linux
ip a
ping -c 4 [IP_DO_ALVO]
```

---

## 3. Cenários de Teste

### 3.1. Força Bruta em FTP (Porta 21)
Teste de múltiplas combinações de usuário e senha contra o serviço FTP utilizando wordlists simples:

```bash
medusa -h [IP_DO_ALVO] -U wordlists/usuarios.txt -P wordlists/senhas.txt -M ftp -t 4
```
* `-h`: endereço IP do alvo.
* `-U` / `-P`: caminhos das wordlists de usuários e senhas.
* `-M ftp`: módulo do protocolo FTP.
* `-t 4`: número de threads em paralelo.

**Resultado esperado / validação:**
Identificação de credenciais válidas retornadas pelo Medusa (`SUCCESS`), confirmada posteriormente via cliente FTP (`ftp [IP_DO_ALVO]`).

---

### 3.2. Automação em Formulário Web (DVWA)
Simulação de tentativas automatizadas contra o módulo *Brute Force* do DVWA (nível *Low*), utilizando o módulo `web-form`:

```bash
medusa -h [IP_DO_ALVO] -U wordlists/usuarios.txt -P wordlists/senhas.txt -M web-form -m FORM:"/dvwa/vulnerabilities/brute/index.php^POST^username=^USER^&password=^PASS^&Login=Login" -m DENY-SIGNAL:"Username and/or password incorrect."
```
*(Nota: ajuste o caminho do formulário, parâmetros e cookie/sessão conforme o ambiente e o nível de segurança configurado no DVWA.)*

**Observação técnica:**
Diferente do FTP, aplicações web exigem a análise da resposta HTTP (mensagem de erro, código de status ou redirecionamento) e frequentemente implementam mecanismos adicionais como tokens CSRF e controle de sessão.

---

### 3.3. Password Spraying em SMB (Porta 445)
Diferente da força bruta tradicional (várias senhas para um único usuário), o *password spraying* testa poucas senhas comuns contra uma lista de vários usuários, reduzindo o risco de bloqueio imediato de contas.

```bash
medusa -h [IP_DO_ALVO] -U wordlists/usuarios.txt -p msfadmin -M smbnt -t 4
```
* `-p`: testa uma única senha comum contra toda a lista de usuários (`-U`).
* `-M smbnt`: módulo SMB.

**Resultado esperado / validação:**
Verificação de usuários com senhas padrão/fracas em compartilhamentos SMB, confirmada com enumeração de compartilhamentos (ex.: `smbclient -L //[IP_DO_ALVO] -U msfadmin`).

---

## 4. Medidas de Prevenção e Mitigação

| Cenário | Principais Recomendações |
| :--- | :--- |
| **Geral (Autenticação)** | Política de senhas fortes e únicas, uso de **MFA** (autenticação multifator) e proibição de credenciais padrão. |
| **FTP** | Desativar FTP em texto claro quando possível e migrar para **SFTP** ou **FTPS**; limitar tentativas por IP (ex.: **Fail2Ban**). |
| **Aplicações Web (DVWA)** | Implementar *rate limiting*, CAPTCHA após falhas consecutivas, bloqueio temporário (*account lockout*), tokens anti-CSRF e WAF. |
| **SMB** | Desativar versões legadas (SMBv1), restringir acesso à porta 445 via firewall, auditar contas de serviço e monitorar logs de autenticação. |
| **Monitoramento** | Centralizar logs (`/var/log/auth.log`, logs de FTP/SMB/Web) em SIEM ou IDS/IPS para alertar picos de falhas de login. |

---

## 5. Conclusão
O laboratório demonstrou na prática como credenciais fracas e serviços sem limitação de tentativas facilitam o comprometimento inicial de um sistema. Ao mesmo tempo, evidenciou a importância de camadas defensivas como *rate limiting*, monitoramento de logs, senhas robustas e desativação de protocolos legados.
