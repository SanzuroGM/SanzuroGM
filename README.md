[<div align="center">

# Sanzuro

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=17&pause=1200&color=8A2BE2&center=true&vCenter=true&width=620&lines=Purple+Team+%7C+Detection+Engineering;Offensive+Security+%2B+Defensive+Operations;Python+%7C+Linux+%2C+SIEM" alt="Purple Team" />

![Purple Team](https://img.shields.io/badge/Purple_Team-Security-4B0082?style=for-the-badge&labelColor=1A1026)
![Detection Engineering](https://img.shields.io/badge/Detection-Engineering-5B2C8D?style=for-the-badge)
![Offensive](https://img.shields.io/badge/Offensive-Security-4B0082?style=for-the-badge)

[![Writeups](https://img.shields.io/badge/Репозиторий_отчётов-writeup--repo-8A2BE2?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SanzuroGM/writeup-repo)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-branchik07-5B2C8D?style=for-the-badge&logo=tryhackme&logoColor=white)](https://tryhackme.com/p/branchik07)

</div>

---

## О себе

Начинающий специалист по информационной безопасности, работаю в логике **Purple Team**: атакующие техники отрабатываю на легальных учебных стендах, а затем разбираю, как эти же действия выглядят в журналах и какими правилами их ловить. Это не два отдельных увлечения, а один процесс - понять атаку с обеих сторон.

Ищу позицию уровня Junior. **Основное направление - тестирование на проникновение**: именно эта работа интересна мне больше всего, и именно в неё я вкладываюсь. Открыт также к ролям SOC L1 и аналитика ИБ - понимание того, как атака выглядит в журналах, считаю частью работы пентестера, а не отдельной профессией. Готов к стажировке.

## Что уже есть

- **Репозиторий отчётов по решённым машинам.** Каждое прохождение оформлено как документ: титульный лист, содержание, исходные данные, методика по этапам, результаты, выводы, рекомендации по устранению, оформление по ГОСТ 7.32 и ГОСТ 2.105.
- **Linux как основная рабочая система.** CachyOS (Arch) для повседневной работы, Kali для тестирования: развёртывание стендов, Docker, настройка сервисов, разбор конфигураций.
- **Автоматизация на Python и Bash.** Парсеры, обёртки над API, вспомогательные скрипты для разбора вывода инструментов.
- **Разбор техник по MITRE ATT&CK.** Для каждой машины фиксирую, какими техниками получен доступ, и соотношу их с матрицей и с тем, что остаётся в логах.

## 🛠 Стек и инструменты

<div align="center">

![Python](https://img.shields.io/badge/Python-4B0082?style=for-the-badge&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-5B2C8D?style=for-the-badge&logo=gnu-bash&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-4B0082?style=for-the-badge&logo=linux&logoColor=white)
![Arch](https://img.shields.io/badge/CachyOS-1793D1?style=for-the-badge&logo=archlinux&logoColor=white)
![Kali](https://img.shields.io/badge/Kali-5B2C8D?style=for-the-badge&logo=kalilinux&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-5B2C8D?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-4B0082?style=for-the-badge&logo=git&logoColor=white)

![Nmap](https://img.shields.io/badge/Nmap-5B2C8D?style=for-the-badge)
![Burp Suite](https://img.shields.io/badge/Burp_Suite-4B0082?style=for-the-badge&logo=burpsuite&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-5B2C8D?style=for-the-badge&logo=wireshark&logoColor=white)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-4B0082?style=for-the-badge)

</div>

## 🎯 Направления работы

### Offensive Security
- Web: ручной поиск уязвимостей по OWASP Top 10, работа с Burp Suite, разбор конфигураций веб-серверов.
- Сеть: разведка и сканирование (nmap, rustscan), анализ трафика в Wireshark.
- Linux (CachyOS, Kali): повышение привилегий, разбор sudo-политик, GTFOBins, поиск ошибок конфигурации.
- Инструменты: Nmap, Burp Suite, dirsearch, gobuster, ffuf, netcat, sqlmap, hashcat.

### Defensive / Detection
- Соотнесение атакующих действий с записями журналов Linux и Windows.
- Написание правил корреляции для SIEM (Splunk, ELK) - в учебных стендах, не в промышленной эксплуатации.
- Разбор цепочек атак по матрице MITRE ATT&CK.
- Базовый триаж и разбор инцидента: сбор артефактов, восстановление хронологии.

### Engineering / Automation
- Python: парсеры, интеграции с API, вспомогательные утилиты.
- Bash: автоматизация администрирования Linux.
- Docker: развёртывание изолированных лабораторных стендов.

## 🤖 ИИ как инструмент автоматизации

Модели использую в работе, но не как решатель задач. Машины прохожу сам: разведку, эксплуатацию и повышение привилегий делаю руками, иначе теряется весь смысл практики. ИИ применяю там, где он экономит часы рутины и не подменяет понимание.

**Что делегирую:**

| Задача | Что делает модель | Что делаю я |
|---|---|---|
| Черновик структуры отчёта | раскладывает собранные факты по разделам ГОСТ, предлагает формулировки | проверяю каждый факт по своим скриншотам и логам, переписываю под фактическую хронологию |
| Шаблонные формулировки | типовые абзацы про цели этапа, выводы, рекомендации | сверяю с тем, что реально было сделано, убираю всё, чего не было |
| Скрипты и регулярные выражения | заготовки парсеров вывода сканеров, разбор логов | запускаю, читаю код построчно, правлю под свои данные |
| Перевод технических терминов | подбор устоявшихся русских соответствий | проверяю по нормативным документам и отраслевой практике |
| Ревью текста | ищет расхождения между таблицами и текстом, повторы, битые ссылки | принимаю или отклоняю каждое замечание |

**Чего не делегирую никогда:**

- прохождение машин и выбор вектора атаки - решение должно быть моим, иначе на собеседовании нечего рассказать;
- оценку критичности и класс уязвимости - CWE, CVSS и приоритеты выставляю сам, потому что это как раз то, за что платят специалисту;
- работу с реальными данными: в публичные модели не уходят ни флаги, ни ключи, ни конфигурации, ни сведения о заказчике.

**Почему это про автоматизацию, а не про «написал нейросетью»:**

- любой текст после модели проходит перепроверку по первоисточнику - скриншоту, выводу команды, документации; расхождение считается ошибкой отчёта, а не «особым мнением модели»;
- модель полезна на этапе черновика и вредна на этапе фактов: она уверенно достраивает то, чего не было, поэтому все числа, версии и идентификаторы сверяются с экрана;
- тот же подход переносится на рабочие задачи: разбор выгрузки логов, генерация правил корреляции, подготовка регулярных отчётов - там выигрыш во времени ещё больше;
- в перспективе интересна связка «локальная модель плюс внутренние данные»: это снимает вопрос передачи сведений вовне, который в банке стоит первым.

## 📌 Репозиторий отчётов

**[github.com/SanzuroGM/writeup-repo](https://github.com/SanzuroGM/writeup-repo)**

Репозиторий ведётся как отчётная документация, а не как подборка скриншотов.

- строгая структура отчёта: общие сведения, термины, исходные данные, инструментарий, методика по этапам, результаты, выводы, рекомендации, источники, лист регистрации изменений;
- каждому документу присвоено обозначение по схеме `WRITEUP-<ПЛАТФОРМА>-<ОС>-<МАШИНА>-<ГОД>-<НОМЕР>`;
- скриншоты встроены в PDF по ходу текста, рядом с описываемым действием, без выносных приложений;
- выявленные недостатки защиты сопоставлены с CWE и OWASP, для каждого приведена оценка критичности и рекомендации по устранению.

> Отчёты публикуются по мере прохождения машин, независимо от сложности и платформы. Смотреть все - в таблице прогресса репозитория.

[Перейти в репозиторий](https://github.com/SanzuroGM/writeup-repo)

## 📈 Прогресс и планы

| Платформа | Уровень | Статус |
| --- | --- | --- |
| TryHackMe | Beginner, Easy | Прохожу комнаты, каждая оформляется отчётом |
| TryHackMe | Intermediate, Medium | В работе |
| HackTheBox | Starting Point | Начал, отчёты появятся в репозитории |

Ближайшие шаги:

1. Пройти блок Medium-комнат и закрыть пробелы в web-эксплуатации: SQL-инъекции, десериализация, SSRF.
2. Собрать домашний стенд для детектирования: Windows и Linux с логированием в ELK, набор правил под техники ATT&CK, проверка на учебных атаках.
3. Закрыть два-три pet-проекта на Python с открытым кодом: парсер логов, обёртка над API сканера, генератор отчётов.
4. Сертификация: eJPT как базовая по пентесту, далее в сторону Blue Team (BTL1 или аналог).

## 🎓 Обучение

- TryHackMe - практические комнаты по offensive и defensive-тематике. Профиль: [branchik07](https://tryhackme.com/p/branchik07).
- PortSwigger Web Security Academy - веб-уязвимости, лаборатории по OWASP Top 10.
- Документация и справочники: man-страницы, GTFOBins, HackTricks, матрица MITRE ATT&CK.

<table>
  <tr>
    <td width="90" align="center" valign="middle">
      <a href="https://tryhackme.com/p/branchik07">
        <img src="https://assets.tryhackme.com/img/badges/streak3.png" width="70" alt="TryHackMe: 3-дневная серия" />
      </a>
    </td>
    <td valign="middle">
      <b>3-дневная серия занятий</b><br>
      <sub>TryHackMe. Первое достижение, с него начат учёт прогресса в профиле.</sub>
    </td>
  </tr>
</table>

## 📬 Контакты

<div align="center">

[![Telegram](https://img.shields.io/badge/Telegram-Meanwhili-4B0082?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Meanwhili)
[![GitHub](https://img.shields.io/badge/GitHub-SanzuroGM-5B2C8D?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SanzuroGM)
[![Email](https://img.shields.io/badge/Email-branchik07%40gmail.com-4B0082?style=for-the-badge&logo=gmail&logoColor=white)](mailto:branchik07@gmail.com)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-branchik07-4B0082?style=for-the-badge&logo=tryhackme&logoColor=white)](https://tryhackme.com/p/branchik07)

</div>

---

<sub>Все работы выполнены в легальных учебных средах и опубликованы в образовательных целях. Описанные техники не применялись и не должны применяться к системам без письменного разрешения владельца.</sub>
<div align="center">

# Sanzuro

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=17&pause=1200&color=8A2BE2&center=true&vCenter=true&width=620&lines=Purple+Team+%7C+Detection+Engineering;Offensive+Security+%2B+Defensive+Operations;Python+%7C+Linux+%2C+SIEM" alt="Purple Team" />

![Purple Team](https://img.shields.io/badge/Purple_Team-Security-4B0082?style=for-the-badge&labelColor=1A1026)
![Detection Engineering](https://img.shields.io/badge/Detection-Engineering-5B2C8D?style=for-the-badge)
![Offensive](https://img.shields.io/badge/Offensive-Security-4B0082?style=for-the-badge)

[![Writeups](https://img.shields.io/badge/Репозиторий_отчётов-writeup--repo-8A2BE2?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SanzuroGM/writeup-repo)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-branchik07-5B2C8D?style=for-the-badge&logo=tryhackme&logoColor=white)](https://tryhackme.com/p/branchik07)

</div>

---

## О себе

Начинающий специалист по информационной безопасности, работаю в логике **Purple Team**: атакующие техники отрабатываю на легальных учебных стендах, а затем разбираю, как эти же действия выглядят в журналах и какими правилами их ловить. Это не два отдельных увлечения, а один процесс - понять атаку с обеих сторон.

Ищу позицию уровня Junior. **Основное направление - тестирование на проникновение**: именно эта работа интересна мне больше всего, и именно в неё я вкладываюсь. Открыт также к ролям SOC L1 и аналитика ИБ - понимание того, как атака выглядит в журналах, считаю частью работы пентестера, а не отдельной профессией. Готов к стажировке.

## Что уже есть

- **Репозиторий отчётов по решённым машинам.** Каждое прохождение оформлено как документ: титульный лист, содержание, исходные данные, методика по этапам, результаты, выводы, рекомендации по устранению, оформление по ГОСТ 7.32 и ГОСТ 2.105.
- **Linux как основная рабочая система.** CachyOS (Arch) для повседневной работы, Kali для тестирования: развёртывание стендов, Docker, настройка сервисов, разбор конфигураций.
- **Автоматизация на Python и Bash.** Парсеры, обёртки над API, вспомогательные скрипты для разбора вывода инструментов.
- **Разбор техник по MITRE ATT&CK.** Для каждой машины фиксирую, какими техниками получен доступ, и соотношу их с матрицей и с тем, что остаётся в логах.

## 🛠 Стек и инструменты

<div align="center">

![Python](https://img.shields.io/badge/Python-4B0082?style=for-the-badge&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-5B2C8D?style=for-the-badge&logo=gnu-bash&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-4B0082?style=for-the-badge&logo=linux&logoColor=white)
![Arch](https://img.shields.io/badge/CachyOS-1793D1?style=for-the-badge&logo=archlinux&logoColor=white)
![Kali](https://img.shields.io/badge/Kali-5B2C8D?style=for-the-badge&logo=kalilinux&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-5B2C8D?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-4B0082?style=for-the-badge&logo=git&logoColor=white)

![Nmap](https://img.shields.io/badge/Nmap-5B2C8D?style=for-the-badge)
![Burp Suite](https://img.shields.io/badge/Burp_Suite-4B0082?style=for-the-badge&logo=burpsuite&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-5B2C8D?style=for-the-badge&logo=wireshark&logoColor=white)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-4B0082?style=for-the-badge)

</div>

## 🎯 Направления работы

### Offensive Security
- Web: ручной поиск уязвимостей по OWASP Top 10, работа с Burp Suite, разбор конфигураций веб-серверов.
- Сеть: разведка и сканирование (nmap, rustscan), анализ трафика в Wireshark.
- Linux (CachyOS, Kali): повышение привилегий, разбор sudo-политик, GTFOBins, поиск ошибок конфигурации.
- Инструменты: Nmap, Burp Suite, dirsearch, gobuster, ffuf, netcat, sqlmap, hashcat.

### Defensive / Detection
- Соотнесение атакующих действий с записями журналов Linux и Windows.
- Написание правил корреляции для SIEM (Splunk, ELK) - в учебных стендах, не в промышленной эксплуатации.
- Разбор цепочек атак по матрице MITRE ATT&CK.
- Базовый триаж и разбор инцидента: сбор артефактов, восстановление хронологии.

### Engineering / Automation
- Python: парсеры, интеграции с API, вспомогательные утилиты.
- Bash: автоматизация администрирования Linux.
- Docker: развёртывание изолированных лабораторных стендов.

## 📌 Репозиторий отчётов

**[github.com/SanzuroGM/writeup-repo](https://github.com/SanzuroGM/writeup-repo)**

Репозиторий ведётся как отчётная документация, а не как подборка скриншотов.

- строгая структура отчёта: общие сведения, термины, исходные данные, инструментарий, методика по этапам, результаты, выводы, рекомендации, источники, лист регистрации изменений;
- каждому документу присвоено обозначение по схеме `WRITEUP-<ПЛАТФОРМА>-<ОС>-<МАШИНА>-<ГОД>-<НОМЕР>`;
- скриншоты встроены в PDF по ходу текста, рядом с описываемым действием, без выносных приложений;
- выявленные недостатки защиты сопоставлены с CWE и OWASP, для каждого приведена оценка критичности и рекомендации по устранению.

> Отчёты публикуются по мере прохождения машин, независимо от сложности и платформы. Смотреть все - в таблице прогресса репозитория.

[Перейти в репозиторий](https://github.com/SanzuroGM/writeup-repo)

## 📈 Прогресс и планы

| Платформа | Уровень | Статус |
| --- | --- | --- |
| TryHackMe | Beginner, Easy | Прохожу комнаты, каждая оформляется отчётом |
| TryHackMe | Intermediate, Medium | В работе |
| HackTheBox | Starting Point | Начал, отчёты появятся в репозитории |

Ближайшие шаги:

1. Пройти блок Medium-комнат и закрыть пробелы в web-эксплуатации: SQL-инъекции, десериализация, SSRF.
2. Собрать домашний стенд для детектирования: Windows и Linux с логированием в ELK, набор правил под техники ATT&CK, проверка на учебных атаках.
3. Закрыть два-три pet-проекта на Python с открытым кодом: парсер логов, обёртка над API сканера, генератор отчётов.
4. Сертификация: eJPT как базовая по пентесту, далее в сторону Blue Team (BTL1 или аналог).

## 🎓 Обучение

- TryHackMe - практические комнаты по offensive и defensive-тематике. Профиль: [branchik07](https://tryhackme.com/p/branchik07).
- PortSwigger Web Security Academy - веб-уязвимости, лаборатории по OWASP Top 10.
- Документация и справочники: man-страницы, GTFOBins, HackTricks, матрица MITRE ATT&CK.

<table>
  <tr>
    <td width="90" align="center" valign="middle">
      <a href="https://tryhackme.com/p/branchik07">
        <img src="https://assets.tryhackme.com/img/badges/streak3.png" width="70" alt="TryHackMe: 3-дневная серия" />
      </a>
    </td>
    <td valign="middle">
      <b>3-дневная серия занятий</b><br>
      <sub>TryHackMe. Первое достижение, с него начат учёт прогресса в профиле.</sub>
    </td>
  </tr>
</table>

## 📬 Контакты

<div align="center">

[![Telegram](https://img.shields.io/badge/Telegram-Meanwhili-4B0082?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Meanwhili)
[![GitHub](https://img.shields.io/badge/GitHub-SanzuroGM-5B2C8D?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SanzuroGM)
[![Email](https://img.shields.io/badge/Email-branchik07%40gmail.com-4B0082?style=for-the-badge&logo=gmail&logoColor=white)](mailto:branchik07@gmail.com)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-branchik07-4B0082?style=for-the-badge&logo=tryhackme&logoColor=white)](https://tryhackme.com/p/branchik07)

</div>

---

<sub>Все работы выполнены в легальных учебных средах и опубликованы в образовательных целях. Описанные техники не применялись и не должны применяться к системам без письменного разрешения владельца.</sub>
](https://github.com/SanzuroGM/SanzuroGM/blob/main/README.md)
