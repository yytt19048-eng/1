Оптимизация Confluence
1      Уведомления из Jira в Outlook                                                                                              2
2	Автоматическое обновление Confluence	3
2.1	Через REST API	3
2.2	Через Jira Issues Macro	4
2.3	Через готовые плагины	4
3	Создание писем из Jira в Outlook	4
4	Связать Creatio и Jira без ручной пересылки писем	8


 
1	Уведомления из Jira в Outlook
Что настроить
1) В проектах Jira Analysts и Jira Developers отключить стандартные уведомления для Assignee, Reporter и Watchers на события вроде Issue Updated и Issue Transitioned.
2) Создать отдельные правила Jira Automation для нужных случаев.
3) В правилах сразу задавать точные условия, чтобы письма не уходили лишним людям.
Источник: 
1)	https://support.atlassian.com/cloud-automation/docs/jira-automation-actions/ 
2)	https://support.atlassian.com/jira-cloud-administration/docs/configure-email-notifications-for-a-custom-event/
Правило для Jira Analysts
Триггер: Issue created - задача создана.
Условия: не нужны, если письмо должно отправляться для любой новой задачи.
Кому: {{issue.reporter.emailAddress}} или нужная группа.
Тема: «Новая задача создана: {{issue.key}}».
Тело: обычный текст или HTML с основной информацией о задаче.
Источник: https://confluence.atlassian.com/spaces/automationkb/pages/1455886778/Automation+rule+Send+email+to+specific+group+when+issue+is+transitioned+from+specific+status+to+another 
Правило для Jira Developers
Триггер: Issue transitioned - задача переведена на другой этап.
Условие: например, Status = «Ready for QA».
Кому: {{issue.assignee.emailAddress}} или нужная внешняя группа.
Тема: «Задача {{issue.key}} переведена на этап контроля качества».
Тело: описание изменений и ссылка на задачу.
Источник: https://confluence.atlassian.com/spaces/automationkb/pages/1455886778/Automation+rule+Send+email+to+specific+group+when+issue+is+transitioned+from+specific+status+to+another 
Важно для производительности
Самые строгие условия JQL лучше ставить в начале правила. Тогда Jira не будет лишний раз запускать автоматизацию для неподходящих задач, и будет расходоваться меньше лимитов.
Источник: https://confluence.atlassian.com/spaces/AUTOMATION/pages/993924697/Best+practices+for+optimizing+automation+rules 
2	Автоматическое обновление Confluence
2.1	Через REST API
Jira Automation может найти нужную страницу Confluence, прочитать её содержимое, изменить нужную часть и сохранить новую версию.
Источник: 
https://community.atlassian.com/forums/Automation-articles/Jira-Automation-Updating-a-Confluence-page-with-information-from/ba-p/2660113 
Шаг 1. Найти страницу
Jira отправляет GET-запрос:
https://<domain>.atlassian.net/wiki/api/v2/pages?title={{issue.key}}
Из ответа берётся ID страницы: {{webResponse.body.results.get(0).id}}.
Источник:
https://community.atlassian.com/forums/Automation-articles/Jira-Automation-Updating-a-Confluence-page-with-information-from/ba-p/2660113 
Шаг 2. Прочитать текущую страницу
Сначала нужно получить текущую версию и содержимое страницы. Используется GET-запрос к странице с параметром body-format=storage. Это важно, потому что PUT перезаписывает содержимое страницы.
Шаг 3. Сохранить изменения
После изменения отправляется PUT-запрос. Номер версии страницы нужно увеличить на 1. Иначе Confluence может не принять изменение.
Проблема при частых изменениях
Если несколько задач одновременно меняют одну страницу, возможен конфликт версий. В таком случае рекомендуется добавить задержку между действиями автоматизации.
2.2	Через Jira Issues Macro
Если не нужно физически менять текст страницы, можно вставить Jira Issues Macro и показать на странице данные из Jira через JQL. Тогда при изменении задачи информация на странице обновляется сама.
Источник: 
https://community.atlassian.com/forums/Jira-articles/Automating-the-creation-of-a-Confluence-page-linked-to-a-Jira/ba-p/1760738 
2.3	Через готовые плагины
Можно использовать готовые плагины, например Elements Publish или Autopage. Они берут на себя большую часть технической работы по синхронизации Jira и Confluence.
Источник: 
https://doc.elements-apps.com/publish-to-confluence/create-confluence-pages-with-automation 
3	Создание писем из Jira в Outlook
Что в итоге должно происходить
Когда задача в Jira переходит на нужный этап, Jira Automation отправляет данные в Power Automate. Power Automate получает информацию о задаче и её вложениях, создаёт черновик письма в Outlook через Microsoft Graph и добавляет в него реальные файлы. Сотруднику остаётся открыть черновик, проверить адресата, тему и файлы и нажать «Отправить». Microsoft Graph поддерживает создание черновика сообщения и последующее добавление вложений. 
Источник: 
https://learn.microsoft.com/en-us/graph/api/user-post-messages?view=graph-rest-1.0 
Шаг 1. Определить точку запуска в Jira
Процесс запускается при переводе задачи в статус «Реализовано»
Источник: 
https://support.atlassian.com/cloud-automation/docs/jira-automation-triggers/ 
Шаг 2. Подготовить данные, которые Jira будет отправлять
В веб-запросе из Jira стоит передавать минимум: ключ задачи, название задачи, описание, адрес будущего получателя и список вложений. Также полезно передать ссылку на задачу и идентификатор сотрудника, для которого создаётся черновик. Важно заранее определить, какое поле Jira хранит адрес получателя.
Источник: 
https://support.atlassian.com/cloud-automation/docs/what-third-party-applications-can-i-integrate-with/ 
Шаг 3. Создать входящий webhook в Power Automate
В Power Automate создаётся отдельный cloud flow, который принимает HTTP-запрос от Jira. На входе должен быть JSON с данными задачи. Практически удобно сразу определить схему JSON, чтобы следующие шаги потока видели поля задачи и список вложений как отдельные значения.
Шаг 4. Связать Jira и Power Automate
В Jira Automation используется действие Send web request и POST-запрос в URL Power Automate. В теле запроса передаётся JSON. На этом этапе нужно отдельно проверить, что запрос доходит до Power Automate и что все поля заполнены. Рекомендуется сначала тестировать без вложений - только с ключом задачи, темой и получателем - а уже потом добавлять файлы.
Шаг 5. Настроить безопасность webhook
Не стоит оставлять URL потока открытым без защиты. У входящих webhook в Atlassian Automation есть отдельный секрет, который рекомендуется передавать заголовком X-Automation-Webhook-Token. Аналогично, для Power Automate нужно использовать предусмотренный механизм аутентификации и не хранить секреты прямо в тексте правила или в открытых полях Jira.
Источник: 
https://support.atlassian.com/cloud-automation/docs/configure-the-incoming-webhook-trigger-in-atlassian-automation/ 
Шаг 6. Получить файлы из Jira
После получения JSON Power Automate должен понять, какие файлы прикрепить. Практически безопаснее передавать идентификаторы или URL вложений, а затем для каждого файла получать содержимое отдельно. Поток должен пройти по списку вложений, скачать каждый файл и временно держать его в памяти/переменной потока до момента добавления в письмо.
Источник: 
https://support.atlassian.com/jira/kb/how-to-send-customers-a-notification-with-the-most-recent-attachment-using-automation/ 
Шаг 7. Создать черновик Outlook
Через Microsoft Graph создаётся новое сообщение в статусе черновика. В него передаются получатель, тема и тело письма. По документации Microsoft Graph операция создания сообщения по умолчанию сохраняет его в папке Drafts, после чего черновик можно дополнить вложениями и отправить отдельно.
Источник: 
https://learn.microsoft.com/en-us/graph/api/user-post-messages?view=graph-rest-1.0 
Шаг 8. Добавить настоящие вложения
Для каждого файла Power Automate должен передать в Microsoft Graph имя файла, тип содержимого и само содержимое файла в Base64 для file attachment. Microsoft Graph позволяет добавлять вложение к уже созданному черновику через коллекцию attachments.
Источник: 
https://learn.microsoft.com/ru-ru/graph/api/message-post-attachments?view=graph-rest-1.0 
Шаг 9. Сохранить черновик и передать его сотруднику
После добавления всех файлов поток ничего не отправляет автоматически. Он оставляет письмо в Drafts. Сотрудник открывает его в Outlook, проверяет адресата, тему, текст и список файлов и вручную отправляет письмо. Такой режим удобнее, когда перед отправкой нужен контроль человеком.
Источник: 
https://learn.microsoft.com/en-us/graph/api/user-post-messages?view=graph-rest-1.0 
Шаг 10. Настроить обработку ошибок
Нужно отдельно обработать хотя бы четыре ситуации: файл не найден в Jira; один из файлов слишком большой; Power Automate не смог создать черновик; Microsoft Graph вернул ошибку при добавлении вложения. Лучше строить поток так, чтобы при ошибке письмо не отправлялось, а ошибка попадала в журнал или в отдельное уведомление ответственному сотруднику.
Источник: 
https://learn.microsoft.com/en-us/graph/api/message-post-attachments?view=graph-rest-1.0 
Шаг 11. Протестировать до запуска
Сначала проверить один тестовый статус и один небольшой файл. Затем проверить несколько вложений, кириллицу в названии файла, отсутствие вложений и ошибочный URL. После успешного теста проверить реальный сценарий с несколькими пользователями и убедиться, что черновик создаётся именно в нужном почтовом ящике.
Рекомендуемая схема
Jira Analysts → переход задачи на нужный статус → Jira Automation / Send web request → Power Automate → получение данных задачи → получение файлов → Microsoft Graph / создание черновика → добавление вложений → Drafts Outlook → ручная проверка сотрудником → отправка.
Что нужно подготовить до внедрения
1) точный статус Jira, который запускает процесс; 2) поле с адресом получателя; 3) список данных, которые должны попасть в письмо; 4) способ получения вложений из Jira; 5) Power Automate flow; 6) права Microsoft Graph для работы с почтовым ящиком; 7) правила безопасности для секретов; 8) тестовый ящик и тестовые файлы.
Важное ограничение
Перед промышленным запуском отдельно проверьте ограничения Microsoft Graph и вашей лицензии Power Automate по размерам писем, вложений и используемым коннекторам. В исходном материале такой сценарий предложен как способ получить именно физические вложения в черновике; конкретные лимиты и лицензирование зависят от вашей конфигурации Microsoft 365.
Источник: 
 https://learn.microsoft.com/en-us/graph/api/message-post-attachments?view=graph-rest-1.0 
