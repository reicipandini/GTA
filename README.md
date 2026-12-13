<div align="center">

<img src="docs/img/banner.svg" alt="GTA TECH — Guia de Trânsito Animal digital" width="100%"/>

<br/>

![PHP](https://img.shields.io/badge/PHP-8.2-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Apache](https://img.shields.io/badge/Apache-2.4-D22128?style=for-the-badge&logo=apache&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-servidor_local-C51A4A?style=for-the-badge&logo=raspberrypi&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-instal%C3%A1vel-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white)
![SENAI](https://img.shields.io/badge/SENAI-SC_Videira-003087?style=for-the-badge)

### Do produtor ao destino, sem papel e sem perder o rastro.

**GTA TECH** é um sistema web (e app instalável no celular) para **emitir, acompanhar e dar baixa em notas de transporte animal**, com controle por perfil de usuário, geração de PDF e hospedagem própria em um **Raspberry Pi**.

[Sobre](#-sobre-o-projeto) •
[Funcionalidades](#-funcionalidades) •
[Telas](#-telas) •
[Como funciona](#-como-funciona) •
[Instalação](#-instalação) •
[Segurança](#-segurança) •
[Roadmap](#-roadmap)

</div>

---

## 📌 Sobre o projeto

O transporte de animais exige documentação: quem enviou, quem transportou, quantos animais, para onde foram e se chegaram. Em papel, isso se perde, se rasura e demora para conferir.

O **GTA TECH** (nascido como *Notas SENAI*) digitaliza esse fluxo inteiro:

- o **produtor** emite a nota de transporte;
- o **motorista** é vinculado à nota, com placa e dados da carga;
- o **destinatário** (propriedade ou frigorífico) dá **baixa** confirmando o que recebeu;
- o **administrador** enxerga tudo, corrige status e gerencia cadastros;
- qualquer um com permissão baixa o **PDF** da nota (ou de um lote delas).

> Projeto desenvolvido no **Curso Técnico em Desenvolvimento de Sistemas — SENAI SC, unidade Videira**, e hospedado em um servidor próprio (Raspberry Pi) dentro do portal **Mundo SENAI 2026**, ao lado do projeto **GTA Digital**.

## ✨ Funcionalidades

| | Recurso | O que faz |
|---|---|---|
| 🔐 | **Login por e-mail e senha** | Acesso individual, com recuperação de senha por e-mail ("esqueci minha senha"). |
| 👥 | **5 perfis de usuário** | `admin`, `produtor`, `motorista`, `destinatario` e `trabalhador`, cada um vendo e fazendo só o que lhe cabe. |
| 🧾 | **Emissão de notas** | Origem (produtor/UEP), destino, espécie, quantidade, finalidade, data de saída, placa, motorista e validade. |
| 🔢 | **Numeração oficial** | Número automático no formato **ANO/SEQUÊNCIA**, sem repetição (chave única no banco). |
| 🚚 | **Acompanhamento por status** | `rascunho → emitida → em trânsito → entregue → concluída` (ou `cancelada`). |
| ✅ | **Baixa no destino** | O destinatário registra data/hora, **quantidade realmente recebida** e observações. |
| 📄 | **PDF da nota e PDF em lote** | Gera o documento individual ou até **100 notas de uma vez**. |
| 📑 | **Duplicar nota** | Reaproveita uma nota anterior para emitir outra em segundos. |
| 🗂️ | **Cadastros** | Produtores e destinatários, com CPF/CNPJ, código oficial e localização. |
| 🚛 | **Motoristas** | Cadastro de motoristas vinculado a um usuário já existente (sem duplicar login). |
| 🛠️ | **Gestão de usuários** | O administrador cria usuários, escolhe o perfil e **troca senhas** de produtores. Sem cadastro público. |
| 📱 | **App no celular (PWA)** | Instala na tela inicial, abre em tela cheia e mostra uma página amigável quando está sem internet. |
| 🐄 | **Pesagem e abate** | Estrutura no banco para pesagem de lotes (peso médio automático) e controle de abate em frigorífico. |

## 🖼️ Telas

> 📸 **Troque os arquivos de `docs/img/` por prints reais do sistema** (mesmo nome, 1280×720) e esta seção se atualiza sozinha.

<table>
  <tr>
    <td align="center"><b>Login</b><br/><img src="docs/img/login.png" alt="Tela de login" width="100%"/></td>
    <td align="center"><b>Painel</b><br/><img src="docs/img/dashboard.png" alt="Painel do sistema" width="100%"/></td>
  </tr>
  <tr>
    <td align="center"><b>Emissão de nota</b><br/><img src="docs/img/nota.png" alt="Formulário de emissão de nota" width="100%"/></td>
    <td align="center"><b>PDF da nota</b><br/><img src="docs/img/pdf.png" alt="PDF gerado da nota" width="100%"/></td>
  </tr>
</table>

## 🧠 Como funciona

### Perfis e permissões

| Ação | admin | produtor | destinatário | motorista | trabalhador |
|---|:-:|:-:|:-:|:-:|:-:|
| Ver notas e baixar PDF | ✅ | ✅ | ✅ | ✅ | ✅ |
| Emitir, duplicar e excluir nota | ✅ | ✅ | — | — | — |
| Dar **baixa** (recebimento) | ✅ | — | ✅ | — | — |
| Alterar status de qualquer nota | ✅ | — | — | — | — |
| Cadastros, motoristas e usuários | ✅ | — | — | — | — |

### Ciclo de vida da nota

```mermaid
stateDiagram-v2
    [*] --> rascunho
    rascunho --> emitida: emitir
    emitida --> em_transito: saída do caminhão
    em_transito --> entregue: chegada ao destino
    entregue --> concluida: baixa registrada
    rascunho --> cancelada
    emitida --> cancelada
    concluida --> [*]
    cancelada --> [*]
```

### Arquitetura em produção

```mermaid
flowchart LR
    A["📱 Celular / 💻 PC<br/>navegador ou PWA"] -->|HTTP| B
    subgraph RPI["🍓 Raspberry Pi (rede própria)"]
        B["🐳 servidor_apache<br/>Apache + PHP 8.2"] -->|PDO| C[("🐳 banco_mysql<br/>MySQL 8")]
        D["🐳 phpMyAdmin"] --> C
    end
    B --> E["📄 dompdf<br/>gera os PDFs"]
    B -.->|opcional| F["✉️ SMTP<br/>recuperar senha"]
```

### Modelo de dados

```mermaid
erDiagram
    USUARIOS ||--o{ NOTAS : "cria"
    USUARIOS ||--o{ RECUPERACAO_SENHA : "solicita"
    PRODUTORES ||--o{ NOTAS : "origem"
    DESTINATARIOS ||--o{ NOTAS : "destino"
    MOTORISTAS ||--o{ NOTAS : "transporta"
    NOTAS ||--o{ NOTA_FOTOS : "anexos"
    NOTAS ||--o{ ANIMAIS_PESAGEM : "pesagem"
    NOTAS ||--o{ ABATES : "entrada no abate"
    DESTINATARIOS ||--o{ ABATES : "frigorífico"
    USUARIOS {
        int id PK
        string email UK
        string senha_hash
        enum perfil
    }
    NOTAS {
        int id PK
        smallint numero_ano
        int numero_seq
        enum status
        enum tipo_operacao
        string placa
        int quantidade
        datetime recebida_em
    }
```

## 🧰 Tecnologias

| Camada | Tecnologia |
|---|---|
| Back-end | PHP 8.2 (MVC próprio: *Controllers*, *Models*, *Views*, *Helpers*) |
| Banco de dados | MySQL 8 / MariaDB, acesso via **PDO** |
| PDF | [dompdf](https://github.com/dompdf/dompdf) 3 (via Composer) |
| Front-end | HTML, CSS e JavaScript puros, layout responsivo nas cores SENAI (`#003087` e `#F47920`) |
| PWA | `manifest.webmanifest` + *service worker* (cache do visual e página offline) |
| Servidor | Apache 2.4 em **Docker Compose**, rodando em um **Raspberry Pi** |

## 🗂️ Estrutura do projeto

```text
notas-senai-app-docker/
├── app/
│   ├── Controllers/   # Auth, Dashboard, Nota, Cadastro, Motorista, Usuario
│   ├── Models/        # Nota, Usuario, Motorista, Cadastro
│   └── Helpers/       # Helper (sessão, CSRF, permissões) e Mailer
├── config/            # database.php e mail.php
├── public/            # ÚNICA pasta exposta na web
│   ├── index.php      # roteador (?r=login, ?r=notas, ...)
│   ├── assets/        # css, js, ícones e imagens
│   ├── manifest.webmanifest
│   └── sw.js          # service worker (PWA)
├── views/             # telas: auth, dashboard, notas, cadastros, motoristas, usuarios
├── scripts/           # testar_email.php
├── storage/           # logs de e-mail (precisa de permissão de escrita)
├── database.sql       # banco completo, pronto para importar
└── composer.json
```

## 🚀 Instalação

### Opção 1: rodar na sua máquina (teste rápido)

Pré-requisitos: **PHP 8.1+** (com `pdo_mysql`, `gd`, `mbstring`, `dom`), **MySQL/MariaDB** e **Composer**.

```bash
# 1. clonar
git clone https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git
cd SEU-REPOSITORIO

# 2. dependências (dompdf)
composer install

# 3. criar o banco e as tabelas
mysql -u root -p < database.sql

# 4. ajustar usuário/senha do banco
nano config/database.php

# 5. subir o servidor embutido do PHP
php -S localhost:8000 -t public
```

Abra **http://localhost:8000** e faça login.

### Opção 2: servidor próprio (Raspberry Pi + Docker)

O projeto roda em um Apache com PHP em container, ao lado de um container MySQL. Resumo do que é preciso:

1. Colocar a pasta do projeto no servidor, por exemplo em `/servidor-web/gtatech/notas-senai-app-docker/`.
2. Criar o banco e um usuário **só para este app** (`instalar.sh` faz isso e grava a senha em `config/database.php`):
   ```bash
   sudo bash instalar.sh
   ```
3. Apontar o Apache direto para `public/`, assim `app/`, `config/` e `vendor/` ficam fora da web:
   ```apache
   Alias /gtatech/notas-senai-app-docker /var/www/html/gtatech/notas-senai-app-docker/public

   <Directory /var/www/html/gtatech/notas-senai-app-docker/public>
       Options -Indexes +FollowSymLinks
       AllowOverride All
       Require all granted
       DirectoryIndex index.php
   </Directory>
   ```
   > Declare esse `Alias` **antes** de qualquer `Alias /gtatech` mais genérico.
4. Reconstruir o container web:
   ```bash
   docker compose up -d --build web
   ```
5. Acessar `http://servidor.local/gtatech/notas-senai-app-docker/`.

### Variáveis e configurações

| Arquivo | Para que serve |
|---|---|
| `config/database.php` | Host, banco, usuário e senha (aceita as variáveis `NOTAS_DB_HOST`, `NOTAS_DB_NAME`, `NOTAS_DB_USER` e `NOTAS_DB_PASS`). |
| `config/mail.php` | SMTP e `url_base` para o e-mail de recuperação de senha. Precisa de internet. |
| `public/sw.js` | Aumente `VERSAO` ao publicar um visual novo, para renovar o cache do app. |

### Instalar como app no celular

- **Android / Chrome:** menu ⋮ → *Instalar app*.
- **iPhone / Safari:** *Compartilhar* → *Adicionar à Tela de Início*.

> O botão de instalar só aparece em **HTTPS** (ou em `localhost`). Em `http://IP` o sistema funciona normalmente, só não oferece a instalação.

### Primeiro acesso

O sistema não tem cadastro público. Crie o primeiro administrador direto no banco (troque o e-mail) e depois cadastre os demais pela tela **Usuários**:

```sql
UPDATE usuarios SET perfil = 'admin' WHERE email = 'seu@email.com';
```

## 🔒 Segurança

- Senhas guardadas com **hash** (`password_hash` / `password_verify`), nunca em texto puro.
- **Token CSRF** nos formulários e `session_regenerate_id` no login.
- Consultas ao banco com **PDO e *prepared statements*** (proteção contra SQL Injection).
- Saída escapada com `htmlspecialchars` (proteção contra XSS).
- **Controle de acesso por perfil** em cada rota (`admin`, `emissor`, `baixa`, `logado`).
- Apenas `public/` fica exposta na web; `app/`, `config/`, `vendor/` e `database.sql` ficam fora do alcance do navegador.
- Banco de dados **sem porta aberta** para a rede: só o container do app conversa com ele.

## 🗺️ Roadmap

- [x] Emissão, acompanhamento e baixa de notas
- [x] PDF individual e em lote
- [x] Perfis de usuário e recuperação de senha
- [x] App instalável (PWA) e hospedagem em Raspberry Pi
- [ ] HTTPS no servidor local (instalação do app em qualquer celular)
- [ ] Telas para pesagem de lotes e controle de abate (tabelas já existem)
- [ ] Integração com leitura **RFID / ESP32**
- [ ] Relatórios e gráficos no painel
- [ ] Backup automático do banco

## 👨‍💻 Autor

**Reici Pandini** — Curso Técnico em Desenvolvimento de Sistemas, **SENAI SC · Videira**.

<!-- Adicione aqui os colegas da equipe, se houver:
- **Nome Sobrenome** — [@usuario](https://github.com/usuario)
-->

## 📄 Licença

Projeto acadêmico desenvolvido no SENAI. Defina a licença antes de abrir o código para uso externo (por exemplo, [MIT](https://choosealicense.com/licenses/mit/)).

---

<div align="center">

Feito com ☕, PHP e muita estrada. 🐄🚚

<img src="docs/img/logo-senai.png" alt="SENAI" height="42"/>

</div>
