# dio-projeto-brute-force-medusa
Desafio de Projeto (DIO): simulação em ambiente controlado de força bruta e enumeração em FTP, DVWA e SMB com Kali Linux, Nmap e Medusa.
# Simulação de Ataques de Força Bruta com Kali Linux e Medusa

> ⚠️ **Aviso Ético:** Todos os testes documentados neste repositório foram realizados exclusivamente em ambiente controlado de laboratório (máquinas virtuais em rede isolada *host-only*), com fins estritamente educacionais para estudo de cibersegurança defensiva e ofensiva.

---

## 📌 Objetivo

Implementar e documentar um laboratório prático de auditoria de segurança utilizando **Kali Linux** e a ferramenta **Medusa**, simulando cenários de força bruta e *password spraying* contra os serviços **FTP**, **Web (DVWA)** e **SMB** em uma máquina vulnerável (**Metasploitable 2**), além de propor medidas de mitigação para ambientes reais.

---

## 🧠 Conceitos Fundamentais

- **Kali Linux:** distribuição Linux voltada para cibersegurança, testes de invasão (*pentest*) e auditoria, que já traz pré-instaladas diversas ferramentas de análise de rede e segurança.
- **Metasploitable 2:** máquina virtual propositalmente vulnerável, criada para estudantes e profissionais praticarem técnicas de reconhecimento e exploração em ambiente seguro e legal.
- **Nmap (*Network Mapper*):** ferramenta de código aberto usada para mapear redes, identificar máquinas ativas, descobrir portas abertas e detectar quais serviços e versões estão rodando nelas.
- **Medusa:** ferramenta de linha de comando para testes automatizados de autenticação (*brute force* e *password spraying*), capaz de testar combinações de usuários e senhas em paralelo contra vários protocolos de rede (FTP, SSH, HTTP, SMB, etc.).
- **DVWA (*Damn Vulnerable Web Application*):** aplicação web intencionalmente vulnerável usada como campo de treino para falhas comuns em sites, como formulários de login inseguros.
- **SMB (*Server Message Block*):** protocolo de rede usado para compartilhamento de arquivos, pastas e impressoras entre máquinas.
- **Password Spraying:** variação do ataque de força bruta em que poucas senhas comuns são testadas contra várias contas diferentes, evitando o bloqueio automático por excesso de tentativas em um único usuário.

---

## 1. Configuração do Ambiente

O laboratório foi montado no **VirtualBox** com duas máquinas virtuais configuradas em rede **Host-Only (Placa de rede exclusiva de hospedeiro)**, garantindo isolamento total da internet e comunicação apenas entre as VMs e o hospedeiro:

- **Máquina Atacante:** Kali Linux
- **Máquina Alvo:** Metasploitable 2

![Configuração de rede Kali Linux](images/01-configuracao-rede-kaliLinux.png)
![Configuração de rede Metasploitable 2](images/02-configuracao-rede-metaspoitable.png)

### Verificação de conectividade (`ping`)

Antes de iniciar os testes, foi verificada a comunicação entre as duas VMs na rede interna:

```bash
ping -c 3 192.168.56.104
```

| Parâmetro | Função |
| :--- | :--- |
| `ping` | Envia pacotes de teste pela rede até o destino e aguarda resposta. |
| `-c` | Define a quantidade (*count*) de pacotes a serem enviados (sem isso, no Linux o `ping` roda continuamente). |
| `3` | Quantidade de pacotes enviados neste teste. |

O teste foi concluído com sucesso (3 pacotes enviados, 3 recebidos, 0% de perda).

![Teste de conectividade Kali e Metaspoitable](images/03-teste-conectividade-kali-metaspoitable.png)

---

## 2. Reconhecimento e Enumeração com Nmap

### Varredura de portas abertas

```bash
sudo nmap -v -T5 -sS -Pn --open 192.168.56.104
```

| Parâmetro | Função |
| :--- | :--- |
| `sudo` | Executa com privilégios de administrador (necessário para o modo `-sS`). |
| `nmap` | Mapeia a máquina alvo em busca de portas abertas. |
| `-v` | Modo *verbose*: exibe o progresso em tempo real. |
| `-T5` | Velocidade máxima de varredura (indicada para redes locais rápidas de laboratório). |
| `-sS` | *SYN scan* (varredura rápida sem completar toda a conexão TCP). |
| `-Pn` | Pula o teste inicial de `ping` e inicia a varredura direto (útil caso haja firewall bloqueando ICMP). |
| `--open` | Exibe apenas as portas que estão abertas. |