4	Связать Creatio и Jira без ручной пересылки писем
Что хотим получить
Сейчас информация проходит через Outlook: аналитик отправляет письмо в поддержку, в Creatio создаётся обращение, а разработчик затем отдельно создаёт задачу в Jira Developers. В результате один и тот же номер и описание приходится переносить руками. Цель новой схемы - сделать так, чтобы Jira, Creatio и Jira Developers обменивались данными автоматически.
Источник:
https://academy.creatio.com/guides/dev/development-on-creatio-platform/architecture/development-in-creatio/integrations 
Как будет работать новый процесс
Jira Analysts → Webhook → Creatio → номер обращения HD → возврат номера в Jira Analysts → автоматическое создание/копирование задачи в Jira Developers → связь между задачами. Outlook в этой цепочке не используется как транспорт данных.
Источник: 
https://academy.creatio.com/guides/no-code-customization/8.0/base-integrations/webhook-service-integration/overview 
Шаг 1. Определить момент запуска
Сначала нужно выбрать конкретный этап в Jira Analysts, после которого задача должна передаваться в Creatio. Например: «Передать в поддержку» или другой рабочий статус. В Jira Automation создаётся правило с триггером перехода задачи. Важно, чтобы правило срабатывало только на нужный переход, а не на любое изменение задачи.
Источник: 
https://support.atlassian.com/cloud-automation/docs/jira-automation-triggers/ 
Шаг 2. Подготовить данные для Creatio
Из Jira в Creatio нужно передать только то, что действительно нужно для создания обращения. В исходном материале предлагается передавать как минимум: ключ задачи Jira, описание требований и другие метаданные. На практике стоит сразу определить отдельные поля для ключа Jira, темы, описания, приоритета, аналитика и ссылки на исходную задачу.
Источник: 
https://academy.creatio.com/guides/no-code-customization/8.0/base-integrations/webhook-service-integration/overview 
Шаг 3. Создать Webhook из Jira в Creatio
В Jira Automation добавляется действие Send Web Request. Оно отправляет POST-запрос в опубликованный Webhook Creatio. В теле запроса передаётся JSON с данными задачи. Для внедрения сначала рекомендуется проверить тестовый запрос на одной задаче и убедиться, что Creatio корректно принимает и разбирает все нужные поля.
Источник: 
https://academy.creatio.com/guides/no-code-customization/8.0/base-integrations/webhook-service-integration/overview 
Шаг 4. Настроить вход Webhook в Creatio
В Creatio создаётся сервис, который принимает внешний Webhook и запускает нужный бизнес-процесс. Полученные поля нужно связать с полями будущего обращения. Например, ключ Jira записывается в отдельное поле внешнего идентификатора, описание - в описание обращения, а тема Jira - в заголовок обращения. Это позволит позже однозначно понять, от какой задачи Jira появилось обращение.
Источник: 
https://academy.creatio.com/guides/no-code-customization/8.0/base-integrations/webhook-service-integration/process-webhooks 
Шаг 5. Автоматически создать обращение в Creatio
После получения Webhook Creatio запускает бизнес-процесс и создаёт новое обращение. Номер обращения, например HD-20485, присваивается уже на стороне Creatio. Важный момент: номер HD не должен формироваться в Jira вручную - его источником должна оставаться Creatio.

