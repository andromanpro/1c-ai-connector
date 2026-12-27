<p align="center">
  <img src="docs/images/iikona.svg" width="100%" alt="ИИкона — языковые модели в 1С:Предприятии">
</p>

<p align="center">
  <a href="https://infostart.ru/1c/articles/2585691/">
    <img src="https://infostart.ru/bitrix/templates/sandbox_empty/assets/tpl/abo/img/logo.svg" alt="Инфостарт" width="180">
  </a>
</p>

<p align="center">
  <strong><a href="https://github.com/andromanpro/1c-ai-connector/releases/download/v1.11.0/IIkona-1.11.0.cfe">Скачать 1.11.0</a></strong> &nbsp; · &nbsp;
  <a href="https://github.com/andromanpro/1c-ai-connector/releases/download/v1.11.0/IIkona-1.11.0.zip">ZIP с примерами</a> &nbsp; · &nbsp;
  <a href="https://github.com/andromanpro/1c-ai-connector-guide/tree/main/начало-работы">Установка</a> &nbsp; · &nbsp;
  <a href="https://github.com/andromanpro/1c-ai-connector-guide">Руководство</a>
</p>

<a id="about"></a>

**ИИкона** — расширение для работы с языковыми моделями в 1С:Предприятии. В чате можно сравнить документы, обратиться к данным своей базы и проверить расчёты. Разработчику доступны вызовы из кода 1С и подключение внешних клиентов по MCP.

## Один вопрос двум экспертам