### Identificação de serviços e versões (`-sV`)

```bash
nmap -sV -p 21,22,80,445,139 192.168.56.104
```

| Parâmetro | Função |
| :--- | :--- |
| `-p 21,22,80,445,139` | Foca a análise apenas nas portas abertas identificadas na etapa anterior. |
| `-sV` | Identifica o serviço e a versão exata rodando em cada porta (ex.: `vsftpd 2.3.4` na porta `21`). |

Identificar a versão exata antes de tentar força bruta é essencial porque:
1. Uma versão desatualizada pode conter vulnerabilidades conhecidas ou acessos sem senha.
2. Nem toda porta aberta possui autenticação por senha (ex.: uma página web simples na porta `80`).
3. Ataques de força bruta geram muitos registros (*logs*) e podem causar bloqueio de IP ou de conta.

![Verificação portas abertas com NMAP e FTP ativo](images/04-verificacao-portas-abertas-nmap-ftp-ativo.png)

---

## 3. Força Bruta no Serviço FTP

O comando `ftp 192.168.56.104` confirmou que o serviço estava ativo, porém exigia usuário e senha. Para o teste, foram criadas duas *wordlists* simples:

```bash
echo -e "user\nmsfadmin\nadmin\nroot" > users.txt
echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt
```

![Criação das wordlists](images/05-criando-wordlists-user-e-senhas.png)

> **Observação de processo:** Na primeira tentativa de criação de `users.txt`, houve um erro de digitação (`masfadmin` em vez de `msfadmin`), fazendo a primeira execução do Medusa falhar. Após revisar o arquivo e corrigi-lo com `nano users.txt`, a nova execução encontrou as credenciais válidas (`msfadmin` / `msfadmin`).

```bash
medusa -h 192.168.56.104 -U users.txt -P pass.txt -M ftp -t 6
```

| Parâmetro | Função |
| :--- | :--- |
| `-h` | Endereço IP da máquina alvo (*host*). |
| `-U` | Caminho do arquivo com a lista de usuários. |
| `-P` | Caminho do arquivo com a lista de senhas. |
| `-M ftp` | Módulo do serviço a ser testado. |
| `-t 6` | Quantidade de conexões simultâneas (*threads*). |

![Primeira tentativa com erro na wordlist](images/06-simulando-combinacoes-com-medusa-erro.png)
![Segunda tentativa com sucesso no FTP](images/07-simulando-combinacoes-com-medusa-editado.png)

### Validação manual no FTP

Para confirmar o resultado, foi realizado o login manual com `ftp 192.168.56.104`, obtendo `230 Login successful.`.

![Validação manual do login FTP](images/08-testando-acesso-ftp.png)

---

## 4. Automação em Formulário Web (DVWA)

Antes de automatizar tentativas em um formulário web, foi feita a inspeção da página de login do **DVWA** utilizando a aba **Rede (Network)** do **DevTools** do navegador para identificar:
- **URL de destino:** `http://192.168.56.104/dvwa/login.php`
- **Campos e método de envio:** nomes exatos dos inputs (`username`, `password`, `Login`) e método HTTP utilizado.
- **Mensagem de falha:** texto retornado quando as credenciais estão incorretas (`Login failed`).

![Acessando tela de login do DVWA](images/09-acessando-dvwa.png)
![Inspeção de requisição no DevTools](images/10-verificando-requisicoes-dvwa.png)

Estrutura do comando no Medusa utilizando o módulo `web-form`:

```bash
medusa -h <IP> -U users.txt -P pass.txt -M http \
  -m PAGE:"dvwa/login.php" \
  -m FORM:"post?username=&password=&Login=Login" \
  -m 'FAIL=Login failed' 
  -t 6
```

![Simulando combinações com Medusa no DVWA](images/11-simulando-combinacoes-medusa-dvwa.png)

### Análise e validação manual (Falsos Positivos)

