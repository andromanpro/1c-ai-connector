# ИИкона — AI-коннектор для 1С:Предприятие

Расширение для работы с языковыми моделями прямо из 1С. Чат с экспертами,
инструменты для обращения к данным базы, поиск по знаниям, мониторинг ошибок
с ИИ-анализом и генерация диаграмм работают через общий коннектор.

[![Лицензия MIT](https://img.shields.io/badge/Лицензия-MIT-yellow.svg)](LICENSE)
[![1С:Предприятие](https://img.shields.io/badge/1С-8.3-blue)](https://1c.ru)
[![Версия](https://img.shields.io/badge/версия-1.9.8-green)](https://github.com/andromanpro/1c-ai-connector/releases/latest)
[![Тесты](https://img.shields.io/badge/YAxUnit-1196_main_tests-brightgreen)](#quality)

<a href="https://infostart.ru/1c/articles/2585691/">
  <img src="https://infostart.ru/bitrix/templates/sandbox_empty/assets/tpl/abo/img/logo.svg" alt="Инфостарт" width="180">
</a>

[Скачать готовый выпуск](https://github.com/andromanpro/1c-ai-connector/releases/latest) ·
[Руководство пользователя](https://github.com/andromanpro/1c-ai-connector-guide) ·
[Статья на Инфостарте](https://infostart.ru/1c/articles/2585691/) ·
[История выпусков](docs/releases/README.md)

<a id="about"></a>

## Что умеет ИИкона

| Возможность | Сценарий |
| --- | --- |
| Чат с экспертом | Беседы с собственной историей, моделью, черновиком и вложениями |
| Инструменты 1С | Модель уточняет метаданные и получает доступные пользователю данные выбранных баз |
| База знаний и RAG | Поиск по документам и знаниям эксперта, встроенный поиск или Qdrant |
| MCP-сервер | Внешние ИИ-агенты обращаются к инструментам 1С через HTTP |
| Мониторинг ошибок | Сбор журнала регистрации, ИИ-разбор, статистика и уведомления в Telegram |
| Диаграммы | Mermaid, PlantUML, GraphViz и BPMN по текстовому описанию |
| Контроль персональных данных | Подстановки перед внешней отправкой, настройки каналов и моделей, журнал решений |

[Подробное описание возможностей и ограничений](docs/features.md).

## Модели и подключения

Поддерживаются OpenAI-совместимые API, Anthropic, Google Gemini, YandexGPT и GigaChat.
Через совместимые API подключаются OpenRouter, DeepSeek, Mistral, Qwen и другие
провайдеры, а также локальные Ollama и LM Studio.

Для личных подписочных подключений предусмотрен [отдельный адаптер](subscription-adapter/README.md).
Доступность инструментов и вложений зависит от выбранной модели и её API.

<a id="install"></a>

## Установка

Текущий выпуск проверен на **1С:Предприятии 8.3.27.2342** и **БСП 3.1.11.466**.
Для облачных моделей нужен доступ к API провайдера. Qdrant, Kroki и сервис
распознавания имён подключаются для соответствующих возможностей.

1. Скачайте `.cfe` из готового выпуска.
2. Подключите его через «Администрирование → Расширения конфигурации» и обновите базу данных.
3. Откройте «ИИкона → Администрирование → Модели ИИ» и заполните предустановленные модели.
4. Настройте авторизацию нужной модели и проверьте подключение в её карточке.
5. Создайте эксперта, выберите модель и задайте системный промпт.

API-ключи хранятся в защищённом хранилище БСП. Подробный порядок установки,
настройка прав и дополнительных сервисов приведены в руководстве пользователя.

[Установка и настройка](https://github.com/andromanpro/1c-ai-connector-guide) ·
[Получение API-ключей](docs/api-keys.md) · [Обновление](docs/releases/README.md)

<a id="quick-start"></a>

## Начало работы

Откройте «Чат с экспертом», выберите эксперта и задайте вопрос.
Отправка выполняется кнопкой или сочетанием **Ctrl+Enter**.
Беседы переключаются в списке слева, панель сворачивается вбок.
Кнопка рядом с вопросом позволяет прикрепить файл.

Разработчики могут вызывать общий коннектор из своего кода.
[Примеры программных вызовов](docs/development/api-examples.md).

<a id="documentation"></a>

## Документация

- [Руководство пользователя](https://github.com/andromanpro/1c-ai-connector-guide)
- [Возможности, форматы провайдеров и ограничения](docs/features.md)
- [Частые вопросы](docs/faq.md)
- [MCP-прокси для stdio-клиентов](https://github.com/andromanpro/1c-ai-connector-mcp-proxy)
- [REST-мост аудитора кода](https://github.com/andromanpro/1c-ai-connector-audit-shim)
- [Материалы для разработчика и планы](docs/development/README.md)
- [Изменения по версиям](docs/releases/README.md)
- [Безопасность и доступ к данным](SECURITY.md)

<a id="quality"></a>

## Проверки

Выпуск **1.9.8** прошёл **1 196 основных тестов через EDT** и **105 проверок под ограниченными ролями**. Расширение установлено и скомпилировано на чистой БСП. Sonar Quality Gate — **OK**, открытых замечаний **0**.

[Квитанция выпуска](VERIFICATION.json) ·
[JUnit и проверочная оснастка](https://github.com/andromanpro/1c-ai-connector-tests/tree/v1.9.8/verification/1.9.8) ·
[Открытые issues](https://github.com/andromanpro/1c-ai-connector/issues)

## Участие в проекте

[Сообщить об ошибке](https://github.com/andromanpro/1c-ai-connector/issues) ·
[Обсудить развитие](https://github.com/andromanpro/1c-ai-connector/discussions)

## 🙏 Благодарности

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
