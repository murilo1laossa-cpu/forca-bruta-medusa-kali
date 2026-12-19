# Ataque de Força Bruta com Medusa e Kali Linux

Projeto prático desenvolvido para o desafio de código da DIO, com o objetivo de simular ataques de força bruta em ambientes controlados e vulneráveis, utilizando o **Kali Linux** e a ferramenta **Medusa**.

> ⚠️ **Aviso legal**: este projeto foi realizado em ambiente de laboratório isolado (rede *host-only* no VirtualBox), utilizando máquinas intencionalmente vulneráveis (Metasploitable2 e DVWA) para fins exclusivamente educacionais. Nunca utilize essas técnicas contra sistemas sem autorização explícita.

## 🎯 Objetivo

Compreender, na prática, como funcionam ataques de força bruta em diferentes serviços (FTP, aplicação web e SMB), utilizando o Medusa, e propor medidas de mitigação para cada cenário.

## 🧪 Ambiente utilizado

| Máquina | Função | IP (rede host-only) |
|---|---|---|
| Kali Linux | Máquina atacante | 192.168.56.10 |
| Metasploitable2 | Alvo (FTP e SMB) | 192.168.56.20 |
| DVWA | Alvo (formulário web) | 192.168.56.20 (ou VM própria) |

**Configuração de rede**: ambas as VMs no VirtualBox configuradas em modo **Host-Only Adapter**, garantindo que o tráfego fique isolado da rede local e da internet.

## 🛠️ Ferramentas

- [Kali Linux](https://www.kali.org/)
- [Medusa](https://github.com/jmk-foofus/medusa) – ferramenta de força bruta
- [Metasploitable2](https://sourceforge.net/projects/metasploitable/) – ambiente vulnerável
- [DVWA](https://github.com/digininja/DVWA) – aplicação web vulnerável
- [Nmap](https://nmap.org/) – reconhecimento de serviços

---

## 1️⃣ Reconhecimento do alvo

Antes de atacar qualquer serviço, é feito um escaneamento para identificar portas e serviços abertos:

```bash
nmap -sV 192.168.56.20
```

**Resultado esperado**: lista de portas abertas, incluindo FTP (21), SMB (139/445) e HTTP (80, onde roda o DVWA).

> 📸 Cole aqui o print do resultado do Nmap.

---

## 2️⃣ Cenário 1 — Força bruta em FTP

O Metasploitable2 expõe um serviço FTP (vsftpd) com credenciais fracas, ideal para testar ataques de dicionário.

```bash
medusa -h 192.168.56.20 -U wordlists/usuarios.txt -P wordlists/senhas.txt -M ftp
```

**Parâmetros:**
- `-h` → IP do alvo
- `-U` → lista de usuários
- `-P` → lista de senhas
- `-M` → módulo do protocolo (ftp)

**Resultado esperado**: o Medusa testa todas as combinações e exibe `ACCOUNT FOUND` quando acerta um par usuário/senha válido.

> 📸 Cole aqui o print do terminal mostrando a credencial encontrada.

### Mitigação
- Desativar login anônimo no FTP.
- Bloquear IP após N tentativas falhas (fail2ban).
- Exigir senhas fortes e únicas.
- Substituir FTP por SFTP/FTPS (tráfego criptografado).

---

## 3️⃣ Cenário 2 — Força bruta em formulário web (DVWA)

O DVWA possui uma tela de login vulnerável a ataques de força bruta, especialmente no nível de segurança "Low".

1. Acesse o DVWA pelo navegador e configure o nível de segurança como **Low** em *DVWA Security*.
2. Capture a requisição de login com o **Burp Suite** (ou inspecione o HTML) para identificar os campos `username`, `password` e a mensagem de erro exibida em caso de falha.
3. Execute o ataque:

```bash
medusa -h 192.168.56.20 -U wordlists/usuarios.txt -P wordlists/senhas.txt -M http -m DIR:/dvwa/login.php -m FORM:"username=^USER^&password=^PASS^&Login=Login" -t 5
```

> Ajuste o módulo `web-form` do Medusa conforme a estrutura real do formulário capturado (nomes dos campos e mensagem de erro de login inválido).

**Resultado esperado**: credencial válida identificada entre as tentativas (ex.: `admin` / `password`).

> 📸 Cole aqui o print da requisição capturada e do resultado do ataque.

### Mitigação
- Implementar CAPTCHA após algumas tentativas.
- Bloqueio temporário de conta/IP (rate limiting).
- Autenticação multifator.
- Mensagens de erro genéricas (não informar se o usuário existe ou não).

---

## 4️⃣ Cenário 3 — Password spraying em SMB

Diferente da força bruta tradicional, o *password spraying* testa **uma senha comum contra vários usuários**, reduzindo o risco de bloqueio de conta.

**Enumeração de usuários (via `enum4linux` ou `smbclient`):**

```bash
enum4linux -U 192.168.56.20
```

**Ataque de password spraying com Medusa:**

```bash
medusa -h 192.168.56.20 -U wordlists/usuarios.txt -p "senha123" -M smbnt
```

> Note o `-p` (minúsculo) para uma única senha fixa testada contra todos os usuários da lista.

**Resultado esperado**: identificação de qual(is) usuário(s) utiliza(m) a senha testada.

> 📸 Cole aqui o print da enumeração de usuários e do resultado do ataque.

### Mitigação
- Política de senhas fortes e únicas por usuário.
- Monitoramento de tentativas de login simultâneas em múltiplas contas.
- Desativar SMBv1 e protocolos legados.
- Autenticação multifator em serviços internos.

---

## 📁 Estrutura do repositório

```
.
├── README.md
├── wordlists/
│   ├── usuarios.txt
│   └── senhas.txt
└── images/
    └── (prints organizados por cenário)
```

## 📚 Conclusões

- Ataques de força bruta e password spraying exploram a ausência de controles básicos como bloqueio de tentativas, políticas de senha e MFA.
- A diferença entre os dois: força bruta foca em **muitas senhas para um usuário**; password spraying foca em **uma senha para muitos usuários**, evitando bloqueios.
- Medidas simples (rate limiting, MFA, senhas fortes) reduzem drasticamente a superfície de ataque.

## 🔗 Referências

- Documentação oficial do [Medusa](https://github.com/jmk-foofus/medusa)
- [DVWA – Damn Vulnerable Web Application](https://github.com/digininja/DVWA)
- [Nmap Reference Guide](https://nmap.org/book/man.html)

---

**Autor:** _seu nome aqui_
**Curso:** Formação em Cibersegurança — DIO
