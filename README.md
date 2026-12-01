# Домашнее задание к занятию «Уязвимости и атаки на информационные системы» - Солдатов Дмитрий

## Задание 1

**Сканирование Metasploitable с помощью nmap:**
<img width="748" height="534" alt="image" src="https://github.com/user-attachments/assets/7061fafd-d30b-48d7-a7ec-0b2d238e87da" />

**Какие сетевые службы в ней разрешены:**
21/tcp (ftp), 22/tcp (ssh), 23/tcp (telnet), 25/tcp (smtp), 53/tcp (domain), 80/tcp (http), 111/tcp (rpcbind), 139/tcp, 445/tcp (netbios-ssn), 512/tcp (exec), 513/tcp (login), 514/tcp (shell), 1099/tcp (java-rmi), 1524/tcp (bindshell), 2049/tcp (nfs), 2121/tcp (ftp), 3306/tcp (mysql), 5432/tcp (postgresql), 5900/tcp (vnc), 6000/tcp (x11), 6667/tcp (irc), 8009/tcp (ajp13), 8180/tcp (http).

**Обнаруженные уязвимости (3 шт.):**

1.  **vsftpd 2.3.4 — Backdoor Command Execution (CVE-2011-2523)**
    *   Ссылка: [https://www.exploit-db.com/exploits/17491](https://www.exploit-db.com/exploits/17491)
2.  **UnrealIRCd 3.2.8.1 — Backdoor Command Execution (CVE-2010-2075)**
    *   Ссылка: [https://www.exploit-db.com/exploits/16922](https://www.exploit-db.com/exploits/16922)
3.  **Samba 3.X — Username Map Script Command Injection (CVE-2007-2447)**
    *   Ссылка: [https://www.exploit-db.com/exploits/16320](https://www.exploit-db.com/exploits/16320)

---

## Задание 2

**Скриншоты из Wireshark:**

**1. SYN-сканирование:**
<img width="1364" height="641" alt="image" src="https://github.com/user-attachments/assets/9a84f336-9639-42ed-b8d4-8c0077568673" />

**2. FIN-сканирование:**
<img width="1365" height="646" alt="image" src="https://github.com/user-attachments/assets/0ca9f85c-a470-4ca5-b5ce-16de6bb0842a" />

**3. Xmas-сканирование:**
<img width="964" height="630" alt="image" src="https://github.com/user-attachments/assets/4d07345a-66fa-4ed5-bcae-352ec44eda0a" />

**4. UDP-сканирование:**
<img width="963" height="627" alt="image" src="https://github.com/user-attachments/assets/c4d94ba9-f472-4a1d-9d9a-50e9ed369ef9" />


**Чем отличаются эти режимы сканирования с точки зрения сетевого трафика:**
- **SYN:** Отправляется TCP-пакет с флагом SYN. Это «полуоткрытое» сканирование, соединение не устанавливается до конца (сбрасывается через RST).
- **FIN:** Отправляется пакет с флагом FIN. Рассчитано на то, что открытые порты проигнорируют пакет, а закрытые — ответят RST.
- **Xmas:** Отправляется пакет с флагами FIN, PSH, URG. Логика ответа такая же, как у FIN.
- **UDP:** Отправляются UDP-пакеты. Нет установки соединения, ответ зависит от конкретной службы или ICMP-сообщений.

**Как отвечает сервер:**
- **На SYN:** Открытый порт отвечает `SYN+ACK`, закрытый — `RST+ACK`. Это самый надёжный метод.
- **На FIN и Xmas:** Открытый порт не отвечает (пакет отбрасывается), закрытый порт отвечает `RST`. Этот метод может обходить некоторые IDS.
- **На UDP:** Если порт открыт и служба активна, приходит UDP-ответ. Если порт закрыт, сервер присылает ICMP-сообщение `port unreachable`.
