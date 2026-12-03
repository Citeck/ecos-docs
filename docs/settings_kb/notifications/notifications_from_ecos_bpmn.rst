.. _notification_from_bpmn:

Отправка уведомлений из BPMN (Send Task)
=========================================

.. contents::

1. Общее описание
------------------

Для отправки уведомлений из BPMN-процесса используется элемент **Send Task** — специальный компонент платформы Citeck.

В модели используется стандартный BPMN-элемент ``sendTask``. Его настройки уведомлений задаются расширениями Citeck; при публикации для Camunda он преобразуется в задачу с обработчиком ``SendNotificationDelegate``, который передаёт уведомления в ecos-notifications.

Уведомления отправляются через :ref:`ecos-notifications<notifications>`.

Не следует отправлять уведомления напрямую из кода микросервиса или из скриптов процесса, минуя ecos-notifications.

.. important::

   На данный момент из BPMN Send Task поддерживается только тип уведомления **EMAIL_NOTIFICATION**.
   Указание любого другого типа вызовет ошибку при сохранении или публикации процесса.

Подробное описание компонента в редакторе BPMN — см. :ref:`Уведомление<notification>`.

2. XML-представление Send Task
--------------------------------

В XML BPMN-файла Send Task описывается через элемент ``<bpmn:sendTask>`` с атрибутами
из пространства имён ``ecos:`` (``xmlns:ecos="http://www.citeck.ru/ecos/bpmn/1.0"``).

Ниже приведены фрагменты элементов, которые нужно включить в схему процесса и связать потоками управления. В корневом элементе также должно быть объявлено ``xmlns:bpmn="http://www.omg.org/spec/BPMN/20100524/MODEL"``. Идентификаторы ролей должны существовать у типа документа процесса, а переменные — быть заполнены до выполнения задачи.

Пример — уведомление с получателями по ролям:

.. code-block:: xml

   <bpmn:sendTask
     id="Activity_notify_initiator"
     name="Уведомление инициатору"
     ecos:notificationType="EMAIL_NOTIFICATION"
     ecos:notificationTitle="Уведомление инициатору"
     ecos:notificationBody="Обработка документа завершена. Откройте карточку документа для просмотра результата."
     ecos:notificationLang="ru"
     ecos:notificationTo="[&quot;initiator&quot;]"
     ecos:notificationToExpression="[]"
     ecos:notificationCc="[]"
     ecos:notificationCcExpression="[]"
     ecos:notificationBcc="[]"
     ecos:notificationBccExpression="[]"
     ecos:notificationSendCalendarEvent="false"
     ecos:notificationAdditionalMeta="{}">
   </bpmn:sendTask>

Пример — уведомление с динамическим получателем из переменной процесса:

.. code-block:: xml

   <bpmn:sendTask
     id="Activity_notify_confirmer"
     name="Уведомление согласующему"
     ecos:notificationType="EMAIL_NOTIFICATION"
     ecos:notificationTitle="Требуется согласование"
     ecos:notificationBody="Вам направлен документ на согласование."
     ecos:notificationLang="ru"
     ecos:notificationTo="[]"
     ecos:notificationToExpression="[&quot;${confirmer}&quot;]"
     ecos:notificationCc="[]"
     ecos:notificationCcExpression="[]"
     ecos:notificationBcc="[]"
     ecos:notificationBccExpression="[]"
     ecos:notificationSendCalendarEvent="false"
     ecos:notificationAdditionalMeta="{}">
   </bpmn:sendTask>

Пример — уведомление с явным указанием отправителя из ecos-config:

Этот пример использует артефакты приложения Service Desk: шаблон ``sd-request-create``, роль ``initiator-role`` и конфигурацию ``app/service-desk$send-sd-email-from``. Для другого приложения замените их собственными значениями; указанные артефакты не являются общими настройками платформы.

