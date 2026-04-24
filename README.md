# brute-force-ciberseguranca-dio
Repositório baseado no meu aprendizado no curso de cibersegurança da DIO, com base no módulo de ataques de brute force com Medusa e Kali Linux.

---

# Ataque ao serviço FTP

## Enumeração

> Para isso, iremos utilizar o Kali Linux para atacar uma máquina vulnerável(metasploitable).

Primeiramente é bom utilizarmos o comando ping para ver a conexão com a máquina que iremos atacar, com limite de 3 pacotes.

`ping -c 3 ipatacado`

Iremos simular um servidor FTP antigo que pode estar com falhas de segurança.
**A primeira etapa da auditoria sempre é a enumeração**, e para isso utilizaremos o nmap.

```bash
nmap -sV -p 21,22,80,445,139 ipatacado
```

Com esse comando escanearemos as portas 21, 22, 80, 445 e 139 e veremos a versão de cada um desses serviços, também como seu estado.

Como a porta FTP está aberta, iremos tentar nos conectar pelo terminal diretamente para ver se o serviço está ativo. Porém, como o serviço utiliza usuário e senha, precisaremos utilizar um ataque de força bruta com o medusa. Porém, antes disso, precisaremos criar duas wordlists, uma com os possíveis usuários, outra com as senhas mais comuns.

## Criando wordlists
Criando possíveis usuários:
```bash
echo -e "user\nmsfadmin\nadmin\nroot" > users.txt
```

Criando possíveis senhas:
```bash
echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt
```

## Ataque com Medusa
Utilizaremos o comando:
```bash
medusa -h ipatacado -U users.txt -P pass.txt -M ftp -t 6
```
`-M`:serviço atacado
`-t`: 6 threads simultâneas

Com isso, pôde ser visto que o usuário era msfadmin e a senha msfadmin.
Agora podemos nos conectar ao serviço FTP.

# Ataque a formulários web

## Como os dados são enviados ao servidor?
Para isso, iremos abrir a aba de desenvolvedor(tecla F12), e ir para a aba Network, para ser possível ver tudo que o navegador envia e recebe enquanto digitamos usuário e senha.

Através disso, vemos que o navegador retornou à pagina inicial de login, senha e uma mensagem dizendo que o login falhou. Isso quer dizer que o navegador registra nossa tentativa de login como POST, e verificar o que enviamos na aba Request.

Além disso, podemos ver quais parâmetros o servidor da aplicação espera receber, sendo esses o username, password e Login. Também utilizamos a frase de "Login Failed", para o medusa detectar se o ataque foi bem sucedido ou não.

## Ataque com Medusa
Iremos utilizara mesma wordlist do uĺtimo ataque, agora com o comando:
```bash
medusa -h ipatacado -U users.txt -P pass.txt -M http \
-m PAGE:'/dvwa/login.php' \
-m FORM:'username=^USER^&password=^PASS^&Login=Login' \
-m 'FAIL=Login failed' -t 6
```
`-m PAGE`:caminho do formulário de login do servidor
`-m FORM`:corpo da requisição; Medusa irá substituir o USER e o PASS por cada linha dos arquivos
`-m FAIL`:qual a resposta esperada para tentativa de falha

# Ataque de enumeração e password spraying contra serviços SMB

## O que é serviço SMB?
Server Message Block(SMB) é um protocolo de rede da Microsoft que serve para compartilhar arquivos, pastas, impressoras, realizar autenticação de usuários e também comunicação entra máquinas Windows e Linux via Samba. É basicamente uma porta de entrada para compartilhar recursos em redes internas.

## Enumeração de usuários
De início, devemos realizar a enumeração de usuários para descobrir quais existem utilizando o enum4linux, que interage com o protocolo SMB. Caso esse serviço esteja vulnerável e mal configurado, poderemos extrair informações através disso.
```bash
enum4linux -a ipatacado | tee enum4_output.txt
```
`-a`:ativa todas as técnicas possíveis de enumeração
`tee`:grava a saída do comando em um arquivo txt

### Criação da wordlist
Usuários:
```bash
echo -e "user\nmsfadmin\nservice" > smb_users.txt
```

Senhas:
```bash
echo -e "password\n123456\nWelcome123\nmsfadmin" > senhas_spray.txt
```

## Ataque com Medusa
Comando parecido com o que já vimos no ataque ao serviço STP

```bash
medusa -h ipatacado -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```
`-t`:duas threads simultâneas(simula dois usuários testando senhas)
`-T`:até 50 hosts em paralelo


## Acessando o serviço
Iremos utilizar o smbclient:

```bash
smbclient -L //ipatacado -U msfadmin
```
