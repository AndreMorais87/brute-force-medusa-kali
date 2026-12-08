# Ataques de Força Bruta com Kali Linux e Medusa

Projeto prático desenvolvido para o desafio da DIO **"Criando um Ataque Brute Force de senhas com Medusa e Kali Linux"**.

O objetivo é simular, em **ambiente de laboratório controlado e isolado**, cenários de ataque de força bruta contra os serviços FTP, Web (DVWA) e SMB, documentar os testes realizados e propor medidas de prevenção.

> ⚠️ **Aviso ético e legal**
>
> Todos os testes descritos neste repositório foram planejados exclusivamente para um laboratório próprio, com máquinas virtuais isoladas em rede host-only. Nenhuma técnica aqui deve ser aplicada contra sistemas de terceiros, sistemas em produção ou qualquer ambiente sem autorização expressa e por escrito. Testar credenciais sem autorização pode ser crime.

---

## Objetivos de aprendizagem

- Compreender como funcionam ataques de força bruta em diferentes serviços (FTP, Web e SMB);
- Utilizar o Kali Linux e a ferramenta Medusa para auditoria de segurança em ambiente controlado;
- Entender a diferença entre força bruta clássica e *password spraying*;
- Documentar um processo técnico de forma clara e estruturada;
- Reconhecer vulnerabilidades comuns de autenticação e propor medidas de mitigação;
- Utilizar o GitHub como portfólio técnico.

---

## Ambiente de laboratório

| Máquina | Sistema | Função | Rede |
|---|---|---|---|
| VM 1 | Kali Linux | Máquina atacante / auditoria | Host-Only |
| VM 2 | Metasploitable 2 | Máquina alvo vulnerável (FTP, DVWA e SMB) | Host-Only |

- **Virtualizador:** VirtualBox
- **Rede:** adaptador **Host-Only** nas duas VMs, sem exposição para a rede doméstica ou para a internet
- **IPs de exemplo usados neste documento:**
  - Kali Linux: `192.168.56.102`
  - Metasploitable 2: `192.168.56.101`

> Os IPs podem variar conforme a configuração do VirtualBox. Confirme o IP do Kali com `ip a` e o do Metasploitable 2 com `ifconfig`, e substitua nos comandos abaixo.

### Ferramentas utilizadas