.. code-block:: xml

   <bpmn:sendTask
     id="Activity_notify_with_from"
     name="Уведомление инициатору о создании заявки"
     ecos:notificationType="EMAIL_NOTIFICATION"
     ecos:notificationTemplate="notifications/template@sd-request-create"
     ecos:notificationLang="ru"
     ecos:notificationFrom="${Config.getNotNull(&quot;app/service-desk$send-sd-email-from&quot;).asText()}"
     ecos:notificationTo="[&quot;initiator-role&quot;]"
     ecos:notificationToExpression="[]"
     ecos:notificationCc="[]"
     ecos:notificationCcExpression="[]"
     ecos:notificationBcc="[]"
     ecos:notificationBccExpression="[]"
     ecos:notificationSendCalendarEvent="false"
     ecos:notificationAdditionalMeta="{}">
   </bpmn:sendTask>

3. Атрибуты Send Task
-----------------------

3.1 Основные атрибуты
~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
   :header-rows: 1
   :widths: 30 70
   :class: tight-table

   * - Атрибут
     - Описание
   * - ``ecos:notificationType``
     - Тип уведомления. Поддерживается только ``EMAIL_NOTIFICATION``.
   * - ``ecos:notificationTemplate``
     - Ссылка на шаблон уведомления в формате ``notifications/template@<id>``.
       Используется для шаблонизации сообщения; ссылка статическая, ``${variable}`` в этом атрибуте не вычисляется. Для прямого содержимого задаются ``notificationTitle`` и ``notificationBody``; не рассчитывайте на ошибку валидации при их одновременном заполнении с шаблоном.
   * - ``ecos:notificationTitle``
     - Заголовок письма напрямую (без шаблона). Только статический текст, без динамических переменных.
   * - ``ecos:notificationBody``
     - Тело письма напрямую (без шаблона). Только статический текст.
   * - ``ecos:notificationLang``
     - Статический код языка шаблона: ``ru``, ``en`` и т.д. Если не указан — берётся язык по умолчанию. Выражение ``${variable}`` здесь не вычисляется.
   * - ``ecos:notificationRecord``
     - Базовый документ для модели шаблона и вычисления ролей получателей и организатора; поддерживает выражение. При пустом результате используется документ процесса.
   * - ``ecos:notificationRecipientsStrategy``
     - ``COMBINED`` (по умолчанию), ``PER_ROLE`` или ``PER_RECIPIENT``. Для раздельной отправки CC/BCC должны быть пустыми.
   * - ``ecos:notificationFrom``
     - Исходящий адрес отправителя. Можно указать напрямую или через expression.
       Если не указан — используется значение по умолчанию из настроек ecos-notifications.
       Поддерживает форматы:

       - ``someAddress@mail.com``
       - ``"Some Name" <someAddress@mail.com>``
       - ``${someExpressionToGetAddress}``
       - ``${Config.getNotNull("app/your-app$your-key").asText()}``

   * - ``ecos:notificationAdditionalMeta``
     - JSON-объект с дополнительными контекстными данными для модели шаблона.
       Значение, начинающееся с ``!str_``, передаётся как строка-константа.
       Пример: ``{"myKey": "!str_someConstant"}``. Добавьте в ``Model`` шаблона ``"myKey": "$myKey"``, затем используйте ``${myKey}`` со значением ``someConstant``.

Итоговый From может быть заменён настройкой ``ecos-notifications.email.from.fixed``. См. :ref:`настройку SMTP и исходящего адреса <ecos-notifications-settings>`.

3.2 Получатели
~~~~~~~~~~~~~~~

Получатели задаются JSON-массивами строк. Атрибуты ``*To``, ``*Cc``, ``*Bcc`` принимают **имена ролей** документа; атрибуты ``*ToExpression``, ``*CcExpression``, ``*BccExpression`` — **выражения** (имя пользователя, email, recordRef или ``${variable}``).

