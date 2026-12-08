# Desafio DIO: Enumeração e Força Bruta com Medusa (Metasploitable 2)

Projeto do bootcamp da DIO: enumeração de serviços, reconhecimento de usuários via SMB (null session) e ataque de força bruta / password spraying contra FTP, SMB e um formulário web (DVWA), em laboratório isolado no VirtualBox.

> ⚠️ **Aviso:** todos os testes foram feitos em um ambiente isolado (rede interna `homelab`), contra uma VM propositalmente vulnerável (Metasploitable 2) e uma aplicação propositalmente vulnerável (DVWA). Esse tipo de ataque só deve ser feito em sistemas próprios ou com autorização explícita.

## 🧪 Ambiente

| Item | Descrição |
|---|---|
| Virtualização | VirtualBox |
| Máquina de testes | Kali Linux |
| Alvo | Metasploitable 2 (`192.168.56.101`) |
| Rede | Rede interna `homelab` |
| Ferramentas | `enum4linux`, `medusa`, `smbclient`, DVWA (web) |

![Ambiente de testes](images/01-ambiente.png)

## 🔎 1. Enumeração de usuários via SMB (null session)

```bash
enum4linux 192.168.56.101
```

O servidor Samba (`metasploitable server`, Samba 3.0.20-Debian) aceita sessão nula (usuário e senha em branco), o que permitiu listar o domínio, compartilhamentos e **todos os usuários locais do sistema** por RID cycling, entre eles `root`, `msfadmin`, `postgres`, `mysql`, `service`, `user`, entre outros.

Saída completa: [`outputs/enum4_output.txt`](outputs/enum4_output.txt)

![Enumeração com enum4linux](images/02-enumeracao.png)

**Compartilhamentos encontrados:**

| Share | Mapeamento |
|---|---|
| `tmp` | OK (listagem permitida) |
| `print$` / `opt` / `ADMIN$` | acesso negado via sessão nula |

**Política de senha do domínio:** comprimento mínimo de 5 caracteres, sem exigência de complexidade — favorece senhas fracas.

## 📝 2. Montagem das wordlists

A partir dos usuários encontrados na enumeração, foram criadas listas de usuários e senhas comuns para os testes de força bruta:

| Arquivo | Conteúdo |
|---|---|
| [`wordlists/users.txt`](wordlists/users.txt) | `user`, `msfadmin`, `admin`, `root` |
| [`wordlists/smb_users.txt`](wordlists/smb_users.txt) | `user`, `msfadmin`, `service` |
| [`wordlists/pass.txt`](wordlists/pass.txt) | `123456`, `password`, `qwerty`, `msfadmin` |
| [`wordlists/senhas_spray.txt`](wordlists/senhas_spray.txt) | `password`, `123456`, `Welcome123`, `msfadmin` |

![Wordlists montadas](images/03-wordlists.png)

## 🔑 3. Ataque ao FTP

Teste de força bruta contra o serviço FTP (vsftpd 2.3.4) do alvo, usando as wordlists de usuários e senhas.

**Resultado:** credencial válida encontrada já na primeira tentativa do Medusa.

```
ACCOUNT FOUND: [ftp] Host: 192.168.56.101 User: msfadmin Password: msfadmin [SUCCESS]
```

O login foi confirmado manualmente via `ftp 192.168.56.101` com as credenciais `msfadmin:msfadmin` (`230 Login successful.`).

![Teste no FTP](images/04-ftp.png)

## 🌐 4. Teste em formulário web (DVWA)

Teste de login no DVWA (Damn Vulnerable Web Application) para simular um ataque de força bruta em aplicação web.

![Tela do DVWA](images/05-dvwa.png)

A primeira tentativa (acima, usuário `admin`) falhou ("Login failed"), mas uma tentativa seguinte — usando as senhas da wordlist (`wordlists/pass.txt`) — teve sucesso: a página interna com o menu completo (Brute Force, Command Execution, SQL Injection, Upload etc.) só é exibida a usuários autenticados, confirmando o login.

![Login confirmado no DVWA](images/06-dvwa_login.png)

## 🗝️ 5. Password spraying via SMB (Medusa)

```bash
medusa -h 192.168.56.101 -U wordlists/smb_users.txt -P wordlists/senhas_spray.txt -M smbnt
```

**Resultado:** credencial válida encontrada.

```
ACCOUNT FOUND: [smbnt] Host: 192.168.56.101 User: msfadmin Password: msfadmin [SUCCESS (ADMIN$ - Access Allowed)]
```

Saída completa: [`outputs/smbnt_output.txt`](outputs/smbnt_output.txt)

![Password spraying com Medusa](images/07-smb.png)

### Confirmação do acesso

```bash
smbclient -L 192.168.56.101 -U msfadmin%msfadmin
```

Acesso confirmado ao compartilhamento `ADMIN$` com as credenciais `msfadmin:msfadmin`, inclusive com permissão de escrita.

![Acesso confirmado com smbclient](images/08-smbclient.png)

## 📊 Resultado consolidado

| Serviço | Usuário | Senha | Resultado |
|---|---|---|---|
| SMB (null session) | — | — | Leitura de usuários, grupos e shares |
| SMB (Medusa) | `msfadmin` | `msfadmin` | ✅ Acesso válido (ADMIN$) |
| FTP (Medusa) | `msfadmin` | `msfadmin` | ✅ Acesso válido (login confirmado via `ftp`) |
| DVWA (login) | `admin` | (da wordlist) | ✅ Login confirmado (menu interno acessado após tentativa falha inicial) |

## 🛡️ Recomendações de mitigação

- Desabilitar sessões nulas (`null session`) no Samba, que expõem usuários, grupos e política de senha sem autenticação.
- Trocar a credencial padrão `msfadmin:msfadmin`, usada de fábrica na imagem do Metasploitable 2.
- Exigir política de senha com complexidade mínima e bloqueio de conta após tentativas falhas.
- Monitorar e alertar múltiplas tentativas de autenticação em curto intervalo (indício de brute force/spraying).
- Restringir o acesso aos serviços SMB/FTP apenas à rede interna necessária.

## 📚 Aprendizados

- Uma sessão SMB nula pode vazar toda a lista de usuários do sistema, o que vira a base para ataques de dicionário.
- RID cycling (`enum4linux`) explora o SID do domínio para enumerar contas mesmo sem listagem direta.
- Password spraying (poucas senhas comuns contra muitos usuários) tende a gerar menos bloqueios que força bruta tradicional (um usuário, muitas senhas).
- O Medusa indica claramente o módulo usado (`smbnt`, `ftp`), o host, usuário, senha e o resultado da tentativa, o que facilita o registro de evidências.
- A mesma credencial fraca (`msfadmin:msfadmin`) se repetiu em **dois serviços diferentes** (SMB e FTP), mostrando o risco do reuso de senha padrão em múltiplos pontos de entrada.