- [Kali Linux](https://www.kali.org/)
- [Medusa](https://foofus.net/goons/jmk/medusa/medusa.html) — ferramenta de força bruta paralela para serviços de rede
- [Nmap](https://nmap.org/) — reconhecimento de portas e serviços
- [DVWA — Damn Vulnerable Web Application](https://github.com/digininja/DVWA)
- `enum4linux` e `smbclient` — enumeração SMB

---

## Estrutura do repositório

```text
brute-force-medusa-kali/
├── README.md
└── wordlists/
    ├── users.txt
    └── passwords.txt
```

---

## Wordlists

Foram criadas wordlists simples e pequenas, propositalmente, apenas para demonstrar o funcionamento da ferramenta no laboratório.

[`wordlists/users.txt`](wordlists/users.txt):

```text
admin
msfadmin
user
root
```

[`wordlists/passwords.txt`](wordlists/passwords.txt):

```text
password
msfadmin
123456
admin
user
```

Em um cenário real de auditoria autorizada, wordlists maiores (como a `rockyou.txt`, presente no Kali em `/usr/share/wordlists/`) são utilizadas. O tamanho da wordlist impacta diretamente o tempo do ataque — e é exatamente por isso que senhas longas, únicas e fora de dicionários são uma defesa eficaz.

---

## Reconhecimento

Antes dos ataques, foi feito o reconhecimento dos serviços expostos pelo alvo:

```bash
nmap -sV -p 21,80,139,445 192.168.56.101
```

| Porta | Serviço | Uso no desafio |
|---|---|---|
| 21/TCP | FTP | Cenário 1 — força bruta FTP |
| 80/TCP | HTTP (DVWA) | Cenário 2 — força bruta em formulário web |
| 139/445/TCP | SMB | Cenário 3 — enumeração e password spraying |


---

## Cenário 1 — Força bruta em FTP

O FTP é um protocolo antigo que transmite usuário e senha **em texto claro** e, na configuração do Metasploitable 2, não possui limite de tentativas de login. Isso o torna um alvo clássico para força bruta.

```bash
medusa -h 192.168.56.101 -U wordlists/users.txt -P wordlists/passwords.txt -M ftp -t 4 -f
```

Parâmetros utilizados:

| Parâmetro | Significado |
|---|---|
| `-h` | Host alvo |
| `-U` | Arquivo com a lista de usuários |
| `-P` | Arquivo com a lista de senhas |
| `-M ftp` | Módulo do Medusa para o protocolo FTP |
| `-t 4` | Número de threads simultâneas |
| `-f` | Parar na primeira credencial válida encontrada |


### Validação do acesso

Com a credencial encontrada, o acesso foi validado manualmente:

```bash
ftp 192.168.56.101
```

> **Resultado obtido:** o Medusa encontrou a credencial válida **`msfadmin` / `msfadmin`**. O login foi validado manualmente com o comando `ftp 192.168.56.101`, confirmando o acesso ao serviço. Isso demonstra na prática o risco de manter credenciais padrão/fracas em um serviço sem limite de tentativas de autenticação.

---

## Cenário 2 — Força bruta em formulário web (DVWA)

O DVWA (*Damn Vulnerable Web Application*) é uma aplicação web intencionalmente vulnerável, usada para treino de segurança. O alvo deste cenário é o formulário de login da aplicação.

Passos preparatórios:

1. Acessar `http://192.168.56.101/dvwa` pelo navegador do Kali;
2. Fazer login uma vez manualmente e ajustar o nível de segurança do DVWA para **low**;
3. Obter o cookie de sessão `PHPSESSID` nas ferramentas de desenvolvedor do navegador.

Comando executado:

```bash
medusa -h 192.168.56.101 -U wordlists/users.txt -P wordlists/passwords.txt -M http-form \
  -m FORM:"/dvwa/login.php" \
  -m FORM-DATA:"post?username=&password=&Login=Login" \
  -m DENY-SIGNAL:"Login failed" \
  -m CUSTOM-HEADER:"Cookie: PHPSESSID=SEU_COOKIE; security=low" \
  -t 4 -f
```

Parâmetros específicos do módulo `http-form`:

| Parâmetro | Significado |
|---|---|
| `-m FORM:` | Caminho do formulário de login |
| `-m FORM-DATA:` | Método e campos do formulário (`username` e `password` são preenchidos pelo Medusa) |
| `-m DENY-SIGNAL:` | Texto presente na resposta quando o login **falha** — é assim que a ferramenta distingue sucesso de falha |
| `-m CUSTOM-HEADER:` | Cabeçalho extra com o cookie de sessão e o nível de segurança |


### Observação importante — token CSRF

Versões mais recentes do DVWA incluem um token anti-CSRF (`user_token`) no formulário de login, que muda a cada requisição. Ferramentas genéricas como o Medusa não renovam esse token automaticamente, o que pode impedir a automação direta do ataque.

Isso é, na prática, uma lição de defesa: **tokens CSRF, limitação de taxa (rate limiting) e CAPTCHA** dificultam significativamente ataques automatizados contra formulários web.

> **Resultado obtido:** a credencial padrão do DVWA, **`admin` / `password`**, foi identificada e o acesso foi validado manualmente no navegador, confirmando a entrada no painel da aplicação. Também foi observado que o token anti-CSRF do formulário pode dificultar a automação completa com ferramentas genéricas, o que reforça a importância dessa proteção em aplicações reais, junto com rate limiting e CAPTCHA.

---

## Cenário 3 — Enumeração e password spraying em SMB

### Enumeração

Antes do ataque, foi feita a enumeração de informações do serviço SMB:

```bash
enum4linux -a 192.168.56.101
smbclient -L //192.168.56.101 -N
```

A enumeração pode revelar nomes de usuários, compartilhamentos, grupo de trabalho e versão do sistema — informações que alimentam a wordlist de usuários do ataque.

### Password spraying

Diferente da força bruta clássica (muitas senhas contra **um** usuário), o *password spraying* testa **uma senha comum contra muitos usuários**. A vantagem para o atacante é não disparar o bloqueio de conta, que normalmente conta falhas por usuário.

```bash
medusa -h 192.168.56.101 -U wordlists/users.txt -p msfadmin -M smbnt -t 2 -f
```

| Parâmetro | Significado |
|---|---|
| `-U` | Lista de usuários enumerados |
| `-p` | Uma única senha testada contra todos os usuários |
| `-M smbnt` | Módulo do Medusa para SMB/NTLM |
| `-t 2` | Poucas threads, para simular um ataque discreto e evitar bloqueios |


> **Resultado obtido:** a enumeração revelou informações do serviço SMB e dos compartilhamentos disponíveis. No password spraying, a senha testada foi aceita para o usuário **`msfadmin`**, demonstrando que uma única senha comum/padrão pode comprometer uma conta mesmo sem disparar bloqueios por tentativas repetidas contra um único usuário. O acesso foi validado com `smbclient -L //192.168.56.101 -U msfadmin`.

---

## Resumo dos resultados

| Cenário | Serviço | Técnica | Resultado |
|---|---|---|---|
| 1 | FTP (21) | Força bruta com wordlists | Credencial `msfadmin` / `msfadmin` encontrada e validada |
| 2 | Web / DVWA (80) | Força bruta em formulário | Credencial `admin` / `password` identificada e acesso validado |
| 3 | SMB (445) | Enumeração + password spraying | Senha aceita para o usuário `msfadmin` e compartilhamentos enumerados |

---

## Vulnerabilidades observadas

1. **Senhas fracas e previsíveis** — credenciais presentes em wordlists pequenas são encontradas em segundos;
2. **Ausência de limite de tentativas** — os serviços testados aceitam tentativas ilimitadas de login;
3. **Protocolos inseguros** — FTP transmite credenciais em texto claro; o SMB antigo expõe informações por enumeração;
4. **Ausência de autenticação multifator (MFA)** — a senha é a única barreira;
5. **Mensagens e comportamento previsíveis** no login web, que permitem à ferramenta distinguir sucesso de falha.

---

## Medidas de mitigação

### Para todos os serviços

- Utilizar **senhas longas, únicas e fora de dicionários** (frases-senha);
- Habilitar **autenticação multifator (MFA)** sempre que possível;
- Implementar **bloqueio temporário e rate limiting** após tentativas falhas (ex.: Fail2Ban);
- **Monitorar e alertar** sobre sequências de falhas de login nos logs;
- Aplicar o **princípio do menor privilégio**: contas de serviço e usuários só com o acesso necessário;
- Manter sistemas e serviços **atualizados**.

### Específicas por serviço

| Serviço | Mitigação |
|---|---|
| FTP | Substituir por **SFTP** ou **FTPS**; desabilitar acesso anônimo; restringir por IP |
| Web | CAPTCHA, token CSRF, rate limiting, mensagens de erro genéricas, MFA |
| SMB | Desativar **SMBv1**, exigir assinatura SMB, restringir enumeração anônima, senhas fortes e política de bloqueio de conta |

> Contra *password spraying*, o bloqueio por conta sozinho não basta: é preciso também detectar o padrão "uma senha testada em muitas contas" no monitoramento, além de banir senhas comuns conhecidas na política de senhas.

---

## Lições aprendidas

- A eficácia da força bruta depende menos da ferramenta e mais de **senhas fracas + ausência de limites de tentativas**;
- Cada serviço exige uma abordagem diferente: módulo próprio no Medusa, leitura da resposta (no caso web) e enumeração prévia (no caso SMB);
- Defesas simples e baratas — senha forte, MFA, rate limiting e monitoramento — neutralizam a maior parte desses ataques;
- Documentar comandos, resultados e evidências é parte essencial do trabalho de segurança, não um passo opcional.

---

## Referências

- [Kali Linux — site oficial](https://www.kali.org/)
- [Medusa — documentação](https://foofus.net/goons/jmk/medusa/medusa.html)
- [DVWA — Damn Vulnerable Web Application](https://github.com/digininja/DVWA)
- [Nmap — manual oficial](https://nmap.org/book/man.html)
- [OWASP — Credential Stuffing Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Credential_Stuffing_Prevention_Cheat_Sheet.html)
