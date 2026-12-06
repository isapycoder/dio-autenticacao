# Simulação de Ataques de Autenticação com Kali Linux, Medusa e Hydra

## Descrição do Projeto

Este projeto foi desenvolvido como parte do desafio prático da DIO. O objetivo principal foi montar um laboratório isolado para simular ataques de força bruta e password spraying em diferentes serviços, compreender as vulnerabilidades exploradas e documentar as formas de mitigação.

---

## Configuração do Ambiente

Para criar o ambiente, utilizei o Oracle VirtualBox e instalei duas máquinas virtuais:

- **Kali Linux** (atacante)
- **Metasploitable 2** (alvo vulnerável)

### Nota sobre a Rede

O enunciado sugeria o uso da rede **Host-Only**. No entanto, optei por utilizar o modo **Internal Network** (Rede Interna).

Essa escolha oferece um isolamento ainda maior, pois impede que a máquina hospedeira (Host) acesse as máquinas virtuais, garantindo que o tráfego permaneça estritamente contido entre o Kali Linux e o alvo.

Durante a configuração, enfrentei dificuldades com o adaptador de rede do Metasploitable 2, sendo necessário alterá-lo para **PCnet-FAST III** para que o sistema reconhecesse corretamente a conexão.

Como a rede interna não distribui endereços IP automaticamente, configurei os endereços manualmente:

- **Kali Linux:** `192.168.1.10`
- **Metasploitable 2:** `192.168.1.20`

---

## Validação da Conectividade

A comunicação entre as máquinas foi validada utilizando o comando:

```bash
ping 192.168.1.20
```

Evidência:

images/01-ping.png

---

## Cenário 1: Força Bruta em FTP com Medusa

Inicialmente, criei duas wordlists simples utilizando o comando `echo`:

- `users.txt`
- `passwords.txt`

Após alguns ajustes na configuração da ferramenta, executei o ataque de força bruta utilizando o Medusa.

### Comando Utilizado

```bash
medusa -h 192.168.1.20 -U users.txt -P passwords.txt -M ftp -f
```

O parâmetro `-f` foi utilizado para interromper os testes assim que uma credencial válida fosse encontrada.

### Resultado

A ferramenta encontrou com sucesso as credenciais padrão do sistema:

- **Usuário:** `msfadmin`
- **Senha:** `msfadmin`

### Evidência

images/02-medusa-ftp.png

### Validação Manual

Após a descoberta da credencial, realizei a validação manual:

```bash
ftp 192.168.1.20
```

O acesso foi concedido com sucesso.

---

## Cenário 2: Automação de Formulário Web (DVWA)

Acessei a aplicação vulnerável DVWA pelo navegador Firefox do Kali Linux:

```text
http://192.168.1.20/dvwa
```

Inicialmente tentei utilizar o Medusa para automatizar o formulário de login. Entretanto, devido aos redirecionamentos da aplicação, a ferramenta retornou erro HTTP 404.

Para contornar essa limitação, utilizei o Hydra.

### Comando Utilizado

```bash
hydra -l admin -P passwords.txt 192.168.1.20 http-post-form "/dvwa/login.php:username=^USER^&password=^PASS^&Login=Login:F=Login failed"
```

### Resultado

O Hydra encontrou com sucesso as seguintes credenciais:

- **Usuário:** `admin`
- **Senha:** `password`

### Evidência

images/03-hydra-dvwa.png

---

## Cenário 3: Enumeração e Password Spraying em SMB

Neste cenário foi utilizada a técnica de **Password Spraying**, que consiste em testar uma única senha comum contra vários usuários, reduzindo as chances de bloqueio de contas.

### Enumeração de Usuários

Primeiramente realizei a enumeração dos usuários disponíveis utilizando o Enum4linux:

```bash
enum4linux -U 192.168.1.20
```

### Evidência

images/04-enum4linux.png

---

### Password Spraying com Medusa

Com os usuários identificados, executei o Medusa utilizando uma única senha para todos os usuários encontrados.

### Comando Utilizado

```bash
medusa -h 192.168.1.20 -U users.txt -p msfadmin -M smbnt
```

### Resultado

A ferramenta encontrou credenciais válidas:

- **Usuário:** `msfadmin`
- **Senha:** `msfadmin`

### Evidência

images/05-medusa-smb.png

---

## Análise e Mitigação

Os três cenários demonstram como credenciais fracas ou padrões de fábrica podem comprometer completamente a segurança de um ambiente.

As principais medidas de mitigação são:

- **Alteração de Credenciais:** Nunca manter senhas padrão em ambientes de produção.
- **Políticas de Senhas Fortes:** Exigir complexidade mínima e evitar palavras comuns.
- **Bloqueio de Conta e Rate Limiting:** Limitar tentativas de autenticação para mitigar ataques automatizados.
- **Autenticação Multifator (MFA):** Adicionar uma camada adicional de proteção para acessos críticos.
- **Protocolos Seguros:** Utilizar SFTP ou FTPS em substituição ao FTP.
- **Restrição de Serviços SMB:** Limitar o acesso apenas às redes autorizadas.
- **Monitoramento de Logs:** Detectar tentativas de força bruta e comportamentos suspeitos.

---

## Conclusão

A realização deste laboratório permitiu compreender, na prática, como ataques de autenticação podem explorar credenciais fracas em diferentes serviços.

Além do uso das ferramentas Medusa, Hydra e Enum4linux, o projeto reforçou a importância da adoção de boas práticas de segurança, configuração adequada dos serviços e monitoramento contínuo dos acessos.