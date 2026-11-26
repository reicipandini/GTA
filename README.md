# 🚚 GTA — Gestão de Transporte e Automação Logística

> Sistema completo de automação logística e controle de notas de transporte (virtuais e físicas), integrando **IoT (ESP32 + RFID)** ao desenvolvimento web — projeto desenvolvido e apresentado no **Mundo SENAI 2026**! 🏆🚀

---

## 🎯 Sobre o Projeto

O **GTA** nasceu com o objetivo de modernizar e automatizar o fluxo de expedição, rastreamento e conferência de cargas. Unindo o mundo físico (hardware e sensores) ao software, o sistema permite o controle eficiente de notas de transporte, garantindo agilidade e rastreabilidade desde a emissão até a entrega.

* **📦 Pacote Completo:** Este repositório contém o arquivo compactado (`.zip`) com toda a estrutura do código-fonte do projeto (código embarcado do microcontrolador + sistema web e banco de dados) utilizado na apresentação oficial do **Mundo SENAI 2026**.

---

## 🛠️ Tecnologias Utilizadas

![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=c%2B%2B&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

* **Hardware & IoT:** Microcontrolador **ESP32**, módulo leitor **RFID (MFRC522)**, tags/cartões RFID e programação embarcada em **C++**.
* **Back-end & Banco de Dados:** **PHP** e **MySQL/MariaDB** para processamento das requisições vindas do ESP32 e armazenamento das notas.
* **Front-end:** **HTML5, CSS3 e JavaScript** para o painel de gerenciamento, emissão e consulta.

---

## 🌟 Principais Funcionalidades

* **📡 Identificação por RFID (IoT):** Leitura automática de tags associadas às cargas ou motoristas através do ESP32, enviando os dados em tempo real via Wi-Fi para o servidor.
* **🧾 Gestão de Notas de Transporte (Virtuais e Físicas):**
  * **Notas Virtuais:** Registro digital instantâneo no sistema com histórico de movimentação e status da carga.
  * **Notas Físicas:** Geração de comprovantes/notas formatadas prontas para impressão e acompanhamento físico durante o transporte.
* **🔄 Integração Hardware + Software:** Comunicação direta entre os sensores físicos na linha/portaria e o banco de dados do sistema web.

---

## 💻 Como Utilizar o Projeto (Arquivo `.zip` & `localhost`)

Como o sistema integra comunicação com servidor local e banco de dados:

1. **Baixe e Extraia:** Faça o download do arquivo `.zip` disponível neste repositório e extraia os arquivos.
2. **Servidor Local (`localhost`):** Coloque a pasta do sistema web dentro do seu servidor local (como **Laragon** ou **XAMPP**) e inicie o **Apache** e o **MySQL**.
3. **Banco de Dados:** Importe o arquivo `.sql` incluso no pacote através do **phpMyAdmin** (`http://localhost/phpmyadmin`).
4. **Firmware IoT (ESP32):** Abra o código do microcontrolador na **Arduino IDE** ou **PlatformIO**, configure o SSID/senha da sua rede Wi-Fi e o IP do seu servidor `localhost`, e faça o upload para o ESP32.
5. **Execução:** Acesse `http://localhost/GTA` (ou o nome da pasta extraída) no navegador e teste a leitura das tags RFID!

---

## 💡 Próximos Passos & Evoluções

* ☁️ Migrar o servidor web e o banco de dados para uma hospedagem em nuvem, permitindo acesso remoto de qualquer filial ou dispositivo móvel.
* 📱 Criar um aplicativo ou página responsiva com leitura de QR Code para motoristas validarem entregas em campo.
* 📊 Adicionar dashboard analítico com tempo médio de transporte e indicadores logísticos (KPIs).

---

<p align="center">
  ⭐ <b>Projeto apresentado no Mundo SENAI 2026 — Se curtiu a integração entre IoT e Gestão Logística, deixe sua estrela no repositório!</b> 🚚💨
</p>