.. list-table::
   :header-rows: 1
   :widths: 35 65
   :class: tight-table

   * - Атрибут
     - Описание
   * - ``ecos:notificationTo``
     - JSON-массив ролей получателей. Платформа резолвит email всех пользователей роли.
       Пример: ``["initiator", "lead-tech-role"]``
   * - ``ecos:notificationToExpression``
     - JSON-массив выражений для получателей.
       Пример: ``["${confirmer}", "${assigneesOfCurrentLine}"]``
   * - ``ecos:notificationCc``
     - JSON-массив ролей для копии (CC).
   * - ``ecos:notificationCcExpression``
     - JSON-массив выражений для копии.
   * - ``ecos:notificationBcc``
     - JSON-массив ролей для скрытой копии (BCC).
   * - ``ecos:notificationBccExpression``
     - JSON-массив выражений для скрытой копии.

Роли и выражения можно комбинировать: идентификаторы ролей — в ``*To``, имена пользователей, ссылки, email и выражения — в ``*ToExpression``. Значение выражения разрешается как получатель, а не как идентификатор роли документа.

Форматы получателей в ``*Expression``-атрибутах:

- ``ivan.petrov`` — имя пользователя
- ``ivan.petrov@company.com`` — email напрямую
- ``GROUP_company_accountant`` — группа (раскрывается в подходящие email её участников)
- ``emodel/authority-group@company_accountant`` — recordRef группы
- ``emodel/person@ivan`` — recordRef пользователя
- ``${someVariable}`` — переменная процесса, содержащая любое из вышеперечисленных значений
- ``${someService.getEmails()},petya.voks`` — несколько через запятую

Для нескольких динамических получателей используйте строку с разделителем ``,`` без пробелов вокруг адресов либо отдельные элементы JSON-массива. Например, ``confirmer = "ivan.petrov"`` для второго XML-примера или ``confirmer = "ivan.petrov,petya.voks"`` для двух пользователей. Не рассчитывайте на автоматическое раскрытие произвольного объекта или коллекции из переменной: после вычисления содержимое разбирается как строковые значения получателей.

``COMBINED`` формирует одно уведомление всем адресатам на стороне BPMN; ``PER_ROLE`` — уведомление каждой непустой роли и отдельную группу адресатов из выражений; ``PER_RECIPIENT`` — уведомление на адрес внутри каждой группы. Один человек в разных ролях может получить несколько сообщений. Для сообщений роли в дополнительной модели доступны ``recipientRoleId`` и ``recipientRoleName`` (мультиязычное название роли). В ``model`` шаблона их можно получить как ``$recipientRoleId`` и ``$recipientRoleName``.

ecos-notifications может дополнительно разделить уведомление по настройкам внешнего портала получателей (``extPortalUrl``), если CC/BCC пусты. Поэтому ``COMBINED`` не гарантирует ровно одно физическое письмо для всех адресатов.

Отключённые пользователи и пустые email отбрасываются при разрешении пользовательских ссылок. Если адресаты не найдены, уведомление может завершиться статусом ``RECIPIENTS_NOT_FOUND``.

Email, указанный напрямую, не проходит проверку ``personDisabled``. Успешное выполнение Send Task означает передачу уведомления сервису, а не подтверждение получения письма адресатом. Результат отправки проверяйте в журнале уведомлений.

4. Приглашение в календарь (iCal)
-----------------------------------

Send Task поддерживает отправку iCal-вложения (приглашения в календарь) вместе с письмом.

В текущей реализации зона организатора преобразуется в UTC или фиксированное целочасовое смещение. При сезонном переводе времени и дробных смещениях проверьте результат в используемом клиенте.