> **Lição aprendida:** O Medusa identifica falhas procurando exatamente o texto definido em `DENY-SIGNAL`. Caso a página retorne um redirecionamento (`302`) ou uma mensagem diferente da configurada antes de exibir o erro, a ferramenta pode registrar **falsos positivos** (`[SUCCESS]` em várias combinações). Por isso, a validação manual no navegador é indispensável para confirmar quais credenciais realmente autenticam no painel.

![Acesso validado ao painel do DVWA](images/12-resultado-acesso-dvwa.png)

---

## 5. Enumeração SMB e Password Spraying

### Enumeração de usuários com `enum4linux`

Para coletar informações expostas pelo serviço SMB (portas `139` e `445`) e salvar o resultado para análise:

```bash
enum4linux -a 192.168.56.104 | tee enum4_output.txt
```

| Parâmetro | Função |
| :--- | :--- |
| `enum4linux` | Ferramenta de enumeração para serviços SMB/Samba. |
| `-a` | Executa todas as verificações disponíveis (*all*). |
| `192.168.56.104` | IP da máquina alvo. |
| `\| tee` | Exibe a saída no terminal e grava uma cópia no arquivo ao mesmo tempo. |
| `enum4_output.txt` | Arquivo onde o relatório completo é salvo. |

![Usuários listados pelo enum4linux](images/13-ambiente-mal-configurado-users-vulneraveis.png)

### Criação das listas para *Password Spraying*

A partir dos usuários identificados, foram criadas listas enxutas para testar poucas senhas comuns contra múltiplas contas:

```bash
echo -e "user\nmsfadmin\nservice" > smb_users.txt
echo -e "password\n123456\nWelcome\nmsfadmin" > senhas_spray.txt
```

| Parte do comando | Função |
| :--- | :--- |
| `echo` | Gera o texto no terminal. |
| `-e` | Habilita a interpretação de caracteres especiais, como `\n` (quebra de linha). |
| `"user\nmsfadmin\nservice"` | Conteúdo a ser gravado, um item por linha. |
| `>` | Redireciona a saída para o arquivo (criando ou sobrescrevendo). |
| `smb_users.txt` | Arquivo de destino da lista de usuários. |

![Criação das listas de usuários para SMB](images/14-criando-wordlists-usuarios-vulneraveis.png)

![Criação das listas de senhas para SMB](images/15-criando-wordlists-senha-password-spraying.png)

### Validação de compartilhamentos com `smbclient`

```bash
smbclient -L //192.168.56.104 -U msfadmin
```

| Parte do comando | Função |
| :--- | :--- |
| `smbclient` | Cliente de linha de comando para acessar compartilhamentos SMB. |
| `-L` | Lista os diretórios compartilhados disponíveis no alvo. |
| `//192.168.56.104` | Endereço de rede SMB da máquina alvo. |
| `-U` | Define o usuário usado na autenticação. |
| `msfadmin` | Nome da conta utilizada no acesso. |

![Compartilhamento listados no smbclient](images/16-testando-acesso-com-smb-client.png)

---

## 🛡️ 6. Medidas de Mitigação

Para proteger ambientes reais contra os cenários simulados neste laboratório, recomenda-se:

1. **Política de senhas fortes e proibição de senhas padrão:** nunca manter credenciais padrão de fábrica (como `msfadmin`/`msfadmin` ou `admin`/`password`) e exigir senhas longas e únicas.
2. **Bloqueio e limitação de taxa (*Rate Limiting* / *Account Lockout*):** limitar o número de tentativas de login em um curto intervalo de tempo, adicionando atrasos progressivos ou bloqueios temporários.
3. **Autenticação Multifator (MFA):** impede o acesso mesmo que uma senha comum seja descoberta via *brute force* ou *password spraying*.
4. **Atualização de serviços e redução de superfície de ataque:** manter softwares atualizados (evitando versões vulneráveis como `vsftpd 2.3.4`) e desativar portas/serviços desnecessários (como FTP sem criptografia ou enumeração anônima no SMB).
5. **Monitoramento e alertas em *logs*:** configurar sistemas de detecção para alertar picos de falhas de login vindas de um mesmo IP ou distribuídas entre vários usuários (*password spraying*).