Выросла ли прибыль, если у одной продажи неизвестна себестоимость? В [«Совете экспертов»](https://github.com/andromanpro/1c-ai-connector-guide/blob/v1.11.0/%D0%BF%D1%80%D0%B0%D0%BA%D1%82%D0%B8%D0%BA%D1%83%D0%BC/%D0%A1%D0%BE%D0%B2%D0%B5%D1%82.md) аналитик продаж и специалист по затратам отвечают независимо. Вы видите обе версии и решаете, передавать ли их ведущему для общего вывода.

[![Два ответа о росте прибыли и вывод ведущего в чате ИИконы 1.11.0](docs/images/council.png)](https://github.com/andromanpro/1c-ai-connector-guide/blob/v1.11.0/%D0%BF%D1%80%D0%B0%D0%BA%D1%82%D0%B8%D0%BA%D1%83%D0%BC/%D0%A1%D0%BE%D0%B2%D0%B5%D1%82.md)

| Задача | Как начать |
| --- | --- |
| Сравнить две модели | Выберите [одну инструкцию и две модели](https://github.com/andromanpro/1c-ai-connector-guide/blob/v1.11.0/%D0%BF%D1%80%D0%B0%D0%BA%D1%82%D0%B8%D0%BA%D1%83%D0%BC/%D0%A1%D0%BE%D0%B2%D0%B5%D1%82.md). Нажмите «Спросить обоих». |
| Проверить расчёт по данным 1С | Откройте [шесть примеров](https://github.com/andromanpro/1c-ai-connector-guide/blob/v1.11.0/%D0%BF%D1%80%D0%B0%D0%BA%D1%82%D0%B8%D0%BA%D1%83%D0%BC/%D0%91%D0%B8%D0%B1%D0%BB%D0%B8%D0%BE%D1%82%D0%B5%D0%BA%D0%B0-%D1%80%D0%B0%D1%81%D1%87%D1%91%D1%82%D0%BE%D0%B2.md) с запросами и сверкой показателей. |
| Подготовить эксперта | В чате есть [30 инструкций и импорт JSON](experts/README.md). |
| Сохранить результат | [Разверните чат](https://github.com/andromanpro/1c-ai-connector-guide/blob/v1.11.0/%D0%BF%D1%80%D0%B0%D0%BA%D1%82%D0%B8%D0%BA%D1%83%D0%BC/%D0%9A%D0%B0%D0%BA-%D0%BF%D1%80%D0%BE%D0%B2%D0%B5%D1%80%D0%B8%D1%82%D1%8C.md), скопируйте ответ с форматированием или сохраните таблицу в Excel. |

В архиве с примерами откройте **Старт.html**. Для просмотра снимков и учебных расчётов ключ модели не нужен. [Изменения с 1.9.9](docs/releases/RELEASE_NOTES_1.11.0.md).

## ИИкона в работе

| [Сравнить договоры](https://github.com/andromanpro/1c-ai-connector-guide/blob/main/сценарии/README.md#сравнить-две-редакции-договора) | [Проверить отсрочку](https://github.com/andromanpro/1c-ai-connector-guide/blob/main/сценарии/README.md#проверить-условия-отсрочки) | [Разобрать ошибку](https://github.com/andromanpro/1c-ai-connector-guide/blob/main/сценарии/README.md#найти-причину-отказа-в-отгрузке) |
| :---: | :---: | :---: |
| [![Чат с таблицей условий оплаты](https://raw.githubusercontent.com/andromanpro/1c-ai-connector-guide/main/%D1%81%D1%86%D0%B5%D0%BD%D0%B0%D1%80%D0%B8%D0%B8/images/chat.png)](https://github.com/andromanpro/1c-ai-connector-guide/blob/main/сценарии/README.md#сравнить-две-редакции-договора) | [![Поиск по регламенту](https://raw.githubusercontent.com/andromanpro/1c-ai-connector-guide/main/%D1%81%D1%86%D0%B5%D0%BD%D0%B0%D1%80%D0%B8%D0%B8/images/policy-search.png)](https://github.com/andromanpro/1c-ai-connector-guide/blob/main/сценарии/README.md#проверить-условия-отсрочки) | [![Дашборд ошибок](https://raw.githubusercontent.com/andromanpro/1c-ai-connector-guide/main/%D1%81%D1%86%D0%B5%D0%BD%D0%B0%D1%80%D0%B8%D0%B8/images/errors.png)](https://github.com/andromanpro/1c-ai-connector-guide/blob/main/сценарии/README.md#найти-причину-отказа-в-отгрузке) |

[Четыре примера со снимками 1С](https://github.com/andromanpro/1c-ai-connector-guide/blob/main/сценарии/README.md) · [Две редакции договора в Word](https://github.com/andromanpro/1c-ai-connector-guide/blob/main/сценарии/README.md#сравнить-две-редакции-договора) · [Письмо об акте сверки](https://github.com/andromanpro/1c-ai-connector-guide/blob/main/сценарии/README.md#запросить-акт-сверки)

Совет экспертов показан в 1.11.0, три примера выше сняты в 1.9.9. Данные вымышлены, ответы и векторы для поиска подготовил локальный имитатор.

<a id="install"></a>

## Установка

Нужны **1С:Предприятие 8.3.27** или новее, **БСП 3.1.10** или новее и доступ к модели с компьютера, на котором выполняется запрос. Для первого диалога достаточно одного подключения.

1. Сохраните резервную копию базы. В [выпуске](https://github.com/andromanpro/1c-ai-connector/releases/latest) выберите файл **`IIkona-1.11.0.cfe`**. Файл с `tests` в имени предназначен для отдельной тестовой базы.
2. Проверьте источник и [контрольную сумму](https://github.com/andromanpro/1c-ai-connector/releases/download/v1.11.0/SHA256SUMS.txt). Добавьте файл через «Расширения конфигурации». В проверенном варианте установки отключите «Безопасный режим» **только у ИИконы**. Перезапустите сеанс.
3. Назначьте [роли](https://github.com/andromanpro/1c-ai-connector-guide/blob/main/начало-работы/README.md#2-выдать-права). Администратор настраивает подключения, пользователи работают с готовыми экспертами.

<a id="quick-start"></a>

## Первый вопрос

1. **Модели ИИ.** Откройте «ИИкона → Администрирование → Модели ИИ». В пустом справочнике нажмите «Заполнить модели». Выберите модель для чата, настройте авторизацию, запишите карточку и нажмите «Проверить запрос к сервису».
2. **Эксперты ИИ.** В чате нажмите «Библиотека экспертов» и выберите одну инструкцию. Можно создать карточку вручную в группе «Работа с ИИ». Укажите модель и инструкцию, например «Отвечай по приложенным документам и ссылайся на пункты».
3. **Чат с экспертом.** Выберите эксперта, прикрепите документы и задайте вопрос. Для новой беседы нажмите **+** слева. Кнопка «Диалоги» скрывает и возвращает список.

Поддерживаются OpenAI-совместимые API, Anthropic, Google Gemini, GigaChat и YandexGPT. Для локальной модели можно использовать Ollama или LM Studio. Доступность файлов и инструментов зависит от модели и провайдера.

[Настройка моделей](https://github.com/andromanpro/1c-ai-connector-guide/tree/main/настройка-моделей) · [Ключи API](docs/api-keys.md) · [Если нет ответа](docs/faq.md) · [Обновление](https://github.com/andromanpro/1c-ai-connector-guide/blob/main/начало-работы/README.md#обновление)

<a id="documentation"></a>

## Что можно подключить

| Задача | С чего начать |
| --- | --- |
| Отвечать по инструкциям и регламентам | [База знаний](https://github.com/andromanpro/1c-ai-connector-guide/tree/main/rag) с поиском в 1С или Qdrant |
| Уточнять структуру конфигурации и данные | [Инструменты в чате](https://github.com/andromanpro/1c-ai-connector-guide/blob/main/эксперты/README.md#инструменты-в-чате) и [подключения к другим базам](https://github.com/andromanpro/1c-ai-connector-guide/tree/main/подключения-баз) |
| Проверять текст перед отправкой | [Контроль персональных данных](https://github.com/andromanpro/1c-ai-connector-guide/tree/main/контроль-персональных-данных) и [распознавание имён и адресов](https://github.com/andromanpro/1c-ai-connector-ner-shim) |
| Подключить внешний MCP-клиент | [Streamable HTTP напрямую](https://github.com/andromanpro/1c-ai-connector-guide/tree/main/mcp-сервер) или [прокси для stdio](https://github.com/andromanpro/1c-ai-connector-mcp-proxy) |
| Разбирать ошибки из журнала регистрации | [Мониторинг](https://github.com/andromanpro/1c-ai-connector-guide/tree/main/анализ-ошибок) и [сервис аудитора кода](https://github.com/andromanpro/1c-ai-connector-audit-shim) |
| Построить диаграмму по описанию | [Mermaid, PlantUML, Graphviz и BPMN](https://github.com/andromanpro/1c-ai-connector-guide/tree/main/диаграммы) |
| Использовать модель из своей обработки | [Примеры на встроенном языке](docs/development/api-examples.md) и [адаптер личных подключений](subscription-adapter/README.md) |

**Перед подключением к данным** проверьте права пользователя и получателя запроса. Текстовая проверка не читает содержимое изображений и PDF. Внешний агент через MCP получает данные в пределах прав пользователя 1С без подстановок чата. [Безопасность](SECURITY.md) · [Возможности и ограничения](docs/features.md)

Для [аудитора кода](https://github.com/andromanpro/1c-ai-connector-guide/blob/main/анализ-ошибок/аудитор-кода.md#шаг-3-настроить-1с) с версии 1.9.9 требуется явное разрешение на чтение исходников. По умолчанию оно выключено.

<a id="quality"></a>

## Проверки

Для **1.11.0** прошли **1 260 тестов** через EDT и YAxUnit и **114 дополнительных проверок** сохранённых бесед под тремя пользователями с ограниченными правами. Установка и компиляция проверены на 1С:Предприятии 8.3.27.2342 с БСП 3.1.11.466. Sonar Quality Gate — OK, открытых замечаний нет.

[Файлы выпуска](https://github.com/andromanpro/1c-ai-connector/releases/latest) · [Результаты](VERIFICATION.json) · [Тесты и JUnit](https://github.com/andromanpro/1c-ai-connector-tests/tree/v1.11.0/verification/1.11.0) · [История выпусков](docs/releases/README.md) · [Разработчикам](docs/development/README.md)

## Обсуждение и поддержка

[Статья на Инфостарте](https://infostart.ru/1c/articles/2585691/) · [Сообщить об ошибке](https://github.com/andromanpro/1c-ai-connector/issues) · [Обсудить развитие](https://github.com/andromanpro/1c-ai-connector/discussions)

## Благодарности

- **Сергей Бойко** — за участие в развитии ИИконы: регулярное тестирование
  на «Управлении торговлей», подробные журналы и воспроизводимые сценарии,
  предложения по работе с несколькими базами, получению метаданных частями,
  настройке пределов агентской петли и оценке расходов.
  Автор исходной [инструкции по настройке ИИконы в УТ на IIS](https://github.com/andromanpro/1c-ai-connector-guide/blob/main/подключения-баз/ут-и-iis.md).

- [YAxUnit](https://github.com/bia-technologies/yaxunit) — движок модульного тестирования 1С

- [rlm-tools-bsl](https://github.com/Dach-Coin/rlm-tools-bsl) — семантический анализ BSL, на нём работает аудитор кода

- [kroki](https://kroki.io) и [mermaid](https://mermaid.js.org) — рендер диаграмм

- [Qdrant](https://qdrant.tech) — векторный поиск

- **OpenAI, Anthropic, Google, Yandex, Сбер** — за API

- **Сообществу 1С** — за поддержку и идеи

## Лицензия и контакты

[MIT](LICENSE) © 2026 Андриянов Роман.

[androman.pro](https://androman.pro) · [Telegram](https://t.me/andromanpro1c) ·
[andromanpro@gmail.com](mailto:andromanpro@gmail.com)