.. code-block:: xml

   <bpmn:sendTask
     id="Activity_meeting_invite"
     name="Приглашение на встречу по согласованию"
     ecos:notificationType="EMAIL_NOTIFICATION"
     ecos:notificationTitle="Приглашение на встречу"
     ecos:notificationBody="Во вложении — приглашение на встречу по согласованию договора."
     ecos:notificationTo="[&quot;initiator&quot;]"
     ecos:notificationToExpression="[]"
     ecos:notificationCc="[]"
     ecos:notificationCcExpression="[]"
     ecos:notificationBcc="[]"
     ecos:notificationBccExpression="[]"
     ecos:notificationLang="ru"
     ecos:notificationSendCalendarEvent="true"
     ecos:notificationCalendarEventSummary="Встреча по согласованию договора"
     ecos:notificationCalendarEventDescription="${meetingDescription}"
     ecos:notificationCalendarEventOrganizer="initiator"
     ecos:notificationCalendarEventDate="${meetingDate}"
     ecos:notificationCalendarEventDuration="PT1H"
     ecos:notificationAdditionalMeta="{}">
   </bpmn:sendTask>

.. list-table::
   :header-rows: 1
   :widths: 40 60
   :class: tight-table

   * - Атрибут
     - Описание
   * - ``ecos:notificationSendCalendarEvent``
     - Включить отправку calendar invite: ``true`` / ``false``.
   * - ``ecos:notificationCalendarEventSummary``
     - Название события в календаре. Поддерживает expression: ``${someVar}``.
   * - ``ecos:notificationCalendarEventDescription``
     - Описание события. Поддерживает expression: ``${someVar}``.
   * - ``ecos:notificationCalendarEventOrganizer``
     - ID роли организатора, например ``initiator``. Если роль содержит несколько пользователей, берётся первый вычисленный email.
   * - ``ecos:notificationCalendarEventOrganizerExpression``
     - Организатор через выражение, например ``${organizerEmail}``, либо имя/email/RecordRef. Если роль организатора также заполнена и дала адрес, она имеет приоритет.
   * - ``ecos:notificationCalendarEventDate``
     - Дата начала события. Переменная процесса типа ``Instant`` или ISO 8601-строка.
       Пример: ``${meetingDate}`` или ``2025-12-01T10:00:00Z``.
       При создании события используется часовой пояс организатора.
   * - ``ecos:notificationCalendarEventDateExpression``
     - Альтернатива ``ecos:notificationCalendarEventDate`` — expression для вычисления даты.
       Должно вернуть непустой ``java.util.Date`` или значение, представимое корректной ISO 8601-строкой Instant. ``null`` приводит к ошибке разбора даты.
   * - ``ecos:notificationCalendarEventDuration``
     - Длительность события в формате `ISO 8601 <https://en.wikipedia.org/wiki/ISO_8601>`_.
       Примеры: ``PT15S``, ``PT1H30M``, ``P14D``.
   * - ``ecos:notificationCalendarEventDurationExpression``
     - Альтернатива ``ecos:notificationCalendarEventDuration`` — expression для длительности.

При включённом приглашении обязательны название, описание, организатор, дата и длительность. Если заданы и основное поле даты/длительности, и альтернативное expression, используется непустое основное поле. Перед публикацией также проверяются тело или шаблон и наличие хотя бы одного из списков To/CC/BCC.

Для примера выше задайте строковую переменную ``meetingDescription`` (например, «Необходимо согласовать договор № 123») и переменную ``meetingDate`` со значением ``Instant``, ``java.util.Date`` или ISO 8601-строкой с часовым поясом. В список участников iCal попадают адресаты To; CC/BCC автоматически участниками события не становятся.

Идентификатор события и номер его версии хранятся в переменных процесса ``eventUid`` и ``eventSequence``. При повторном выполнении используется сохранённый идентификатор и увеличивается версия; при раздельной отправке идентификатор дополнительно различается по роли или получателю.

5. Шаблон уведомления
-----------------------

Ссылка на шаблон задаётся в атрибуте ``ecos:notificationTemplate`` в формате:

.. code-block:: text

   notifications/template@<template-id>

Где ``<template-id>`` — идентификатор из метаданных шаблона. Имя каталога может отличаться. Для локального шаблона используйте полный RecordRef с префиксом области, полученный системой.

