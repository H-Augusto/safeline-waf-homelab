# Home Lab — SafeLine WAF

[English](README.md) | **Português**

> **Segurança web na prática:** montei um site vulnerável, ataquei, vi o ataque ser
> bloqueado e aprendi a ler o log. Kali Linux (atacante) + Ubuntu Server (vítima)
> + SafeLine WAF (defesa).

![Status](https://img.shields.io/badge/status-conclu%C3%ADdo-brightgreen)
![VirtualBox](https://img.shields.io/badge/VirtualBox-7.2-183A61)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-E95420)
![Kali](https://img.shields.io/badge/Kali-Linux-557C94)
![SafeLine](https://img.shields.io/badge/SafeLine-WAF-00C4B4)
![DVWA](https://img.shields.io/badge/DVWA-vulner%C3%A1vel-red)

Este documento é o meu caderno de laboratório. A ideia é que eu consiga
**refazer tudo do zero** e entender o porquê de cada passo, sem precisar
decorar comando. Escrevi na ordem em que fiz, inclusive com os erros que
apareceram no caminho — porque foram os erros que mais me ensinaram.

- Guia base: [SafeLine WAF Guide (PDF)](https://drive.google.com/file/d/1XY_61VEH67QNWQ80lSS6bok2iZNGxg_y/view)
- Vídeo de referência: <https://youtu.be/N0dEC1nuWCQ>
- SafeLine (WAF): <https://waf.chaitin.com>
- DVWA: <https://github.com/digininja/DVWA>

---

## Sumário

1. [O que é este lab](#1-o-que-é-este-lab)
2. [VirtualBox e as VMs](#2-virtualbox-e-as-vms)
3. [Preparar o Ubuntu](#3-preparar-o-ubuntu)
4. [LAMP + DVWA](#4-lamp--dvwa)
5. [Nomes locais: `/etc/hosts`](#5-nomes-locais-etchosts)
6. [Certificado autoassinado](#6-certificado-autoassinado)
7. [Instalar o SafeLine WAF](#7-instalar-o-safeline-waf)
8. [Publicar o DVWA no WAF](#8-publicar-o-dvwa-no-waf)
9. [Ataques e defesas](#9-ataques-e-defesas)
10. [Códigos HTTP do SafeLine](#10-códigos-http-do-safeline)
11. [Problemas que enfrentei](#11-problemas-que-enfrentei-e-a-solução)
12. [Checklist final](#12-checklist-final)
13. [O que eu levo para entrevista](#13-o-que-eu-levo-para-entrevista)
14. [Próximos passos](#14-próximos-passos)
15. [Glossário rápido](#15-glossário-rápido)
16. [Ética](#16-ética)

---

## 1. O que é este lab?

O ciclo do laboratório é:

```text
vulnerabilidade → ataque → detecção → bloqueio → análise do log → ajuste da regra
```

- **DVWA** ((Damn Vulnerable Web Application)): aplicação web de propósito
  vulnerável. É o alvo.
- **Kali Linux**: máquina do "atacante". É de onde eu disparo as requisições.
- **SafeLine WAF** ((Web Application Firewall)): firewall de aplicação que fica
  **na frente** do DVWA e decide o que passa.
- **Ubuntu Server**: máquina "vítima", onde rodam o Apache, o DVWA e o SafeLine.

Isso é **Purple Team** na prática: eu ataco para validar a defesa e ajusto a
defesa com base no ataque. Não é só "usar ferramenta"; é entender o caminho
inteiro da requisição.

### Arquitetura final

```mermaid
flowchart LR
    K["Kali Linux<br>203.0.113.41<br>(atacante)"]
    H["Host Linux Mint<br>203.0.113.96"]
    W["SafeLine WAF<br>tengine :443"]
    P["Painel SafeLine<br>:9443"]
    A["Apache + DVWA<br>203.0.113.44:8080"]

    K -->|"HTTPS 443"| W
    H -->|"HTTPS 9443"| P
    H -->|"SSH 22"| A
    W -->|"HTTP 8080"| A
```

Em texto:

```text
                 Host (meu Linux Mint, 203.0.113.96)
                              |
                 rede do lab 203.0.113.0/24 (bridged, faixa de documentação)
                    /                          \
        Kali 203.0.113.41              Ubuntu 203.0.113.44
        (atacante)                     ├── Apache + DVWA   :8080
                                       ├── SafeLine WAF    :443
                                       └── Painel SafeLine :9443
```

### Mapa de portas

| Porta | Onde | O que é |
|---|---|---|
| 22 | Ubuntu | SSH (administração pelo host) |
| 8080 | Ubuntu | Apache + DVWA (backend) |
| 443 | Ubuntu | SafeLine WAF (entrada HTTPS) |
| 9443 | Ubuntu | Painel de administração do SafeLine |

> **Nota de privacidade:** os IPs abaixo são fictícios. Usei a faixa de
> documentação da RFC 5737 (`203.0.113.0/24`, TEST-NET-3) e desfoquei/tarjei
> os IPs nos prints para não expor a rede real da minha casa. No lab eles vinham do
> DHCP do roteador e podiam mudar; quando mudavam, eu atualizava o
> `/etc/hosts` das VMs e o upstream no painel do WAF.

### O que eu provei no final

| Teste | Resultado |
|---|---|
| DVWA direto na 8080 | SQL Injection funciona (lista todos os usuários) |
| DVWA pelo WAF na 443 | Ataque bloqueado / requisição barrada |
| Log do SafeLine | Requisição registrada com IP, URL, payload e ação |
| Rate limit | Rajada de requisições gera challenge/bloqueio |
| Auth na borda | Sem login, o WAF responde `467` |
| Deny por IP | Kali recebe `403` mesmo sem payload |
| Remoção da regra | Kali volta a acessar normalmente |

---

## 2. VirtualBox e as VMs

### 2.1 Instalar o VirtualBox

Baixei o `.deb` oficial em <https://www.virtualbox.org/wiki/Downloads>.

**Problema que enfrentei:** no Linux Mint 22.3 o codename é `zena`, e o
repositório da Oracle não tem `zena`. Ele só publica para codenames do
Ubuntu. A base do Mint 22 é o Ubuntu 24.04 (`noble`). Solução: baixar o
`.deb` para `noble` e instalar localmente.

```bash
# baixar (exemplo)
curl -L -o ~/Downloads/virtualbox-7.2_noble_amd64.deb \
  "https://download.virtualbox.org/virtualbox/7.2.22/virtualbox-7.2_7.2.22-175245~Ubuntu~noble_amd64.deb"

# instalar
sudo apt install -y ~/Downloads/virtualbox-7.2_noble_amd64.deb
```

Como o **Secure Boot** estava ligado, o instalador gerou uma chave **MOK**
((Machine Owner Key)) e pediu uma senha. Na primeira reinicialização, na
tela azul do MOK Manager: **Enroll MOK → Continue → Yes** e digitei a senha.
Sem isso, os módulos do VirtualBox não carregam.

<p align="center">
  <img src="images/01-secure-boot-mok.png" alt="Prompt de configuração do Secure Boot/MOK" width="760">
  <br>
  <em>O prompt do MOK durante a instalação. Foi aqui que defini a senha que usei no reboot.</em>
</p>

### 2.2 Criar as VMs

Usei **VDI** ((VirtualBox Disk Image)), o formato nativo do VirtualBox, com
**alocação dinâmica**. O disco cresce conforme o uso, em vez de reservar tudo
de uma vez.

| | Kali | Ubuntu Server |
|---|---|---|
| Tipo | Linux / Debian (64-bit) | Linux / Ubuntu (64-bit) |
| RAM | 2 GB | 4 GB (roda Docker + LAMP) |
| vCPU | 2 | 2 |
| Disco | 20 GB | 24 GB |

> O PDF fala ~20 GB. No Ubuntu usei 24 GB porque o SafeLine roda em Docker e
> cresce. Mesmo assim, o instalador do Ubuntu criou a raiz com metade do disco
> e deixou o resto livre no LVM — isso deu problema depois (contado na seção 7).

<p align="center">
  <img src="images/02-virtualbox-disco-vdi.png" alt="Assistente de criação do disco VDI de 20 GB" width="720">
  <br>
  <em>Criação do disco da VM Kali: VDI, 20 GB, alocação dinâmica.</em>
</p>

### 2.3 Rede: bridged

As duas VMs usam **Adapter 1 → Bridged Adapter** na interface física do
host (no meu caso, o cabo `enp4s0`). Assim elas ficam na mesma rede da
casa, se enxergam e têm internet — exatamente como dois computadores
ligados no mesmo switch.

```bash
# dentro das VMs, para descobrir os IPs
ip -4 addr show | grep inet
# ou
ifconfig
```

Resultado:

- Ubuntu: `203.0.113.44`
- Kali: `203.0.113.41`

> **Por que não NAT?** No modo NAT as VMs ficam atrás do VirtualBox e não
> recebem conexões da rede da casa. Para o Kali atacar o Ubuntu pelo IP, e
> para eu acessar o painel do WAF pelo host, o bridged é o caminho.

### 2.4 SSH no Ubuntu

Marquei **Install OpenSSH server** durante a instalação. Assim administro
a VM direto do host, sem ficar alternando janela:

```bash
ssh ubuntu-victim@203.0.113.44
```

---

## 3. Preparar o Ubuntu

Já dentro do Ubuntu (pelo console da VM ou por SSH):

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y net-tools openssl
```

- `apt update` atualiza a **lista** de pacotes; `apt upgrade` instala as
  versões novas.
- `net-tools` fornece o `ifconfig` (o guia usa).
- `openssl` será usado para gerar o certificado depois.

---

## 4. LAMP + DVWA

**LAMP** = **L**inux + **A**pache + **M**ySQL + **P**HP. É a pilha clássica
para rodar aplicações web em PHP.

| Peça | Papel no lab |
|---|---|
| Linux (Ubuntu) | sistema operacional |
| Apache | servidor web que recebe as requisições |
| MySQL | banco de dados do DVWA |
| PHP | linguagem que o DVWA usa para falar com o banco |

### 4.1 Instalar

```bash
sudo apt install -y apache2 php php-mysql mysql-server php-gd php-xml php-mbstring git
```

Adicionei `php-gd`, `php-xml`, `php-mbstring` e `git` para evitar avisos no
DVWA. Conferir:

```bash
apache2 -v | head -1
php -v | head -1
mysql --version
systemctl is-active apache2 mysql
ip -4 addr show | grep inet
```

O `systemctl is-active` deve responder `active` para os dois serviços. Se
não responder, é aí que se olha primeiro.

> **Não rodei** `mysql_secure_installation`. No Ubuntu o root do MySQL usa
> autenticação por socket (`sudo mysql` entra sem senha), e mudar isso só
> atrapalharia os próximos comandos.

### 4.2 Baixar o DVWA

```bash
cd /var/www/html
sudo git clone https://github.com/digininja/DVWA.git
```

`/var/www/html` é o **DocumentRoot** do Apache: tudo que está ali vira URL.
Por isso o DVWA fica em `http://IP/DVWA/`.

### 4.3 Permissões (entendendo 755 e 644)

O guia usa `chown -R www-data:www-data` e `chmod -R 755`. O `chown` está
correto: o Apache executa PHP como `www-data`, então ele precisa ser dono
dos arquivos. Mas `chmod -R 755` deixa **todos** os arquivos executáveis,
o que não é necessário. Fiz assim:

```bash
sudo chown -R www-data:www-data /var/www/html/DVWA
sudo find /var/www/html/DVWA -type d -exec chmod 755 {} \;
sudo find /var/www/html/DVWA -type f -exec chmod 644 {} \;
```

**Por que 755 para diretórios e 644 para arquivos?**

- Um diretório precisa do bit `x` ((execute)) para permitir "entrar" nele
  (listar o conteúdo ou atravessar o caminho).
- Um arquivo PHP só precisa ser **lido** pelo Apache; não precisa ser
  executável.
- **Nunca 777**: isso dá escrita para qualquer usuário do sistema. Como o
  dono é `www-data`, ele já consegue escrever em `hackable/uploads/`, que é
  necessário para o módulo de upload do lab.

### 4.4 Configuração do banco

O PDF mostra a sintaxe antiga (`$DBMS`, `$db`, `$user`...). A versão atual
do DVWA usa um array `$_DVWA[...]`. O `.dist` é só um **template**; o DVWA
ignora o `.dist` e lê o `config.inc.php`, que não vem no Git justamente para
não versionar senha. Criei o arquivo real:

```bash
cd /var/www/html/DVWA/config
sudo cp config.inc.php.dist config.inc.php
```

O padrão do arquivo já usa `db_user = dvwa` e `db_password = p@ssw0rd`.
Para não editar nada, criei o banco com esses dados:

```bash
sudo mysql
```

```sql
CREATE DATABASE dvwa;
CREATE USER 'dvwa'@'localhost' IDENTIFIED BY 'p@ssw0rd';
GRANT ALL PRIVILEGES ON dvwa.* TO 'dvwa'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

- `@'localhost'`: esse usuário só entra localmente.
- `GRANT ... ON dvwa.*`: se o DVWA for comprometido, o estrago fica no banco
  `dvwa` (princípio do menor privilégio).
- `FLUSH PRIVILEGES`: recarrega as permissões em memória.

### 4.5 Inicializar

No navegador: `http://203.0.113.44/DVWA/setup.php` → **Create / Reset
Database**. Depois login com `admin` / `password`.

> O botão de setup **apaga e recria** as tabelas — é o que o aviso do
> config quer dizer.

<p align="center">
  <img src="images/03-dvwa-login-admin.png" alt="DVWA logado como admin" width="760">
  <br>
  <em>DVWA no ar e logado como <code>admin</code>, ainda na porta 80.</em>
</p>

### 4.6 Mudar o Apache para 8080

**Por quê?** O SafeLine vai precisar das portas **80 e 443** para ser o
proxy reverso. Então o DVWA sai da 80 e vai para a 8080.

```bash
sudo sed -i -E 's/^[[:space:]]*Listen[[:space:]]+80[[:space:]]*$/Listen 8080/' /etc/apache2/ports.conf
sudo sed -i 's/<VirtualHost \*:80>/<VirtualHost *:8080>/' /etc/apache2/sites-available/000-default.conf

grep -n "Listen" /etc/apache2/ports.conf
grep -n "VirtualHost" /etc/apache2/sites-available/000-default.conf

sudo apache2ctl configtest
sudo systemctl restart apache2
ss -ltnp | grep -E ':80|:8080'
```

> **Lição:** o primeiro `sed` com `s/^Listen 80$/.../` falhou **em
> silêncio** (provavelmente espaço invisível no fim da linha). A regex com
> `[[:space:]]` é mais tolerante.
>
> `AH00558: Could not reliably determine the server's fully qualified
> domain name` é só aviso cosmético; o `Syntax OK` confirma a config.

Agora o DVWA está em `http://203.0.113.44:8080/DVWA/`.

### 4.7 Tabela extra para treinar SQLi

```bash
sudo mysql
```

```sql
USE dvwa;
CREATE TABLE test_users (
  id INT NOT NULL AUTO_INCREMENT,
  username VARCHAR(50) NOT NULL,
  password VARCHAR(50) NOT NULL,
  PRIMARY KEY (id)
);
INSERT INTO test_users (username, password) VALUES
('alice', 'alice123'),
('bob', 'bob123'),
('admin', 'admin123');
EXIT;
```

Serve de alvo separado para praticar `UNION SELECT` sem mexer na tabela
real do DVWA. É treino, não produção.

---

## 5. Nomes locais: `/etc/hosts`

Nas **duas** VMs (cada máquina tem seu próprio `/etc/hosts`):

```bash
sudo nano /etc/hosts
```

Adicionar:

```text
203.0.113.44  dvwa.local www.dvwa.local
```

No `nano`: `Ctrl+O`, `Enter` para salvar e `Ctrl+X` para sair.

Testar:

```bash
getent hosts www.dvwa.local
ping -c 2 www.dvwa.local
```

**Por que funciona:** o `/etc/nsswitch.conf` resolve primeiro por `files`
(o `/etc/hosts`) e só depois DNS. No Kali, nomes `.local` também podem cair
em mDNS; por isso a entrada no arquivo é a forma garantida.

<p align="center">
  <img src="images/04-kali-hosts-erro.png" alt="Erro de resolução de nome no Kali" width="720">
  <br>
  <em>O erro que aparece quando o <code>/etc/hosts</code> do Kali ainda não tem o domínio.</em>
</p>

---

## 6. Certificado autoassinado

O WAF vai terminar o TLS ((Transport Layer Security)) na 443 e falar HTTP
puro com o Apache na 8080. Para isso ele precisa de um certificado.

```bash
sudo mkdir -p /etc/ssl/dvwa
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/ssl/dvwa/dvwa.key \
  -out /etc/ssl/dvwa/dvwa.crt \
  -subj "/C=BR/ST=SP/L=Sao Paulo/O=HomeLab/OU=Lab/CN=www.dvwa.local" \
  -addext "subjectAltName=DNS:www.dvwa.local,DNS:dvwa.local,IP:203.0.113.44"

sudo chmod 600 /etc/ssl/dvwa/dvwa.key
sudo chmod 644 /etc/ssl/dvwa/dvwa.crt
```

| Flag | Por quê |
|---|---|
| `-x509` | gera certificado direto, não um pedido (CSR) |
| `-nodes` | chave **sem senha**, senão o WAF não consegue usá-la sozinho |
| `-subj` | preenche os dados sem prompt |
| `-addext subjectAltName` | **SAN** ((Subject Alternative Name)), o campo que os navegadores realmente checam |

**Chave x certificado:** o `.crt` é público; o `.key` é segredo (por isso
`600`). Quem tem a chave pode se passar pelo servidor.

**Autoassinado** = `subject` e `issuer` iguais. O navegador avisa, mas o
tráfego é criptografado.

---

## 7. Instalar o SafeLine WAF

### 7.1 Antes

```bash
sudo ss -ltnp | grep -E ':80|:443|:9443'   # deve estar vazio
df -h /                                     # precisa de ~5 GB livres
```

O `ss` mostra quem está escutando em cada porta. Se a 80 ou a 443 já
estiverem ocupadas, o WAF não sobe.

**Problema que enfrentei:** o instalador reclamou de espaço. O Ubuntu tinha
criado a raiz com metade do disco (11 GB de 22 GB) e deixado o resto livre
no LVM ((Logical Volume Manager)). Corrigi assim:

```bash
sudo lvextend -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
sudo resize2fs /dev/ubuntu-vg/ubuntu-lv
df -h /
```

Se o `df` mostrar espaço não particionado no disco, o caminho é
`growpart` → `pvresize` → `lvextend` → `resize2fs`.

<p align="center">
  <img src="images/08-safeline-disco-insuficiente.png" alt="Erro de espaço insuficiente no instalador do SafeLine" width="760">
  <br>
  <em>O erro <code>Insufficient disk capacity of "/data/safeline"</code>: o LVM tinha espaço, mas a raiz não.</em>
</p>

**Snapshot** antes de instalar: `ubuntu-pre-waf`. Snapshot é a máquina do
tempo do VirtualBox — se der ruim, volto em segundos.

### 7.2 Instalação

```bash
bash -c "$(curl -fsSLk https://waf.chaitin.com/release/latest/manager.sh)" -- --en
```

- Menu: **1 (INSTALL)**.
- Docker não instalado: **y**.
- Caminho: **Enter** (padrão `/data/safeline`).
- Docker já instalado numa tentativa anterior: ele vai direto ao menu.

<p align="center">
  <img src="images/05-safeline-instalador.png" alt="Menu inicial do instalador do SafeLine" width="760">
  <br>
  <em>O instalador do SafeLine. A opção <code>1</code> é INSTALL.</em>
</p>

<p align="center">
  <img src="images/06-safeline-docker-prompt.png" alt="Instalador perguntando se pode instalar o Docker" width="760">
  <br>
  <em>Ele detectou que o Docker não estava instalado e perguntou se podia instalar.</em>
</p>

<p align="center">
  <img src="images/07-safeline-caminho.png" alt="Instalador pedindo o caminho de instalação" width="760">
  <br>
  <em>Enter sem digitar nada aceita o padrão <code>/data/safeline</code>.</em>
</p>

No fim ele imprime usuário (`admin`), uma senha gerada e a URL do painel
(`https://203.0.113.44:9443`). **Anotei a senha e troquei depois.**

> **Segurança:** `curl | bash` executa código remoto. Em lab com snapshot,
> ok. Em produção, baixe, leia e confira antes.
>
> Se perder a senha:
> `sudo docker exec safeline-mgt /app/mgt-cli reset-admin --once`

### 7.3 O que subiu

```bash
sudo docker ps --format 'table {{.Names}}\t{{.Status}}'
sudo ss -ltnp | grep -E ':80|:443|:9443'
```

| Container | Papel |
|---|---|
| `safeline-tengine` | proxy (fork do nginx) que escuta 80/443 |
| `safeline-mgt` | painel na 9443 |
| `safeline-detector` | analisa e classifica ataques |
| `safeline-pg` | PostgreSQL (regras e logs) |
| `chaos`, `fvm`, `luigi` | apoio interno |

---

## 8. Publicar o DVWA no WAF

### 8.1 Importar o certificado

O painel roda no **host**, e o arquivo está dentro da **VM**. Copiei:

```bash
scp ubuntu-victim@203.0.113.44:/etc/ssl/dvwa/dvwa.crt ~/Downloads/
```

A chave é `600 root:root`, então o `scp` normal não lê. Usei o sudo da VM:

```bash
ssh ubuntu-victim@203.0.113.44 'sudo -S cat /etc/ssl/dvwa/dvwa.key' > ~/Downloads/dvwa.key
chmod 600 ~/Downloads/dvwa.key
```

No painel: **Certificates → Add** → upload `.crt` e `.key`.

<p align="center">
  <img src="images/10-safeline-certificado-erro-pem.png" alt="Erro de PEM ao digitar o nome do arquivo" width="760">
  <br>
  <em>O erro <code>tls: failed to find any PEM data</code>: eu digitei o nome do arquivo em vez de subir o conteúdo.</em>
</p>

> **Erro que cometi:** digitei o **nome** do arquivo dentro da caixa em vez
> de usar o botão de upload. A caixa espera o **conteúdo PEM**
> (`-----BEGIN CERTIFICATE-----`), não o nome. Use os botões
> **Upload Cert File** e **Upload Key File**.

### 8.2 Criar a aplicação

O `tengine` só abre 80/443 depois que existe aplicação cadastrada.

No painel: **Applications → Add Application**:

| Campo | Valor |
|---|---|
| Domain | `www.dvwa.local` |
| Port | `443` / HTTPS (só uma linha) |
| SSL Cert | o certificado importado |
| Access method | **Reverse Proxy** |
| Upstream | `http://203.0.113.44:8080` |
| Application Name | `DVWA` |

- Upstream **sem path** e **sem barra final**.
- `http`, não `https` (WAF→DVWA é HTTP puro).
- Só 443: o guia manda remover a 80.

<p align="center">
  <img src="images/09-safeline-add-application.png" alt="Formulário Add Application do SafeLine" width="720">
  <br>
  <em>Cadastro da aplicação: domínio, 443/HTTPS, Reverse Proxy e upstream na 8080.</em>
</p>

Depois: `sudo ss -ltnp | grep :443` deve mostrar o `nginx`/tengine.

### 8.3 Testar

```bash
# do Kali
curl -k -I https://www.dvwa.local/
curl -k -I https://203.0.113.44/
```

Esperado: `200`. A resposta traz `Set-Cookie: sl-session=...` (cookie do
WAF) e **não** traz o header `Server` do Apache — o WAF removeu.

<p align="center">
  <img src="images/11-kali-curl-200.png" alt="curl -I mostrando 200 OK e cookie sl-session" width="760">
  <br>
  <em>Os dois acessos retornando <code>200 OK</code> e o cookie <code>sl-session</code> do WAF.</em>
</p>

---

## 9. Ataques e defesas

### 9.1 SQL Injection (baseline x protegido)

No DVWA nível **low**, a consulta é montada assim:

```sql
SELECT first_name, last_name FROM users WHERE user_id = '$id';
```

Payload:

```text
1' OR '1'='1
```

Vira:

```sql
... WHERE user_id = '1' OR '1'='1';
```

`'1'='1'` é sempre verdadeiro → retorna **todos** os usuários. Isso é SQLi
((SQL Injection)).

<p align="center">
  <img src="images/12-dvwa-sqli-payload.png" alt="Tela de SQL Injection do DVWA com o payload digitado" width="720">
  <br>
  <em>O payload digitado no DVWA, acessando direto a 8080 (sem WAF).</em>
</p>

**Sem WAF (direto):**

```text
http://203.0.113.44:8080/DVWA/vulnerabilities/sqli/
```

→ lista todos os usuários. Vulnerabilidade confirmada.

**Com WAF:**

```text
https://www.dvwa.local/DVWA/vulnerabilities/sqli/
```

→ o WAF barra a requisição. O painel mostrou **BLK TD: 1** (1 requisição
bloqueada no dia), e o evento fica em **Attacks** / **Access Log**,
dependendo do filtro de período.

<p align="center">
  <img src="images/14-safeline-dashboard-bloqueio.png" alt="Detalhe da aplicação DVWA no SafeLine com RQST 21 e BLK 1" width="900">
  <br>
  <em>O painel da aplicação: <code>RQST TD: 21</code>, <code>BLK TD: 1</code> e o modo "Attacks will be blocked".</em>
</p>

> **Atenção:** a versão atual do DVWA vem com nível padrão
> **`impossible`** (não `low`). Se não mudar em *DVWA Security*, o teste
> não funciona. Também vale testar `1` antes do payload, para separar
> "app quebrada" de "ataque".
>
> No meu teste a aba **Attacks** não mostrou um evento classificado logo de
> cara. Isso pode acontecer por filtro de período, ou porque o bloqueio veio
> do controle de volume/anti-bot em vez do detector de assinatura. O
> contador **BLK** e o `Access Log` são a fonte mais confiável para saber
> se a requisição foi barrada.

### 9.2 HTTP Flood (rate limit)

**Conceito:** *rate limiting* — limitar quantas requisições um IP pode fazer
em uma janela de tempo. Sem isso, um atacante derruba o serviço por volume,
mesmo sem explorar falha nenhuma.

Painel → `Applications → DVWA → Security → HTTP FLOOD` →
**Rate Limiting: CUSTOMIZE** → ligar **Basic Access Limit** → **EDIT** e
baixar o limite (ex.: 20 requisições / 10 s).

<p align="center">
  <img src="images/15-safeline-http-flood.png" alt="Configuração de HTTP Flood do SafeLine" width="820">
  <br>
  <em>As três opções: Access Limiting (volume), Attack Limiting (ataques) e Error Limiting (403/404).</em>
</p>

Teste do Kali:

```bash
seq 1 200 | xargs -P 30 -n 1 curl -sk -m 3 --connect-timeout 2 -o /dev/null \
  -w "%{http_code}\n" https://www.dvwa.local/DVWA/login.php
```

| Parte | Significado |
|---|---|
| `seq 1 200` | gera 200 números |
| `xargs -P 30` | até 30 execuções em paralelo |
| `-n 1` | uma execução por linha |
| `-m 3` | timeout total de 3 s |
| `--connect-timeout 2` | timeout de conexão |
| `-w "%{http_code}\n"` | imprime só o código HTTP |

O `xargs` transforma cada linha em uma execução do `curl`; com `-P 30`, até
30 ficam "em voo" ao mesmo tempo. Não é uma taxa fixa de 30 req/s: a taxa
real depende da latência de cada resposta.

Depois do limite: **challenge anti-bot**. Para contar os códigos:

```bash
... | sort | uniq -c
```

> **Lição:** `sort` só imprime no fim; se algo travar, a tela fica vazia.
> Por isso sempre use `-m`/`--connect-timeout` em flood.
>
> **Lição 2:** se você não colocar timeout, uma conexão presa pode segurar
> o `xargs` inteiro por minutos.

Os outros limites do menu:

- **Attack Limiting**: bane o IP que acumula bloqueios de ataque.
- **Error Limiting**: bane o IP que gera muitos 403/404 (cuidado com
  scanners).
- **Waiting Room**: enfileira em picos.

### 9.3 Auth (login na borda)

`Auth` → criar autenticação → `Applications → DVWA → Security` → **AUTH**.

Com isso, qualquer request sem sessão autenticada recebe **467**. Foi o
que aconteceu quando eu desliguei e testei: `curl` não faz login, então
não passa. No navegador, o WAF mostra a tela de login **antes** do DVWA.

<p align="center">
  <img src="images/19-kali-467.png" alt="curl retornando 467 e depois 302" width="720">
  <br>
  <em>O <code>467</code> do WAF (auth) e, depois de desligar o AUTH, o <code>302</code> do próprio DVWA.</em>
</p>

### 9.4 Deny por IP

`Allow & Deny` mostra **EVENTS/LOGS** (histórico). Para criar regra:
**CUSTOM RULES → Add rules**:

<p align="center">
  <img src="images/16-safeline-allow-deny-eventos.png" alt="Tela de eventos do Allow & Deny, vazia" width="900">
  <br>
  <em>A tela de EVENTS começa vazia; as regras ficam em <code>CUSTOM RULES</code>, no canto superior direito.</em>
</p>

| Campo | Valor |
|---|---|
| Tipo | **Deny Rule** |
| Name | `Block Kali` |
| Insert Position | `First` |
| Match Target | `Source IP` |
| Operator | `Equals` |
| Content | IP do Kali (`203.0.113.41`) |

<p align="center">
  <img src="images/17-safeline-add-deny-rule.png" alt="Formulário de criação de Deny Rule" width="820">
  <br>
  <em>Marque <strong>Deny Rule</strong>, use <code>Source IP</code> e o IP do Kali.</em>
</p>

Testar do Kali:

```bash
curl -sk -o /dev/null -w "%{http_code}\n" https://www.dvwa.local/DVWA/
```

→ **403**.

O evento aparece em `Allow & Deny → EVENTS` com IP, URL, hit count e até
o request completo (`User-Agent: curl/...`). Detalhe interessante:
**JA4 fingerprint**, que identifica o cliente pelo handshake TLS, não só
pelo User-Agent.

<p align="center">
  <img src="images/18-safeline-deny-evento.png" alt="Evento da Deny Rule mostrando IP, URL e JA4" width="820">
  <br>
  <em>O evento do bloqueio: IP <code>203.0.113.41</code>, URL, JA4 fingerprint e o request completo.</em>
</p>

> Remover a regra depois do teste, senão o Kali fica bloqueado e atrapalha
> os próximos passos.

---

## 10. Códigos HTTP do SafeLine

O WAF usa códigos próprios (não são do Apache):

| Código | Significado |
|---|---|
| 200 | passou e o upstream respondeu |
| 302 | upstream redirecionou (ex.: DVWA → login) |
| 403 | bloqueado por ataque ou deny rule |
| 429 | rate limit: IP banido |
| 465 | waiting room |
| 466 | manutenção |
| **467** | **página de autenticação** (Auth ligado) |
| 468 | anti-bot challenge |

Saber diferenciar isso evita diagnosticar errado: `467` não é bug do DVWA,
é o WAF pedindo login; `403` é bloqueio; `429` é castigo por volume.

<p align="center">
  <img src="images/20-kali-302-login.png" alt="curl mostrando 302 no DVWA e 200 no login.php" width="720">
  <br>
  <em>Depois de desligar o AUTH: <code>302</code> em <code>/DVWA/</code> e <code>200</code> em <code>login.php</code>.</em>
</p>

---

## 11. Problemas que enfrentei (e a solução)

| Problema | Causa | Solução |
|---|---|---|
| `404 Release` no repo da Oracle | Mint usa `zena`, Oracle só publica Ubuntu | baixar `.deb` `noble` |
| `apt-key is deprecated` | chave no `trusted.gpg` | usar `.deb` local; remover repo/chave |
| `sed` do `Listen 80` não alterou | espaço invisível na linha | regex com `[[:space:]]` |
| `AH00558` no Apache | sem `ServerName` | cosmético; opcional `ServerName localhost` |
| Instalador: "Insufficient disk capacity" | raiz LVM com metade do disco | `lvextend` + `resize2fs` |
| `scp` da chave: Permission denied | `.key` é `600 root:root` | `ssh ... 'sudo -S cat ...' > local` |
| `failed to find any PEM data` | digitei nome do arquivo | upload do `.crt`/`.key` (ou colar PEM) |
| DVWA 500 no SQLi | nível errado / payload digitado errado | conferir nível e testar `1` antes |
| `467` no lugar de `200` | AUTH ligado no WAF | desligar AUTH ou autenticar |
| Flood "não responde nada" | sem timeout + `sort` segurando a saída | `-m`/`--connect-timeout` e testar sem `sort` |

<p align="center">
  <img src="images/13-dvwa-erro-500.png" alt="Erro 500 do DVWA no navegador" width="720">
  <br>
  <em>O 500 que apareceu quando digitei o payload errado. O log do Apache é que dá a causa real.</em>
</p>

### Como eu depuro um 500

1. Reproduzo o erro no navegador.
2. No Ubuntu, olho o log:

```bash
sudo tail -n 50 /var/log/apache2/error.log
```

3. Separo "aplicação quebrada" de "ataque bloqueado":
   - `1` → deve retornar o admin;
   - `1' OR '1'='1` → deve retornar todos no nível `low`.

---

## 12. Checklist final

- [x] VirtualBox instalado (com MOK/Secure Boot resolvido)
- [x] Kali e Ubuntu em bridged, na mesma rede
- [x] Ubuntu com SSH
- [x] LAMP funcionando
- [x] DVWA em `:8080`
- [x] `/etc/hosts` nas duas VMs
- [x] Certificado autoassinado
- [x] SafeLine instalado (80/443/9443)
- [x] Aplicação publicada com certificado e upstream
- [x] SQLi bloqueado
- [x] Rate limit testado
- [x] Auth testado
- [x] Deny por IP testado
- [x] Snapshot `lab-final`
- [x] Regras de teste removidas (deny rule, auth, rate limit customizado)

Snapshot final no VirtualBox: **`lab-final`**.

> **O que significa "regras de teste desligadas":** durante os testes eu criei
> controles temporários: a deny rule `Block Kali`, o AUTH na borda e um rate
> limit bem baixo no HTTP Flood. Se eles ficam ligados, o Kali continua
> recebendo `403`/`467` e o lab deixa de se comportar como o setup normal.
> Por isso, no fim eu removi a deny rule, desliguei o AUTH e devolvi o rate
> limit ao padrão.

> **Por que snapshot?** Ele salva o estado da VM (disco + memória) e permite
> voltar exatamente para "tudo funcionando" depois de qualquer experimento.

---

## 13. O que eu levo para entrevista

> "Montei um home lab com Kali e Ubuntu Server em rede bridged. Publiquei
> o DVWA atrás do SafeLine WAF como proxy reverso com TLS autoassinado,
> movendo o backend para a 8080. Simulei SQL Injection, validei o bloqueio
> e analisei os logs. Configurei rate limiting, autenticação na borda e
> deny por IP, testando cada controle com requisições HTTP."

Conceitos para citar: **proxy reverso, TLS termination, WAF, SQLi,
rate limiting, allow/deny list, análise de logs, Purple Team**.

### O que cada camada faz

| Camada | Exemplo no lab |
|---|---|
| Aplicação | DVWA vulnerável a SQLi |
| Transporte | TLS com certificado autoassinado |
| Proxy | WAF na frente, backend em 8080 |
| Detecção | assinatura de SQLi + logs |
| Controle de volume | rate limiting / anti-bot |
| Controle de acesso | allow/deny por IP |

### Comandos que mais usei

```bash
# rede
ip -4 addr show | grep inet
getent hosts www.dvwa.local

# serviços
systemctl is-active apache2 mysql
sudo ss -ltnp | grep -E ':443|:8080|:9443'
sudo docker ps --format 'table {{.Names}}\t{{.Status}}'

# logs
sudo tail -n 50 /var/log/apache2/error.log

# teste rápido do WAF
curl -sk -o /dev/null -w "%{http_code}\n" https://www.dvwa.local/DVWA/
curl -k -I https://www.dvwa.local/
```

---

## 14. Próximos passos

- PortSwigger Web Security Academy (web, grátis)
- TryHackMe (trilhas guiadas)
- OWASP Juice Shop (outro alvo)
- OWASP Top 10 (vocabulário)
- Automatizar: script de login + ataque com `curl` ou Playwright

---

## 15. Glossário rápido

| Sigla | Significado |
|---|---|
| **WAF** | Web Application Firewall (firewall de aplicação web) |
| **DVWA** | Damn Vulnerable Web Application |
| **LAMP** | Linux, Apache, MySQL, PHP |
| **SQLi** | SQL Injection (injeção de SQL) |
| **XSS** | Cross-Site Scripting |
| **TLS** | Transport Layer Security |
| **SAN** | Subject Alternative Name |
| **MOK** | Machine Owner Key |
| **LVM** | Logical Volume Manager |
| **RPS** | Requests per Second (requisições por segundo) |
| **CSRF** | Cross-Site Request Forgery |
| **JA4** | fingerprint do cliente TLS (identifica o "jeito" de negociar TLS) |
| **SOC** | Security Operations Center |
| **Purple Team** | Red + Blue trabalhando juntos |

---

## 16. Ética

Todo o lab foi feito em máquinas **minhas**, em rede **minha**, com alvos
**de propósito vulneráveis** (DVWA). Ataque real sem autorização é crime.
O hábito de checar autorização antes de testar é o que separa um teste de
segurança de um incidente.

---

### Créditos

Baseado no guia de **Royden Rebello (TheSocialDork)** e na documentação do
SafeLine. Documento escrito por mim, durante o lab, para consolidar o
aprendizado. As imagens são prints do meu próprio ambiente.