Источник: 
https://academy.creatio.com/guides/no-code-customization/8.0/base-integrations/webhook-service-integration/process-webhooks 
Шаг 6. Сохранить связь между Jira и Creatio
Чтобы позже не потерять связь между системами, в Creatio желательно сохранить Jira Issue Key, а в Jira создать отдельное поле вроде «Номер обращения Creatio». Тогда в обеих системах будет видно, какая задача Jira соответствует какому обращению Creatio.
Источник: 
https://marketplace.creatio.com/app/banza-jira-connector-creatio 
Шаг 7. Вернуть номер HD обратно в Jira
После того как обращение создано и Creatio получил номер HD, его бизнес-процесс должен вызвать Jira REST API. В исходном материале для этого предлагается метод PUT к /rest/api/2/issue/{issueKey}. В запросе обновляется исходная задача Jira Analysts, а номер HD записывается в отдельное пользовательское поле.
Источник: 
https://academy.creatio.com/guides/no-code-customization/base-integrations/web-services/set-up-the-rest-web-service-integration 
Как выглядит обратный запрос
Логика простая: Creatio знает номер обращения HD и ключ исходной задачи Jira → Creatio отправляет запрос в Jira → Jira находит задачу по ключу → Jira записывает HD в поле «Номер обращения Creatio». После этого исходная задача Jira уже содержит ссылку на обращение в поддержке.
Источник: 
https://academy.creatio.com/guides/no-code-customization/bpm-tools/process-elements-reference/system-actions/call-web-service-process-element 
Шаг 8. Проверить, что номер действительно записался
После PUT-запроса стоит проверить ответ Jira. Если API вернул ошибку, Creatio не должен считать процесс завершённым. Лучше предусмотреть отдельную ветку ошибки: сохранить текст ошибки и повторить запрос позже либо передать информацию ответственному сотруднику.