Подробно о создании шаблонов — см. :ref:`Шаблоны уведомлений<notification_templates>`.

6. Переменные шаблона
-----------------------

В шаблоне доступны:

  1. **Атрибуты документа** — резолвятся по полю ``model`` метафайла шаблона.
  2. **Переменные процесса** — через ``$process.<имя переменной>`` в ``model``.
  3. **Переменные события** (для event sub-process) — через ``$process.event.<атрибут>``.
  4. **Контекстные переменные**:

     .. list-table::
        :header-rows: 1
        :widths: 35 65
        :class: tight-table

        * - Выражение в ``model``
          - Описание
        * - ``$now``
          - Текущая дата и время.
        * - ``$user``
          - Текущий пользователь системы.
        * - ``$process.webUrl``
          - Значение переменной процесса ``webUrl``, если она задана. Send Task не добавляет её автоматически; это не готовая ссылка на экземпляр процесса. Для формирования ссылок на документы используйте средства шаблонизации уведомлений.
        * - ``$process.someVar``
          - Переменная процесса ``someVar``.
        * - ``$process.event.text``
          - Атрибут события, запустившего уведомление. Например, текст комментария.
        * - ``$process.event._meta.id``
          - ID события.
        * - ``$process.event._meta.type``
          - Тип события.
        * - ``$process.currentRunAsUser``
          - Ссылка на пользователя, от имени которого выполняется Send Task, зафиксированная при подготовке уведомления. Для имени используйте ``$process.currentRunAsUser?disp``.
        * - ``$str.<КОНСТАНТА>``
          - Строковая константа без вычисления. Например: ``$str.APPROVED`` → ``"APPROVED"``.

Пример ``model`` для уведомления по событию добавления комментария:

.. code-block:: json

   {
     "documentDisp":    ".disp",
     "documentCreated": "_created",
     "now":             "$now",
     "user":            "$user",
     "commentText":     "$process.event.text",
     "eventType":       "$process.event._meta.type",
     "currentRunAsUser": "$process.currentRunAsUser"
   }

Для прикрепления вложений из события (например, файлов из комментария):

.. code-block:: json

   {
     "_attachments": "$process.event.attachments[]._as.ref._content{bytes,meta:?json}"
   }

7. Дополнительная модель (additional meta)
---------------------------------------------

Через ``ecos:notificationAdditionalMeta`` можно передать дополнительные данные в шаблон,
не извлекая их из документа или переменных процесса. В ``Model`` шаблона укажите, какие контекстные данные нужно загрузить и под какими именами использовать в Freemarker.

- Ключ — имя контекстного атрибута, доступного в ``Model`` через ``$<ключ>``.
- Значение:

  - Если начинается с ``!str_`` — символы после префикса передаются как строка-константа.
  - Иначе строка преобразуется в RecordRef (``EntityRef``). Атрибуты этой записи можно запрашивать через ``model`` шаблона; само преобразование не загружает все атрибуты.

Значения ``${variable}`` в ``notificationAdditionalMeta`` не вычисляются как выражения процесса. Переменные процесса передаются отдельно в объекте ``process`` и доступны через ``$process.<имя>`` в ``model``. Ключ ``process`` зарезервирован: значение из пользовательского JSON заменяется переменными процесса и снимком ``currentRunAsUser``.

Пример:

.. code-block:: json

   {
     "myConstant": "!str_someValue",
     "relatedDoc":  "emodel/some-type@some-id"
   }

В **Модель / Model** шаблона добавьте:

.. code-block:: json

   {
     "myConstant": "$myConstant",
     "relatedDocName": "$relatedDoc?disp"
   }

После этого ``${myConstant}`` вернёт ``someValue``, а ``${relatedDocName}`` — отображаемое название связанного документа.

Ссылку ``emodel/some-type@some-id`` замените реальной ссылкой на запись вашего стенда.
