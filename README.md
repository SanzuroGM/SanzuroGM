<div align="center">

# Sanzuro

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=17&pause=1200&color=8A2BE2&center=true&vCenter=true&width=680&lines=Purple+Team+%7C+Offense+%2B+Detection%3BWeb+%2C+Linux+%2C+Internal+Networks%3BScripts+%2C+Reports%2C+Audit" alt="Purple Team" />

![Purple Team](https://img.shields.io/badge/Purple_Team-Security-4B0082?style=for-the-badge&labelColor=1A1026)
![Offensive](https://img.shields.io/badge/Offensive-Security-4B0082?style=for-the-badge)
![Detection](https://img.shields.io/badge/Detection-Engineering-5B2C8D?style=for-the-badge)

[![Отчёты](https://img.shields.io/badge/Отчёты-writeup--repo-8A2BE2?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SanzuroGM/writeup-repo)
[![Аудиты](https://img.shields.io/badge/Аудиты-RealTasks-4C1D95?style=for-the-badge&logo=shieldsdotio&logoColor=white)](https://github.com/SanzuroGM/RealTasks_Real_Order_of_ethical_hacking_services)
[![Скрипты](https://img.shields.io/badge/Скрипты-Scripts__Automatization-6D28D9?style=for-the-badge&logo=python&logoColor=white)](https://github.com/SanzuroGM/Scripts_Automatization)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-branchik07-5B2C8D?style=for-the-badge&logo=tryhackme&logoColor=white)](https://tryhackme.com/p/branchik07)

</div>

---

## О себе

Практикую тестирование на проникновение в логике **Purple Team**: сначала отрабатываю технику на легальном стенде, затем разбираю, как она выглядит в журналах и каким правилом её ловить. Атакую и защищаю одну и ту же систему, поэтому вижу последствия своих действий, а не только результат.

Основное направление - **тестирование на проникновение**: web-приложения, Linux, внутренние сети. Параллельно интересна автоматизация: разведка и рутина, которые можно ускорить скриптом, уже ускорены. Открыт к ролям SOC L1 и аналитика ИБ: считаю, что пентестеру полезно понимать, что остаётся в логах после его работы.

Ищу позицию уровня Junior, готов к стажировке и к работе в офисе на полную занятость.

## Что уже есть

- **Отчёты по пройденным машинам.** Оформление по ГОСТ 7.32 и 2.105: титульный лист, исходные данные, методика по этапам, результаты, рекомендации, лист регистрации изменений.
- **Работы по реальным объектам.** Отдельный раздел с проверками действующих ресурсов: оценка угрозы по CVSS, сценарий злоупотребления, план исправления с проверкой результата, готовые промпты для разработчика и шаблон разрешения на работы.
- **Скрипты автоматизации разведки.** Обёртки над типовыми инструментами: сбор и нормализация вывода, первичная сортировка находок, подготовка заготовки отчёта. Пишу на Python и Bash, разворачиваю в Docker.
- **Linux как основная рабочая система.** CachyOS (Arch) в повседневной работе, Kali для тестирования: службы, права, журналы, пакеты, конфигурации без графических костылей.
- **Разбор техник по MITRE ATT&CK.** Для каждой машины фиксирую, какими техниками получен доступ, и соотношу их с матрицей и с тем, что остаётся в журналах.

## 🛠 Стек и инструменты

<div align="center">

![Python](https://img.shields.io/badge/Python-4B0082?style=for-the-badge&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-5B2C8D?style=for-the-badge&logo=gnu-bash&logoColor=white)
![CachyOS](https://img.shields.io/badge/CachyOS-1793D1?style=for-the-badge&logo=archlinux&logoColor=white)
![Kali](https://img.shields.io/badge/Kali-5B2C8D?style=for-the-badge&logo=kalilinux&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-4B0082?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-5B2C8D?style=for-the-badge&logo=git&logoColor=white)

![Nmap](https://img.shields.io/badge/Nmap-5B2C8D?style=for-the-badge)
![Burp Suite](https://img.shields.io/badge/Burp_Suite-4B0082?style=for-the-badge&logo=burpsuite&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-5B2C8D?style=for-the-badge&logo=wireshark&logoColor=white)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE_ATT%26CK-4B0082?style=for-the-badge)

</div>

## 🎯 Направления работы

### Offensive Security
- Web: ручной поиск уязвимостей по OWASP Top 10, работа с Burp Suite, анализ клиентского кода и механизмов аутентификации.
- Сеть: разведка и сканирование (nmap, rustscan), перебор путей (dirsearch, ffuf, gobuster), анализ трафика в Wireshark.
- Linux: повышение привилегий, разбор sudo-политик, GTFOBins, поиск ошибок конфигурации и избыточных прав.
- Документирование находок: CWE, OWASP Top 10, CVSS, рекомендации с проверкой результата.

### Defensive / Detection
- Соотнесение атакующих действий с записями журналов Linux и Windows.
- Правила корреляции для SIEM (Splunk, ELK) в учебных стендах, не в промышленной эксплуатации.
- Разбор цепочек атак по матрице MITRE ATT&CK.
- Базовый триаж инцидента: сбор артефактов, восстановление хронологии, выводы.

### Engineering / Automation
- Python: парсеры вывода сканеров, разбор логов, обёртки над API, генерация заготовок отчётов.
- Bash: автоматизация разведки и администрирования Linux.
- Docker: изолированные стенды для отработки техник и проверки их видимости в журналах.

## 📌 Репозитории

**[writeup-repo](https://github.com/SanzuroGM/writeup-repo)** - отчёты по учебным машинам и по реальным проверкам. Каждый документ: исходные данные, методика по этапам, результаты, выводы, рекомендации, лист регистрации изменений. Скриншоты встроены в PDF по ходу текста. Обозначение документа по схеме `WRITEUP-<ПЛАТФОРМА>-<ОС>-<МАШИНА>-<ГОД>-<НОМЕР>`, для заказных работ - `AUDIT-<ТИП>-<ОБЪЕКТ>-<ГОД>-<НОМЕР>`.

**[RealTasks_Real_Order_of_ethical_hacking_services](https://github.com/SanzuroGM/RealTasks_Real_Order_of_ethical_hacking_services)** - работы по реальным объектам, а не по учебным машинам. Отчёт адресован владельцу ресурса, поэтому построен вокруг его вопросов: что найдено, чем это грозит, что делать в первую очередь. Внутри: правовая основа и границы работ, оценка угрозы по CVSS, таблица недостатков с CWE и OWASP, сценарий злоупотребления по уровням последствий, план исправления с проверкой результата, раздел с промптами для разработчика. Отдельно лежит шаблон разрешения на работы - без подписанного разрешения проверка не начинается.

**[Scripts_Automatization](https://github.com/SanzuroGM/Scripts_Automatization)** - скрипты, которые снимают рутину: сбор данных разведки, нормализация вывода, первичная сортировка результатов. Написаны для ускорения работы в легальных средах, о чём прямо сказано в README репозитория.

## 🤖 ИИ как инструмент автоматизации

Модели использую в работе, но не как решатель задач. Машины прохожу сам: разведку, эксплуатацию и повышение привилегий делаю руками, иначе теряется смысл практики. ИИ применяю там, где он экономит часы рутины и не подменяет понимание.

**Что делегирую:**

| Задача | Что делает модель | Что делаю я |
|---|---|---|
| Черновик структуры отчёта | раскладывает собранные факты по разделам, предлагает формулировки | проверяю каждый факт по скриншотам и логам, переписываю под фактическую хронологию |
| Шаблонные формулировки | типовые абзацы про цели этапа, выводы, рекомендации | сверяю с тем, что реально было сделано, убираю всё, чего не было |
| Скрипты и регулярные выражения | заготовки парсеров вывода сканеров, разбор логов | запускаю, читаю код построчно, правлю под свои данные |
| Ревью текста | расхождения между таблицами и текстом, повторы, битые ссылки | принимаю или отклоняю каждое замечание |

**Чего не делегирую никогда:**

- прохождение машин и выбор вектора атаки: решение должно быть моим, иначе на собеседовании нечего рассказать;
- оценку критичности и класс уязвимости: CWE, CVSS и приоритеты выставляю сам, потому что это и есть работа специалиста;
- работу с реальными данными: в публичные модели не уходят ни флаги, ни ключи, ни конфигурации, ни сведения о заказчике.

## 📈 Прогресс и планы

| Направление | Статус |
|---|---|
| TryHackMe, Easy | Прохожу комнаты, каждая оформляется отчётом |
| TryHackMe, Medium | В работе |
| HackTheBox | Starting Point, отчёты появятся в репозитории |
| Проверки реальных объектов | Одна завершена, отчёт в RealTasks-разделе |
| Scripts_Automatization | Наполняется, первые модули разведки |

Ближайшие шаги:

1. Закрыть блок Medium-комнат и пробелы в web-эксплуатации: SQL-инъекции, десериализация, SSRF.
2. Довести набор скриптов до единого инструмента: сбор разведки одной командой, нормализация в JSON, заготовка отчёта.
3. Закрыть вторую работу по реальному объекту с полным циклом: разрешение, проверка, отчёт, повторная проверка после исправления.
4. Собрать домашний стенд для детектирования: Windows и Linux с логированием в ELK, правила под техники ATT&CK, проверка на учебных атаках.
5. Сертификация: eJPT как базовая по пентесту, далее в сторону Blue Team (BTL1 или аналог).

## 🎓 Обучение

- TryHackMe - практические комнаты по offensive и defensive-тематике. Профиль: [branchik07](https://tryhackme.com/p/branchik07).
- PortSwigger Web Security Academy - веб-уязвимости, лаборатории по OWASP Top 10.
- Документация и справочники: man-страницы, GTFOBins, HackTricks, матрица MITRE ATT&CK.

<table>
  <tr>
    <td width="86" align="center" valign="middle">
      <a href="https://tryhackme.com/p/branchik07">
        <img src="https://assets.tryhackme.com/img/badges/streak3.png" width="62" alt="TryHackMe: 3-дневная серия" />
      </a>
    </td>
    <td width="86" align="center" valign="middle">
      <a href="https://tryhackme.com/branchik07/badges/mr-robot">
        <img src="https://assets.tryhackme.com/img/badges/mrrobot.png" width="62" alt="TryHackMe: комната Mr Robot" />
      </a>
    </td>
    <td width="86" align="center" valign="middle">
      <a href="https://tryhackme.com/branchik07/badges/soc-sim-first-alert-closed">
        <img src="https://assets.tryhackme.com/img/badges/soc-sim-first-alert-closed.png" width="62" alt="TryHackMe: первый закрытый алерт SOC" />
      </a>
    </td>
    <td valign="middle">
      <b>Достижения TryHackMe</b><br>
      <sub>3-дневная серия занятий; комната Mr Robot; первый закрытый алерт в симуляторе SOC.</sub>
    </td>
  </tr>
</table>

## 📬 Контакты

<div align="center">

[![Telegram](https://img.shields.io/badge/Telegram-Meanwhili-4B0082?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Meanwhili)
[![GitHub](https://img.shields.io/badge/GitHub-SanzuroGM-5B2C8D?style=for-the-badge&logo=github&logoColor=white)](https://github.com/SanzuroGM)
[![Email](https://img.shields.io/badge/Email-branchik07%40gmail.com-4B0082?style=for-the-badge&logo=gmail&logoColor=white)](mailto:branchik07@gmail.com)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-branchik07-5B2C8D?style=for-the-badge&logo=tryhackme&logoColor=white)](https://tryhackme.com/p/branchik07)

</div>

---

<sub>Все работы выполнены в легальных учебных средах либо в отношении ресурсов, владельцы которых дали разрешение. Описанные техники не применялись и не должны применяться к системам без письменного разрешения владельца.</sub>