Источник: 
https://academy.creatio.com/guides/no-code-customization/base-integrations/web-services/set-up-the-rest-web-service-integration 
Шаг 9. Создать задачу для разработчиков
После получения номера HD в Jira Analysts запускается следующий этап процесса: задача должна автоматически появиться в Jira Developers. В исходном материале для этого предлагается Elements Copy & Sync. При копировании можно передавать ключевые поля аналитической задачи, включая номер HD и описание.
Источник: 
https://community.atlassian.com/forums/App-Central-articles/How-to-synchronize-work-at-scale-in-Jira-with-Elements-Copy-amp/ba-p/3185679 
Что именно копировать в Jira Developers
Минимальный набор: название задачи, описание, номер обращения HD, ссылка на исходную задачу Jira Analysts, приоритет и другие поля, которые нужны разработчику. Важно заранее определить, какие поля являются общими для обеих задач, а какие должны изменяться независимо.
Источник: 
https://www.atlassian.com/software/jira/automation-template-library/sync-work 
Шаг 10. Создать постоянную связь между двумя задачами
Копирование само по себе недостаточно. Между задачей аналитика и задачей разработчика должна оставаться связь. В исходном материале предлагаются типы Parent-Child или Relates. Тогда аналитик сможет открыть свою задачу и увидеть, какая задача создана у разработчика, а разработчик сможет перейти обратно к исходной задаче.
Источник: 
https://community.atlassian.com/forums/App-Central-articles/How-to-synchronize-work-at-scale-in-Jira-with-Elements-Copy-amp/ba-p/3185679 
Шаг 11. Что происходит после создания задачи разработчика
После этого процесс становится сквозным: аналитик работает со своей задачей Jira Analysts, в ней виден номер HD, в Creatio находится соответствующее обращение, а в Jira Developers появляется связанная задача разработчика. При необходимости можно дополнительно настроить синхронизацию отдельных полей или статусов между связанными задачами.
Источник: 
https://www.atlassian.com/software/jira/automation-template-library/sync-work 
Шаг 12. Что делать с Outlook
Outlook из технической цепочки лучше убрать. Его можно оставить только как средство коммуникации с человеком, но не как способ переносить ключевые данные между Jira и Creatio. Все данные, которые нужны системам для работы, должны передаваться через Webhook и REST API.
Источник: 
https://academy.creatio.com/guides/dev/development-on-creatio-platform/architecture/development-in-creatio/integrations 
Безопасность интеграции
Для промышленного запуска нужно отдельно настроить доступы к Jira API и Creatio Webhook. Токены и ключи API не следует хранить в открытом виде в текстах задач. Доступ сервисных учётных записей должен быть минимально необходимым: Jira - только нужные операции с задачами, Creatio - только нужные операции с обращениями.
Источник: 
https://academy.creatio.com/guides/dev/development-on-creatio-platform/architecture/development-in-creatio/integrations 
Обработка ошибок
Нужно заранее предусмотреть, что будет, если: Webhook не дошёл до Creatio; Creatio не создал обращение; номер HD не вернулся в Jira; Jira не принял обновление; задача разработчика не создалась. В каждом случае должен сохраняться понятный статус ошибки, чтобы не получить ситуацию, когда одна система считает процесс успешным, а другая - нет.
Источник: 
https://academy.creatio.com/guides/no-code-customization/base-integrations/web-services/set-up-the-rest-web-service-integration 
Как внедрять поэтапно
Этап 1: сделать только Jira Analysts → Creatio и проверить создание обращения. 
Этап 2: добавить обратную запись номера HD в Jira.
Этап 3: проверить повторные вызовы и ошибки.
Этап 4: подключить автоматическое создание задачи в Jira Developers. 
Этап 5: добавить связь между задачами и нужную синхронизацию полей.
Этап 6: после успешного теста отключать старую ручную пересылку через Outlook.
Что подготовить перед началом работ
1) точный статус Jira, запускающий передачу; 2) список полей, уходящих в Creatio; 3) Webhook Creatio; 4) бизнес-процесс создания обращения; 5) поле Jira для номера HD; 6) сервисную учётную запись и доступ к Jira REST API; 7) правило копирования задачи в Jira Developers; 8) правила связывания задач; 9) тестовую пару Jira/Creatio для проверки всего сценария.
Итоговая схема
Jira Analysts → переход на нужный статус → Jira Automation / Send Web Request → Creatio Webhook → создание обращения → Creatio получает номер HD → Creatio вызывает Jira REST API → HD записывается в Jira Analysts → задача копируется в Jira Developers → задачи связываются → команды работают с одной сквозной цепочкой.

