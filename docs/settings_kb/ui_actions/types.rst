.. _ui_actions_types:

Типы действий
=============

Справочник по встроенным типам действий Citeck: идентификатор типа (``type``) и доступные параметры ``config``.

Поддержка режима определяется методами исполнителя. Флажок ``features`` может запретить режим, но не добавляет отсутствующую реализацию. См. :ref:`Общие настройки <ui_actions_frontend_settings>`.

.. contents::
    :depth: 3

Обзор типов
-----------

Типы, для которых ниже есть подробное описание, оформлены ссылками.

Просмотр и навигация
~~~~~~~~~~~~~~~~~~~~

.. list-table::
      :widths: 10 20
      :header-rows: 1
      :class: tight-table

      * - Тип
        - Что делает
      * - `view`_
        - открыть запись
      * - ``open-in-background`` (`см. <Типы без дополнительных параметров_>`__)
        - открыть в фоновой вкладке
      * - `open-url`_
        - перейти по URL
      * - `content-preview-modal`_
        - предпросмотр контента в модальном окне
      * - `view-card-template`_
        - просмотр печатной формы карточки
      * - ``view-menu`` (`см. <Типы без дополнительных параметров_>`__)
        - просмотр меню

Создание и редактирование
~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
      :widths: 10 20
      :header-rows: 1
      :class: tight-table

      * - Тип
        - Что делает
      * - `create`_
        - создать запись
      * - `edit`_
        - редактировать
      * - ``edit-json``
        - редактировать JSON
      * - ``edit-menu`` (`см. <Типы без дополнительных параметров_>`__)
        - редактировать меню
      * - ``edit-journal-preset``
        - редактировать пресет журнала
      * - ``edit-permissions``
        - права на запись
      * - ``edit-type-permissions``
        - права на тип
      * - ``change-user-password`` (`см. <Типы без дополнительных параметров_>`__)
        - зарегистрированный обработчик без реализации выполнения
      * - ``record-copy``
        - копировать запись
      * - ``module-copy``
        - копировать ECOS-модуль
      * - `save-as-case-template`_
        - сохранить как шаблон кейса
      * - ``upload-new-version`` (`см. <Типы без дополнительных параметров_>`__)
        - загрузить новую версию
      * - ``debug-form``
        - отладка формы

Удаление и выгрузка
~~~~~~~~~~~~~~~~~~~

.. list-table::
      :widths: 10 20
      :header-rows: 1
      :class: tight-table

      * - Тип
        - Что делает
      * - `delete`_
        - удалить
      * - `download`_
        - скачать
      * - ``download-zip``
        - скачать архивом
      * - `download-by-template`_
        - скачать по шаблону
      * - `download-card-template`_
        - скачать печатную форму
      * - ``records-export``
        - экспорт записей

Серверные и скриптовые действия
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
      :widths: 10 20
      :header-rows: 1
      :class: tight-table

      * - Тип
        - Что делает
      * - `mutate`_
        - изменить атрибуты
      * - `fetch`_
        - HTTP-запрос
      * - `script`_
        - выполнить JS-скрипт
      * - `transform`_
        - трансформация
      * - ``server-group-action``, ``server-group-action-v2``
        - групповое серверное действие
      * - `user-event`_
        - пользовательское событие
      * - `assoc-action`_
        - действие над ассоциацией
      * - ``customUiAction``
        - адаптер UI-действия; текущая реализация поддерживает ``config.actionId: migration``
      * - ``migration``
        - миграция токена
      * - `attribute-actions`_
        - загрузить действия из атрибута записи (алиас ``record-actions``)

Бизнес-процессы и задачи
~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
      :widths: 10 20
      :header-rows: 1
      :class: tight-table

      * - Тип
        - Что делает
      * - `task-outcome`_
        - завершить задачу с выбранным вариантом
      * - `tasks-actions`_
        - загрузить варианты завершения задач
      * - `open-submit-form`_
        - открыть форму с отправкой на рассмотрение
      * - ``open-task-actions``
        - открыть действия задачи
      * - ``set-task-assignee``
        - назначить исполнителя задачи
      * - ``edit-task-assignee``
        - изменить исполнителя задачи
      * - `view-business-process`_
        - просмотреть бизнес-процесс
      * - ``cancel-business-process`` (`см. <Типы без дополнительных параметров_>`__)
        - отменить бизнес-процесс

Общедоступные действия
------------------------

view
~~~~~~~~~

id типа: ``view``

.. list-table::
      :widths: 10 10
      :header-rows: 1
      :class: tight-table
      :align: center

      * - Описание
        - Конфигурация
      * - Открыть запись на просмотр.
        -
           | Дополнительные параметры для config:
           | **background: Bool** - открыть запись в новой вкладке приложения в фоновом режиме;
           | **reopen: Bool** - открыть запись в текущей вкладке приложения;
           | **newBrowserTab: Bool** - открыть запись в новой вкладке браузера
           | **reopenBrowserTab: Bool** - открыть запись в текущей вкладке браузера (с перезагрузкой страницы).
           | **viewType: String** - ``task-document-dashboard`` открывает документ задачи; ``view-task`` разрешает запись задачи в документ или процесс. Без значения открывается карточка переданной записи.


edit
~~~~~~~~~~

id типа: ``edit``

.. list-table::
      :widths: 10 10
      :header-rows: 1
      :class: tight-table
      :align: center

      * - Описание
        - Конфигурация
      * -
          | Открывает форму редактирования записи в модальном окне.
          | Доступно только для ``execForRecord``: групповое редактирование не поддерживается.
        - | **formId: String** - форма, которой редактировать запись. По умолчанию - форма записи;
          | **recordId: String** - редактировать другую запись вместо записи действия;
          | **mode: String** - значение ``task`` включает режим задачи;
          | **saveOnSubmit: Bool** - ``false`` - форма не сохраняет запись сама (по умолчанию ``true``);
          | **attributes: Object<String, String>** - атрибуты, которые будут переданы в форму редактирования. Необязательный параметр;
          | **recordsToReset: String[]** - ссылки на записи, у которых после успешного редактирования сбрасывается кэш.

.. note::

   Колбэки формы (``onFormCancel``, ``onAfterHideModal``, ``onPreSettingSubmit``, ``handlers``) - функции, поэтому в JSON-конфигурации действия их не задать. Они передаются только при вызове действия из кода.

Какая форма открывается
^^^^^^^^^^^^^^^^^^^^^^^^^^

Условия проверяются сверху вниз, срабатывает первое подходящее:

.. list-table::
      :widths: 10 10
      :header-rows: 1
      :class: tight-table
      :align: center

      * - Условие
        - Что открывается
      * - ``config.mode: task``
        - форма задачи с панелью назначения
      * - не указан ``formId``, а запись - дашборд
        - специальный редактор дашборда
      * - все остальные случаи
        - обычная форма редактирования

Если указан ``formId``, редактор дашборда не используется: у дашборда тоже откроется указанная форма.

Кастомная форма (formId)
^^^^^^^^^^^^^^^^^^^^^^^^^^^

.. tab-set::

   .. tab-item:: YAML

      .. code-block:: yaml

          id: edit-contract-details
          type: edit
          name:
            ru: Редактировать договор
          config:
            formId: contract-details

   .. tab-item:: JSON

      Значение ``config`` на вкладке **Конфигурация / Config** формы действия (в полном артефакте этот объект нужно вложить в поле ``config``):

      .. code-block:: json

          { "formId": "custom-edit" }

* ``formId`` можно указать как локальный id (``custom-edit``) или как полную ссылку (``uiserv/form@custom-edit``).
* Указанная форма меняет только то, *какой формой* редактировать. Запись остаётся прежней: текущая запись действия или ``config.recordId``.
* Если указана ``formId``, проверяется наличие самой этой формы, поэтому запись без формы по умолчанию тоже можно редактировать.
* Если формы нет или запрос не выполнился, показывается уведомление об ошибке. Форма по умолчанию вместо неё не подставляется.
* Сохранение, отмена, передача ``attributes`` и проверка прав работают так же, как без ``formId``.
* В режиме задачи ``formId`` тоже учитывается, панель назначения при этом остаётся.

Режим задачи
^^^^^^^^^^^^^^

Id задачи берётся из атрибута ``cm:name`` записи:

* если атрибут пустой, пользователь получает уведомление об ошибке;
* если форма отсутствует или недоступна, действие завершается с результатом ``false`` и уведомлением об ошибке.

Это legacy-ветка, которая строит ссылку ``eproc/wftask@<cm:name>``. Для завершения современных задач используйте ``tasks-actions`` / ``task-outcome``; произвольная ссылка ``eproc/proc-task@…`` не заменяет ожидаемый этой веткой атрибут ``cm:name``.

Результат действия
^^^^^^^^^^^^^^^^^^^^

Действие возвращает ``true``, если форму отправили, и ``false``, если её закрыли без сохранения. Только при ``true`` сбрасывается кэш записей из ``recordsToReset`` и отправляется событие ``RECORD_ACTION_COMPLETED``.

Проверка ``permissions._has.Write`` выполняется перед открытием обычной формы. Для журналов (``uiserv/journal@…``) и досок (``uiserv/board@…``) при отсутствии прав открываются предварительные настройки. Для остальных записей этот клиентский механизм не блокирует открытие формы; права на сохранение проверяет соответствующий серверный источник.


download
~~~~~~~~~~~~~~

id типа: ``download``

.. list-table::
      :widths: 10 10
      :header-rows: 1
      :class: tight-table
      :align: center

      * - Описание
        - Конфигурация
      * -
           | Скачать некоторый контент связанный (или не связанный) с записью.
           | По умолчанию скачивается контент записи
        - | **url** - URL для скачивания. Можно добавлять ``${recordRef}`` для подстановки текущей записи.
          | **filename** (алиас **fileName**) - имя скачиваемого файла.
          | **downloadType** - ``base64``, ``ecos_module`` или ``text``; без специального режима используется URL или основной контент записи.
          | **attribute** - атрибут содержимого: по умолчанию ``data`` для ``base64`` и ``?json`` для ``text``.
          | **extension** - расширение при формировании имени в режимах ``base64`` и ``text``; для ``text`` по умолчанию ``json``.

Доступно только для ``execForRecord``. В режиме ``ecos_module`` выгружается JSON модуля; в режиме ``text`` нестроковое значение сериализуется в JSON. Исполнитель возвращает ``false`` после запуска скачивания.

delete
~~~~~~~~~~~~

id типа: ``delete``

.. list-table::
      :widths: 10 10
      :header-rows: 1
      :class: tight-table
      :align: center

      * - Описание
        - Конфигурация
      * - Удалить запись
        -
          .. code-block:: json

            {
              "config" : {
                  "isWaitResponse" : false,
                  "withoutConfirm" : true
              },
              "type" : "delete"
            }

          | **isWaitResponse** - ожидание ответа удаления (по умолчанию ``true``)
          | **withoutConfirm** - удаление без подтверждения (по умолчанию ``false``)

download-card-template
~~~~~~~~~~~~~~~~~~~~~~~~~~~

id типа: ``download-card-template``

.. list-table::
      :widths: 10 10
      :header-rows: 1
      :class: tight-table
      :align: center

      * - Описание
        - Конфигурация
      * -
          | Скачать печатную версию документа
        - | **templateType** - тип шаблона
          | **format** - формат (html, pdf, pdf2, docx)

download-by-template
~~~~~~~~~~~~~~~~~~~~~~~~~~~

id типа: ``download-by-template``

.. list-table::
      :widths: 10 10
      :header-rows: 1
      :class: tight-table
      :align: center

      * - Описание
        - Конфигурация
      * -
          | Скачать документ по шаблону
        - | **templateRef** - ссылка на шаблон
          | **resultName** - имя файла, который будет скачан
          | **requestParams** - дополнительные параметры. В текущем исполнителе они присваиваются объекту Records напрямую, без ``att(...)``; их отправку как атрибутов серверного запроса нельзя считать гарантированной.

Если ``resultName`` не задан, используется ``?disp`` текущей записи. Данные для заполнения загружаются по ``model`` выбранного шаблона, выполнение делегируется ``transformations/fill-template``.

view-card-template
~~~~~~~~~~~~~~~~~~~~~~~~~

id типа: ``view-card-template``

.. list-table::
      :widths: 10 10
      :header-rows: 1
      :class: tight-table
      :align: center

      * - Описание
        - Конфигурация
      * -
          | Просмотр печатной версии документа в новой вкладке браузера
          | (возвращаемый документ такой же как для события ``download-card-template``)
        - | **templateType** - тип шаблона
          | **format** - формат (html, pdf, pdf2, docx)
          | **includeTimezone** (по умолчанию - ``true``)

``download-card-template`` и ``view-card-template`` используют legacy endpoint печатных форм через прокси Alfresco (``citeck/print/metadata-printpdf``). Они требуют соответствующей серверной интеграции; сами по себе эти типы не обеспечивают печать в установке без Alfresco. Для шаблонов сервиса transformations см. ``download-by-template``.

create
~~~~~~~~~~

id типа: ``create``

.. list-table::
      :widths: 10 10
      :header-rows: 1
      :class: tight-table
      :align: center

      * - Описание
        - Конфигурация
      * -
          | Действие для создания нового документа.
          | Обычно применяется когда требуется создать новый документ, в котором некоторые поля будут предзаполнены из данных текущего открытого документа.
        - | **typeRef: String** - тип данных для создания в основном режиме;
          | **createVariantId: String** - Идентификатор варианта создания для типа. Если не указан, то используется первый доступный вариант
          | **createVariant: Object** - Вариант создания для ситуаций, когда ни один вариант создания из типа не походит и требуется его полностью определить в действии
          | **attributes: Object** - Предопределенные атрибуты для создания новой сущности. Для прокидывания атрибутов с текущей записи (т.е. той, с которой выполняется действие) на форму создания можно использовать вставки вида ``${attribute_name}``
          | **options: Object** - Опции формы
          | **redirectToPage: Bool** - перейти на карточку созданной записи после отправки формы; по умолчанию ``true``.
          |
          | **Пример:**
          |
          | Создание сущности с типом emodel/type@request-to-manager и проставлением в атрибут "incident" ссылки на текущий документ

            .. code-block:: yaml

                id: request-to-manager
                name:
                  en: Request to manager
                  ru: Запрос руководителю
                type: create
                config:
                  typeRef: emodel/type@request-to-manager
                  redirectToPage: false
                  attributes:
                    incident: "${?id}"

Если ``typeRef`` не задан, используется legacy-ветка с ``formId`` или ``formKey`` и ``recordRef`` создаваемой записи. Для новых конфигураций используйте режим создания по типу. Действие реализует только ``execForRecord``.


save-as-case-template
~~~~~~~~~~~~~~~~~~~~~~~~~~

id типа: ``save-as-case-template``

.. list-table::
      :widths: 10 10
      :header-rows: 1
      :class: tight-table
      :align: center

      * - Описание
        - Конфигурация
      * -
          | Создается шаблон, затем по условию конфигурации - скачивание или переход на дашборд.
        - | **download**
          | По умолчанию скачивается контент записи.

              * ``true`` (по умолчанию) - скачивается шаблон;
              * ``false`` - редирект на дашборд шаблона

open-url
~~~~~~~~~~~~~~

id типа: ``open-url``

.. list-table::
      :widths: 10 10
      :header-rows: 1
      :class: tight-table
      :align: center

      * - Описание
        - Конфигурация
      * -
          | Открывает относительный или абсолютный URL. Только ``execForRecord``.
        - | **url** - обязательный URL; можно добавлять ``${recordRef}`` для подстановки текущей записи.
          | **args** - дополнительные параметры URL.
          | **target** - цель открытия; по умолчанию ``_blank``.
          | **withinEcosTab: Bool** - ``true`` открывает URL через вкладки приложения; иначе используется ``window.open``.
          | **openNewTab: Bool** - при ``withinEcosTab: true`` явно запрашивает новую вкладку приложения. Новая вкладка также выбирается при незаданном ``target`` или ``target: _blank``.

При наличии ``args`` исполнитель добавляет ``?`` к ``url``. Задайте URL без строки запроса, а все параметры передайте в ``args``, чтобы не получить два знака ``?``.


assoc-action
~~~~~~~~~~~~~~~~~

id типа: ``assoc-action``

.. list-table::
      :widths: 10 10
      :header-rows: 1
      :class: tight-table
      :align: center

      * - Описание
        - Конфигурация
      * -
          | Выполняет действие над указанной ассоциацией.
        - | **assoc** - ассоциация
          | **action** - объект действия

content-preview-modal
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

id типа: ``content-preview-modal``

.. list-table::
      :widths: 10 10
      :header-rows: 1
      :class: tight-table
      :align: center

      * - Описание
        - Конфигурация
      * -
          | Модальное окно с предпросмотром документа.
          | В конфигурации действия ожидается поле **scale**.
          | Возможные значения:
              | **auto**
              | **0…4**
              | **page-fit**
              | **page-height**
              | **page-width**
        - | **scale** - масштаб предпросмотра. Запись берётся из ``record.id`` действия; поле ``config.recordRef`` не используется.


fetch
~~~~~~~~~~~

id типа: ``fetch``

.. list-table::
      :widths: 10 10
      :header-rows: 1
      :class: tight-table
      :align: center

      * - Описание
        - Конфигурация
      * -
          | Отправляет запрос на указанный URL
        - | **url**
          | **method**
          | **args** - аргументы, которые будут переданы в URL
          | **body** - аргументы, которые будут переданы в тело запроса

Только ``execForRecord``. ``args`` кодируется в строку запроса; используйте URL без готовой строки запроса. ``method`` передаётся в Fetch API, без него используется GET. Непустой объект ``body`` сериализуется в JSON через ``ecosFetch`` с заголовком ``Content-Type: application/json;charset=UTF-8``, если он не задан явно. Строка и ``FormData`` передаются как есть. Дополнительно поддерживаются ``headers``, ``credentials`` и другие опции ``ecosFetch``.

При успешном ответе показывается уведомление. JSON-ответ становится результатом действия, прочий успешный ответ даёт ``true``. При ошибке показываются уведомление и диалог с текстом ошибки.


.. _ui_action_script:

script
~~~~~~~~~~~

id типа: ``script``

.. list-table::
      :widths: 10 10
      :header-rows: 1
      :class: tight-table
      :align: center

      * - Описание
        - Конфигурация
      * -
          | Выполняет на клиенте JS-код из конфигурации действия.
          | Доступно только для ``execForRecord``.
        - | **fn: String** - JS-код, который будет выполнен;
          | **module: String** - путь к JS-модулю, который будет загружен и выполнен;
          | **noResultModal: Bool** - не показывать окно результата.
          |
          | Если указаны и ``fn``, и ``module``, выполняется ``fn``.
          | Если не указан ни один из них, показывается ошибка.

Режим fn
^^^^^^^^^^

.. code-block:: yaml

    id: show-record-id
    type: script
    name:
      ru: Показать id
    config:
      fn: alert(record.id); return true;

Код из ``fn`` оборачивается в функцию и выполняется через ``eval``:

.. code-block:: javascript

    await eval(`(function() { ${config.fn} })();`);

В коде доступны переменные:

* ``record`` - текущая запись (``record.id``, ``record.load(...)``);
* ``action`` - конфигурация действия;
* ``context`` - контекст выполнения;
* ``config`` - конфигурация действия (``action.config``).

Перед выполнением в конфигурацию подставляются атрибуты записи, поэтому вставки вида ``${attribute_name}`` в тексте ``fn`` разворачиваются до вызова ``eval``. Это относится и к похожим вставкам внутри строк JavaScript. Для чтения атрибутов из самого скрипта используйте ``record.load(...)``.

.. note::

   Обёртка - обычная, не ``async`` функция, поэтому ``await`` внутри ``fn`` вызовет синтаксическую ошибку. Для асинхронной логики верните Promise - действие дождётся его выполнения:

   .. code-block:: javascript

       return record.load('status?str').then(s => s === 'done');

Результат действия зависит от того, что вернул код:

.. list-table::
      :widths: 10 10
      :header-rows: 1
      :class: tight-table
      :align: center

      * - Что вернул код
        - Результат действия
      * - ``true`` / ``false``
        - это значение
      * - ничего (``undefined``)
        - ``true``
      * - любое другое значение
        - возвращается как есть
      * - исключение
        - ``false``; ошибка выводится только в консоль браузера, уведомления нет

Если результат - объект ``{ type, data }`` с ``type`` из списка ``msg``, ``info``, ``error``, ``link``, ``results``, открывается окно результата. Чтобы его отключить, укажите ``noResultModal: true``.

После выполнения запись обновляется; при истинном результате отправляется событие ``RECORD_ACTION_COMPLETED``. Если в действии настроен ``confirm``, перед выполнением показывается диалог подтверждения.

Режим module
^^^^^^^^^^^^^^

.. code-block:: yaml

    type: script
    config:
      module: /path/to/module.js

Модуль загружается, затем вызывается ``module.default.execute({ record, action, context })``:

* вернулся Promise - действие дожидается его; если Promise отклонён, показывается уведомление об ошибке, а результат - ``true``;
* вернулось пустое значение - результат ``true``;
* модуль не загрузился - уведомление об ошибке, результат ``false``.

.. warning::

   В текущем коде есть несоответствие: загрузчик возвращает ``module.default || module``, а исполнитель затем обращается к ``module.default.execute``. Обычный ``export default { execute }`` не соответствует этому вызову. Ошибка внутри callback загрузчика обрабатывается как ошибка загрузки с результатом ``false``. Поведение установлено по исходникам; на живом модуле не проверялось.

   Пути, начинающиеся с ``/js/``, загружаются как классический ``<script>``, и модуль ищется в ``window`` только по фиксированному списку имён (quill, ckeditor, ace, mermaid). Произвольный скрипт по такому пути не будет найден.

   Приведённый выше пример ``fn`` не зависит от загрузки внешнего модуля.


view-business-process
~~~~~~~~~~~~~~~~~~~~~~~~~~

id типа: ``view-business-process``

.. list-table::
      :widths: 10 10
      :header-rows: 1
      :class: tight-table
      :align: center

      * - Описание
        - Конфигурация
      * -
          | Просмотреть Бизнес-процесс
          | (окно с превью процесса и доп. действиями).
        - | **workflowFromRecord [true/ false]** - поле верхнего уровня действия, вне ``config``.

              * ``workflowFromRecord = true`` => получает **workflow id** из переданного **record** в действие
              * ``workflowFromRecord = false`` => указанное значение **record** является **workflow id**

Пример клиентского объекта для процесса, связанного с записью:

.. code-block:: json

    {
      "id": "show-related-process",
      "type": "view-business-process",
      "workflowFromRecord": true
    }

Исполнитель читает именно ``action.workflowFromRecord``. Поле отсутствует в серверном ``ActionDto`` и не запрашивается через общий список доступных действий; это пример для вызова из кода, а не сохраняемого артефакта. ``config.workflowFromRecord`` не заменяет это поле.

mutate
~~~~~~~~~~~~

.. _mutate_action:

id типа: ``mutate``

.. list-table::
      :widths: 10 10
      :header-rows: 1
      :class: tight-table
      :align: center

      * - Описание
        - Конфигурация
      * -
          | Внесение изменений без участия пользователя посредством передачи атрибутов.
          | Доступно для ``execForRecord``, ``execForRecords``
        - |

          .. code-block:: yaml

            config:
              record:
                id: ${recordRef}
                attributes:
                  key: value

          | **implSourceId** - альтернативный режим: источник серверного RecordsDAO, например ``my-app/my-action``. Завершающий ``@`` не указывается — исполнитель добавляет его сам.
          | **record.id** - необязательный параметр
          | **record.attributes** - изменяемые поля и их значения

Без ``implSourceId`` изменяются атрибуты ``record.id`` из конфигурации или текущей записи. В групповом режиме подстановки разворачиваются отдельно для каждой записи.

Если задан ``implSourceId``, серверному обработчику передаются ``records`` (массив ссылок), ``attributes`` (значение ``config.record.attributes``) и ``actionConfig`` (весь config). Ответ сервера становится результатом действия; он может содержать ссылку на файл, сообщение или таблицу результатов. Режим ``execForQuery`` не реализован.

.. dropdown:: Пример: Настройка группового действия Изменить инициатора
   :color: secondary

   1. В журнале перейти во вкладку **«Действия»**:

   .. image:: ../_static/ui_actions/Mutate/mutate_1.png
      :width: 600
      :align: center

   .. note::

      Скриншот показывает прежний вид встроенного редактора и требует обновления: обычный ``mutate`` не поддерживает **Для запроса / For Query**, даже если этот флажок включён. Задайте ``execForQuery: false``. Экземпляр действия можно создать в журнале **Действия / Actions**, а затем выбрать в настройках журнала. Актуальная форма описана в разделе :ref:`Создание действия <ui_actions_create_ui>`.

   .. list-table::
      :widths: 10 30 30 30
      :header-rows: 1
      :align: center
      :class: tight-table

      * - п/п
        - Наименование
        - Описание
        - Пример заполнения
      * - 1
        - **Id**
        - уникальный идентификатор
        - guide-action
      * - 2
        - **Имя**
        - наименование действия
        - Изменить инициатора
      * - 3
        - **Тип**
        - тип действия
        - mutate
      * - 4
        - **Ключ**
        - ключ конфигурации
        - ``record``
      * - 5
        - **Значение**
        - значение конфигурации
        - ``{"attributes":{"requester":""}}``; значение заменяется из формы подтверждения
      * - 6
        - **Форма**
        - выбрать форму ввода данных
        - Изменить инициатора (form-action-guide)
      * - 7
        - **Ключ**
        - ключ параметра формы подтверждения
        - ``record.attributes.requester``
      * - 8
        - **Значение**
        - значение параметра формы подтверждения
        - ``requester``
      * - 9
        - **Применимость**
        - Применить для одной или выбранных записей. См. :ref:`подробно<applicability>`
        - ``execForRecord: true``, ``execForRecords: true``, ``execForQuery: false``

   2. Пользователь отмечает некоторые строки в журнале и выбирает в выпадающем меню над журналом действие:

   .. image:: ../_static/ui_actions/Mutate/mutate_2.png
      :width: 600
      :align: center

   3. В форме подтверждения пользователь выбирает нового инициатора и нажимает **Создать / Create** (название кнопки на примере; в своей форме можно задать **Применить / Apply**):

   .. image:: ../_static/ui_actions/Mutate/mutate_3.png
      :width: 400
      :align: center

.. dropdown:: Пример: Настройка действия Изменить статус
   :color: secondary

   Конфиг действия:

   .. code-block:: json

     {
         "id": "change-status",
         "name": {
           "ru": "Изменить статус",
           "en": "Change status"
         },
         "confirm":{
           "title": {
           "ru": "Изменить",
           "en": "Change"
           },
         "message":{},
         "formRef":"uiserv/form@change-status-form",
         "formAttributes":{},
         "attributesMapping":{
           "record.attributes._status": "statuses"
           }
         },
         "type": "mutate",
         "config": {
           "record": {
             "id": "${recordRef}",
             "attributes": {}
             }
           }
         }

   Форма, которая предлагается пользователю:

   .. image:: ../_static/ui_actions/Change_status/change_1.png
      :width: 600
      :align: center

   Через компонент **Async Data** добавляются статусы типа данных:

   .. image:: ../_static/ui_actions/Change_status/change_2.png
      :width: 600
      :align: center

   Настройки компонента **ECOS Select**:

   .. grid:: 2
      :gutter: 2

      .. grid-item::

         .. image:: ../_static/ui_actions/Change_status/change_3.png
            :width: 500
            :align: left

      .. grid-item::

         .. image:: ../_static/ui_actions/Change_status/change_4.png
            :width: 500
            :align: left

   Скрипт для перебора массива для получения id статуса:

   .. code-block:: javascript

     var statuses = _.get(data, "stats.statuses", []) || [];
     var arr = [];

     for(var i = 0; i < statuses.length; i++) {
       var id = statuses[i].id;
       arr.push(id);
     }
     values = arr;

   У компонента Async Data должен быть ключ ``stats``, у поля выбора — ``statuses``. В Async Data укажите ссылку на свой тип данных и атрибут ``model.statuses[]?json``. На скриншоте используется пример типа Service Desk; он должен существовать на вашем стенде. Начальное пустое значение массива позволяет открыть форму до завершения загрузки статусов.

   Полученные статусы в форме :ref:`локализуются<form_localisation>`:

   .. image:: ../_static/ui_actions/Change_status/change_5.png
      :width: 600
      :align: center

   Действие в интерфейсе:

   .. grid:: 2
      :gutter: 2

      .. grid-item::

         .. image:: ../_static/ui_actions/Change_status/change_6.png
            :width: 500
            :align: left

      .. grid-item::

         .. image:: ../_static/ui_actions/Change_status/change_7.png
            :width: 500
            :align: left

.. dropdown:: Пример: Настройка группового действия Выгрузить данные в файл
   :color: secondary

   Пример группового действия для выгрузки в txt файл некоторых данных из выбранных записей (в примере - ``_created``) с возможностью скачивания.

   Конфиг действия:

   .. code-block:: yaml

     id: example-unload-to-file
     type: mutate
     name:
       ru: Выгрузить в файл
       en: Unload
     confirm:
       title:
         ru: Подтвердите действие
         en: Confirm the action
       message:
         ru: Выгрузить в файл
         en: Unload
     config:
       implSourceId: ЗДЕСЬ_ARTIFACTID_ВАШЕГО_ПРОЕКТА/example-unload
     features:
       execForQuery: false
       execForRecord: true
       execForRecords: true

   RecordsDAO для действия: ``implSourceId`` имеет вид ``<appName>/example-unload``, а метод ``getId()`` возвращает только локальное имя источника ``example-unload``. Замените имя приложения в конфигурации своим.

   .. code-block:: java

     import lombok.extern.slf4j.Slf4j;
     import org.jetbrains.annotations.NotNull;
     import org.jetbrains.annotations.Nullable;
     import org.springframework.beans.factory.annotation.Autowired;
     import org.springframework.stereotype.Component;
     import ru.citeck.ecos.commons.data.DataValue;
     import ru.citeck.ecos.records3.RecordsService;
     import ru.citeck.ecos.records3.record.dao.mutate.ValueMutateDao;
     import ru.citeck.ecos.webapp.api.content.EcosContentApi;
     import ru.citeck.ecos.webapp.api.entity.EntityRef;

     import java.util.*;

     @Component
     @Slf4j
     public class ExampleUnloadToFileRecordsDao implements ValueMutateDao<DataValue> {

         private final RecordsService recordsService;
         private final EcosContentApi contentApi;

         @Autowired
         public ExampleUnloadToFileRecordsDao(RecordsService recordsService, EcosContentApi contentApi) {
             this.recordsService = recordsService;
             this.contentApi = contentApi;
         }

         @NotNull
         @Override
         public String getId() {
             return "example-unload";
         }

         @Nullable
         @Override
         public Object mutate(@NotNull DataValue selectedRecords) throws Exception {
             List<String> recordRefs = selectedRecords.get("records").asList(String.class);
             List<String> data = new ArrayList<>(Collections.emptyList());

             for (String record : recordRefs) {
                 data.add(recordsService.getAtt(record,"_created").asText());
             }

             EntityRef tempRef = contentApi.uploadTempFile()
                 .withName("created-dates.txt")
                 .withMimeType("text/plain")
                 .writeContentJ(writer -> {
                     writer.writeText(data.toString());
                 });

             String url = recordsService.getAtt(tempRef, "_content.url").asText();

             return DataValue.createObj()
                 .set("type", "link")
                 .set("data", DataValue.createObj()
                     .set("url", url)
                 );
         }

     }

   В интерфейсе при активации действия из выбранных записей были получены их ``_created`` и записаны в файл, который доступен для скачивания:

   .. image:: ../_static/ui_actions/Data_to_file/data_to_file_1.png
      :width: 600
      :align: center

   Подробнее о :ref:`EcosContentApi<EcosContentApi>`

.. dropdown:: Пример: Действие для вывода в консоль информации о данных
   :color: secondary

   .. image:: ../_static/ui_actions/to_console_1.png
      :width: 600
      :align: center

   |

   .. image:: ../_static/ui_actions/to_console_2.png
      :width: 600
      :align: center

   Конфиг действия:

   .. code-block:: json

     {
       "id": "print-to-console",
       "name": {
         "ru": "Вывести в консоль",
         "en": "Print to console"
       },
       "confirm": {
         "title": {
           "ru": "Подтвердите действие",
           "en": "Confirm the action"
         },
         "message": {
           "ru": "Вывести в консоль",
           "en": "Print to console"
         },
         "formRef": "",
         "formAttributes": {},
         "attributesMapping": {}
       },
       "type": "mutate",
       "config": {
         "record": {
           "id": "minimal-webapp/print-to-console@",
           "attributes": {
             "employee": "${employee}",
             "position": "${position}",
             "start_date": "${start_date}"
           }
         }
       },
       "features": {
         "execForRecords": false,
         "execForQuery": false,
         "execForRecord": true
       }
     }

   DTO для необходимого набора данных - SalaryDataDto.java

   .. code-block:: java

     package ru.citeck.ecos.webapp.sample.minimal.dto;

     import lombok.Data;

     import java.util.Date;

     @Data
     public class SalaryDataDto {
         private String employee;
         private String position;
         private Date start_date;
     }

   И DAO класс, который будет все это обрабатывать - JavaPrintToConsoleRecordsDao.java

   .. code-block:: java

     package ru.citeck.ecos.webapp.sample.minimal.service.java.action;

     import org.jetbrains.annotations.NotNull;
     import org.jetbrains.annotations.Nullable;
     import org.springframework.stereotype.Component;
     import ru.citeck.ecos.records3.record.dao.mutate.ValueMutateDao;
     import ru.citeck.ecos.webapp.sample.minimal.dto.SalaryDataDto;


     @Component
     public class JavaPrintToConsoleRecordsDao implements ValueMutateDao<SalaryDataDto> {

         @NotNull
         @Override
         public String getId() {
             return "print-to-console";
         }

         @Nullable
         @Override
         public Object mutate(@NotNull SalaryDataDto salaryDataRecord) {
             String salaryInfo = String.format("Сотрудник: %s%nДолжность: %s%nДата приема: %s%n",
                     salaryDataRecord.getEmployee(), salaryDataRecord.getPosition(), salaryDataRecord.getStart_date());
             System.out.println("###################\n");
             System.out.println(salaryInfo);
             System.out.println("###################");
             return null;
         }

     }

   Обратите внимание, связь между конфигой и обработчиком осуществляется за счет указания ID обработчика в конфиге.

   ``minimal-webapp`` — имя приложения из примера, ``print-to-console`` — локальное имя источника. Этот RecordsDAO требуется добавить в своё серверное приложение. Вывод ``System.out.println`` появится в журнале серверного приложения, а не в консоли браузера. Атрибуты ``employee``, ``position`` и ``start_date`` должны существовать в вашем типе данных.

.. dropdown:: Пример: Групповое действие с выгрузкой данных в файл
   :color: secondary

   .. image:: ../_static/ui_actions/unload_to_file_1.png
      :width: 600
      :align: center

   |

   .. image:: ../_static/ui_actions/unload_to_file_2.png
      :width: 600
      :align: center

   Конфиг действия:

   .. code-block:: json

     {
       "id": "unload-salary-data-to-file",
       "name": {
         "ru": "Выгрузить в файл",
         "en": "Unload to file"
       },
       "confirm": {
         "title": {
           "ru": "Подтвердите действие",
           "en": "Confirm the action"
         },
         "message": {
           "ru": "Выгрузить в файл",
           "en": "Unload to file"
         },
         "formRef": "",
         "formAttributes": {},
         "attributesMapping": {}
       },
       "type": "mutate",
       "config": {
         "implSourceId": "minimal-webapp/unload-to-file"
       },
       "features": {
         "execForRecords": true,
         "execForQuery": false,
         "execForRecord": false
       }
     }

   DAO класс - JavaUnloadToFileRecordsDao.java

   .. code-block:: java

     package ru.citeck.ecos.webapp.sample.minimal.service.java.action;

     import lombok.AllArgsConstructor;
     import lombok.Data;
     import lombok.NoArgsConstructor;
     import org.jetbrains.annotations.NotNull;
     import org.jetbrains.annotations.Nullable;
     import org.springframework.beans.factory.annotation.Autowired;
     import org.springframework.stereotype.Component;
     import ru.citeck.ecos.commons.data.DataValue;
     import ru.citeck.ecos.records3.RecordsService;
     import ru.citeck.ecos.records3.record.dao.mutate.ValueMutateDao;
     import ru.citeck.ecos.webapp.api.content.EcosContentApi;
     import ru.citeck.ecos.webapp.api.entity.EntityRef;

     import java.util.Date;
     import java.util.List;


     @Component
     public class JavaUnloadToFileRecordsDao implements ValueMutateDao<DataValue> {
         private final RecordsService recordsService;
         private final EcosContentApi contentApi;

         @Autowired
         public JavaUnloadToFileRecordsDao(RecordsService recordsService, EcosContentApi contentApi) {
             this.recordsService = recordsService;
             this.contentApi = contentApi;
         }

         @NotNull
         @Override
         public String getId() {
             return "unload-to-file";
         }

         @Nullable
         @Override
         public Object mutate(@NotNull DataValue selectedRecords) {
             List<String> recordRefs = selectedRecords.get("records").asList(String.class);
             List<SalaryRecordData> salaryRecordsData = recordsService.getAtts(recordRefs, SalaryRecordData.class);

             String salaryDataAsPrettyString = formatSalaryDataList(salaryRecordsData);

             EntityRef tempRef = contentApi.uploadTempFile()
                     .withName("salary-data.txt")
                     .withMimeType("text/plain")
                     .writeContentJ(writer -> {
                         writer.writeText(salaryDataAsPrettyString);
                     });

             String url = recordsService.getAtt(tempRef, "_content.url").asText();

             return DataValue.createObj()
                     .set("type", "link")
                     .set("data", DataValue.createObj()
                             .set("url", url)
                     );
         }

         public String formatSalaryDataList(List<SalaryRecordData> salaryRecordsData) {
             StringBuilder sb = new StringBuilder();
             for (SalaryRecordData record : salaryRecordsData) {
                 sb.append("\nСотрудник: ").append(record.getEmployee()).append(",\n");
                 sb.append("Должность: ").append(record.getPosition()).append(",\n");
                 sb.append("Дата приема: ").append(record.getStart_date()).append(",\n\n");
             }
             sb.append("\n");
             return sb.toString();
         }

         @Data
         @NoArgsConstructor
         @AllArgsConstructor
         static class SalaryRecordData {
             private String employee;
             private String position;
             private Date start_date;
         }
     }

task-outcome
~~~~~~~~~~~~~~~~~~

id типа: ``task-outcome``

.. list-table::
      :widths: 10 10
      :header-rows: 1
      :class: tight-table
      :align: center

      * - Описание
        - Конфигурация
      * -
          | Действие используется в связке с ``tasks-actions``.
          | Действие связано с бизнес-процессом записи.
        - |
          | **label** - заголовок варианта завершения задачи
          | **outcome** - идентификатор варианта завершения задачи
          | **formRef** - ссылка на форму задачи, полученная от ``uiserv/task-form``.
          | **taskRef** - полная ссылка на задачу Camunda, например ``eproc/proc-task@550e8400-e29b-41d4-a716-446655440000``. Вместо UUID из примера укажите идентификатор своей задачи.
          | **hideConfirmEmptyForm: Bool** - не показывать подтверждение, если у формы нет полей ввода.

tasks-actions
~~~~~~~~~~~~~~~~~~~

id типа: ``tasks-actions``

.. list-table::
      :widths: 10 10
      :header-rows: 1
      :class: tight-table
      :align: center

      * - Описание
        - Конфигурация
      * -
          | Действие для загрузки вариантов завершения задач
        - |
          | На выходе для каждой задачи получается основное действие и ``variants`` с типом ``task-outcome`` где перечислены варианты завершения

           .. image:: ../_static/ui_actions/actions_1.png
              :width: 200
              :align: center

          | Список задач и вариантов завершения загружается с сервера через ``uiserv/task-form`` с языком запроса ``tasks``. Отбор задач по правам и получение outcomes определяет сервер.
          | Фронтенд преобразует полученные outcomes в варианты ``task-outcome``. Если у задачи нет outcomes, создаётся действие ``open-task-actions``.
          | Если у задачи на форме есть поля, то показывается всплывающая форма с этими полями:

           .. image:: ../_static/ui_actions/actions_2.png
              :width: 400
              :align: center

          | Если у задачи на форме нет полей, то показывается следующее окно:

           .. image:: ../_static/ui_actions/actions_3.png
              :width: 300
              :align: center

          | Если форма пустая и в конфигурации для tasks-actions задано как ``hideConfirmEmptyForm=true``, окно не появляется, форма выполняется, действие завершается, уведомление, если успешно, появляется.

              .. code-block:: json

                {
                  "id": "tasks-actions",
                  "name": {
                    "ru": "Действия для завершения задач",
                    "en": "Actions to complete tasks"
                  },
                  "type": "tasks-actions",
                  "config": {
                    "hideConfirmEmptyForm": true
                  }
                }

          | При выполнение вариантов действия, в каждый вариант передаются некоторые конфигурации:
          | то есть ``config`` из ``tasks-actions`` передается в ``task-outcome``.
          | При этом у ``task-outcome`` может быть свой конфиг, который может перезаписать прошедшие настройки.

Дополнительные параметры ``tasks-actions.config``:

- ``evalOutcomesForTasks`` — передаётся в серверный запрос задач;
- ``isViewTaskInfoInModal`` — используется для просмотра информации о задаче без вариантов завершения; по умолчанию ``false``.

Эти изображения показывают пример названий вариантов завершения. Их состав и наличие поля комментария определяются конкретным процессом и формой задачи, а не самим типом ``tasks-actions``.

open-submit-form
~~~~~~~~~~~~~~~~~~~~

id типа: ``open-submit-form``

.. list-table::
      :widths: 10 10
      :header-rows: 1
      :class: tight-table
      :align: center

      * - Описание
        - Конфигурация
      * -
          |
          | Вызов формы редактирования с попыткой отправить в рассмотрение.
          | Действие связано с бизнес-процессом записи.
        - |
          | Если все поля заполнены корректны, форма отправляется и закрывается.
          | Иначе отображается список ошибок, после их исправления отправление вручную.
          | **config.formId** - необязательный параметр; без указания загружается форма по умолчанию.

            .. code-block:: json

                {
                  "id": "submit-document",
                  "type": "open-submit-form",
                  "config": {
                    "formId": "uiserv/form@document-form"
                  }
                }

user-event
~~~~~~~~~~~

.. _user_event_action:

id типа: ``user-event``

Для формирования пользовательских эвентов и возможности на них реагировать :ref:`в BPMN<user_event_bpmn>` добавлен новый тип действия user-event, которое кидает ecos-event.

Например:

.. code-block:: yaml

  ---
  id: user-event-action1

  name:
    ru: Пользовательское действие 1
    en: User event action 1

  type: user-event

  config:
    record: ${?id}
    eventData:
      priority: 1
      counterpartInitiator: ${counterparty.initiator}
      counterpartyRef: ${counterparty?id}
      house:
        kitchen: red
        livingRoom: blue


В итоге в системе будет сформирован **ecos event**:

   * **Тип**. Всегда равен id действия. В данном случае *user-event-action1*
   * **Рекорд**, по которому произошел эвент. Задаётся в ``record``; ``${?id}`` означает текущий документ, из которого вызывается действие. Если record не указан, эвент глобальный (не привязан к конкретному рекорду).
   * **Полезная нагрузка эвента**. Все, что указано в *eventData*. На первом уровне атрибутов можно передавать данные в виде *entityRef*, для этого можно воспользоваться синтаксисом ${some_attribute?id}.

Сервер проверяет право чтения записи из ``config.record``. Если запись задана, её ссылка записывается в поле ``record`` полезной нагрузки, заменяя одноимённое поле из ``eventData``. Преобразование в EntityRef выполняется только для полей первого уровня, чьи исходные значения в сохранённом действии оканчиваются на ``?id}``; вложенные объекты не преобразуются по этому правилу.

Другие типы и их параметры
~~~~~~~~~~~~~~~~~~~~~~~~~~

Ниже приведены параметры типов, перечисленных в обзоре. Настройки серверных операций должны соответствовать возможностям целевого сервиса.

.. list-table::
    :widths: 20 20 60
    :header-rows: 1
    :class: tight-table

    * - Тип
      - Режимы
      - Параметры и поведение
    * - ``edit-json``
      - Одна запись
      - ``editorFormId`` — форма редактора; ``contentAttribute`` — атрибут JSON, по умолчанию ``?json``. В этом режиме сохранённый JSON загружается в ``_content``; для другого атрибута значение сохраняется непосредственно в него.
    * - ``edit-journal-preset``
      - Одна запись
      - ``data`` — исходные данные формы пресета.
    * - ``edit-permissions``
      - Одна запись
      - Находит настройки типа ``permission-settings`` для записи и открывает их редактирование; при отсутствии создаёт настройки. Собственные параметры config не требуются.
    * - ``edit-type-permissions``
      - Одна запись
      - Открывает настройки прав типа. Собственные параметры config не требуются.
    * - ``record-copy``
      - Одна запись
      - Запрашивает новый идентификатор и сохраняет копию. Из кода можно передать ``context.onRecordCreated`` для обработки созданной записи.
    * - ``module-copy``
      - Одна запись
      - Копирует ECOS-модуль, используя его ``moduleId`` или ``localId``; запрашивает новый идентификатор. Собственные параметры config не требуются.
    * - ``debug-form``
      - Одна запись
      - Отлаживает форму текущей записи. ``recordRef`` — запись для заполнения формы; ``options`` — опции формы; ``parser.readViewMode`` — режим чтения; ``parser.isDebugModeOn`` — отладка; ``parser.viewWidgetProperties`` — ``narrow`` или ``mobile``.
    * - ``download-zip``
      - Выбранные записи
      - ``targetApp`` — целевое приложение для серверного ``export-zip``. Для записей Alfresco при включённой интеграции используется отдельная legacy-ветка.
    * - ``records-export``
      - Выбранные записи / запрос
      - ``exportType`` и непустой ``columns`` обязательны; ``download`` по умолчанию ``true``; ``reportTitle`` и ``journalName`` передаются при подготовке конфигурации отчёта. Исполнение делегируется настроенному серверному действию экспорта.
    * - ``server-group-action``
      - Выбранные записи / запрос
      - Legacy-механизм серверных групповых действий. Весь config используется как модель группового действия; поддерживает ``formKey`` и ``params``. Для выбранных записей задаётся тип ``selected``, для запроса — ``filtered``.
    * - ``server-group-action-v2``
      - Одна запись / выбранные записи / запрос
      - ``targetApp`` — приложение с источником ``group-action``; ``executionParams`` — описание операции; ``valuesParams`` — дополнительные настройки входных данных; ``outputParams`` — настройки вывода. Список записей или запрос формируется автоматически и глубоко объединяется с ``valuesParams``. Источник выполнения — ``<targetApp>/group-action@``.
    * - ``set-task-assignee``
      - Одна запись
      - Читает поля верхнего уровня клиентского действия: ``assignTo`` (``me``, ``group``, ``someone``), ``actionOfAssignment`` (``claim`` или ``release``), ``assignee``. Они не являются полями ``config`` и отсутствуют в серверном ``ActionDto``. ``config.errorMsg`` задаёт текст уведомления об ошибке. При назначении без исполнителя открывается выбор оргструктуры.
    * - ``edit-task-assignee``
      - Одна запись
      - Открывает выбор исполнителя. ``config.orgstructParams`` передаётся в окно оргструктуры; ``actionOfAssignment`` читается из верхнего уровня клиентского объекта. Для обычного сохраняемого артефакта это дополнительное поле серверной моделью не предусмотрено.
    * - ``open-task-actions``
      - Одна запись
      - Используется для действий, сформированных интерфейсом. Читает из верхнего уровня ``id``, ``dashboardStateId`` и ``isViewTaskInfoInModal``. Без идентификатора задачи и ``dashboardStateId`` показывает ошибку; одного ``config`` в JSON-артефакте недостаточно.
    * - ``customUiAction``
      - Одна запись
      - Делегирует выполнение миграции токена только при ``config.actionId: migration``. При другом значении возвращает ``null``.

Параметры ``executionParams``, ``valuesParams`` и ``outputParams`` для серверного группового действия задаются по возможностям целевого источника ``group-action``. В режиме вывода ``email`` исполнитель возвращает информационное сообщение после создания задания; это не подтверждение доставки письма.

attribute-actions
~~~~~~~~~~~~~~~~~

id типа: ``attribute-actions``; алиас: ``record-actions``.

Это обработчик раскрытия списка действий, а не исполнитель операции. Он загружает действия из атрибута каждой записи. Параметр ``config.attribute`` по умолчанию равен ``_actions``. Поддерживается режим для одной записи; из атрибута загружаются поля действий, включая ``config``, ``features`` и ``confirm``.

.. code-block:: json

    {
      "id": "load-record-actions",
      "type": "attribute-actions",
      "config": {
        "attribute": "_actions"
      }
    }

Legacy-действия кейсов
~~~~~~~~~~~~~~~~~~~~~~

В реестре также присутствуют типы совместимости для кейсов. Они выполняются для одной записи:

- ``CREATE_NODE`` — передаёт config в создание узла пользовательского действия; в options формы передаётся ``actionRecord``;
- ``REDIRECT`` — открывает ``config.url`` с ``config.target`` (по умолчанию ``_self``). Значение ``config.context: PAGECONTEXT`` добавляет префикс ``/share/page/``;
- ``REQUEST`` — отправляет запрос через прокси Alfresco с параметрами ``config.url`` и ``config.requestMethod``. ``config.confirmationMessage`` задаёт подтверждение; после успешного выполнения страница перезагружается.

Типы без дополнительных параметров
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Для действий ниже собственные параметры ``config`` не требуются. Исключения и ограничения указаны в описании:

.. grid:: 1
   :gutter: 2

   .. grid-item-card:: Открыть в фоне
      :class-header: sd-font-weight-bold

      ``open-in-background``

      - Открыть запись в новой фоновой вкладке.
      - Наследует параметры ``view``, принудительно устанавливая ``background: true``. Остальные поля ``config`` сохраняются.

   .. grid-item-card:: Загрузить новую версию
      :class-header: sd-font-weight-bold

      ``upload-new-version``

      - Загрузка новой версии документа.

   .. grid-item-card:: Отменить бизнес-процесс
      :class-header: sd-font-weight-bold

      ``cancel-business-process``

      - Отменить бизнес-процесс.

   .. grid-item-card:: Изменить пароль
      :class-header: sd-font-weight-bold

      ``change-user-password``

      - Обработчик зарегистрирован, но методы выполнения в текущем ecos-ui не реализованы. Общий механизм отключает все режимы; использовать этот тип для смены пароля нельзя.

   .. grid-item-card:: edit-menu
      :class-header: sd-font-weight-bold

      ``edit-menu``

      - Запустить редактор конфигурации меню.
      - Действие для версии конфигурации > 0.

   .. grid-item-card:: view-menu
      :class-header: sd-font-weight-bold

      ``view-menu``

      - Открыть конфигурацию меню с отключённым редактированием.
      - Действие для версии конфигурации > 0.


Преобразование контента
-----------------------

Фронтенд регистрирует ``transform`` без проверки лицензии. Доступность серверных преобразований и их лицензионные ограничения определяются сервисом transformations.

transform
~~~~~~~~~~

id типа: ``transform``

.. list-table::
      :widths: 10 10
      :header-rows: 1
      :class: tight-table
      :align: center

      * - Описание
        - Конфигурация
      * -
          |
          | Трансформация содержимого по заданным правилам и его скачивание или загрузка в атрибут с типом "контент"
        -
          |
          | **input: Object** // источник содержимого. По умолчанию - основное содержимое текущего документа;
          | **transformations: Object[]** // описание трансформаций;
          | **output: Object** // цель для результата трансформации. По умолчанию - временный файл, контент которого сразу же скачивается.
          |
          | Подробнее о возможных настройках input, transformations и output можно прочитать :ref:`здесь<Content_transformation>`
          |
          | **Пример:**
          |
          | 1. Сконвертировать содержимое в PDF и скачать:

            .. code-block:: yaml

                id: download-as-pdf
                type: transform
                name: Скачать как PDF
                config:
                  transformations:
                    - type: convert
                      config: { toMimeType: 'application/pdf' }

.. _download_with_barcode:

.. dropdown:: Пример: Настройка действия Скачать со штрихкодом
   :color: secondary

   Конфиг действия:

   .. code-block:: json

     {
       "id": "test-action-transform",
       "name": {
         "ru": "Скачать со штрихкодом",
         "en": "Download with barcode"
       },
       "type": "transform",
       "config": {
         "transformations": [
           {
             "type": "convert",
             "config": {
               "toMimeType": "application/pdf"
             }
           },
           {
             "type": "barcode",
             "config": {
               "entityRef": "${?id}",
               "layout": "BOTTOM_RIGHT",
               "pages": "ALL"
             }
           }
         ]
       }
     }

   ``layout`` - выбор положения баркода с возможными значениями: TOP_LEFT, TOP_CENTER, TOP_RIGHT, BOTTOM_LEFT, BOTTOM_CENTER, BOTTOM_RIGHT

   До добавления действия в тип данных необходимо:

   - добавить :ref:`аспект Имеет штрих-код<barcode_aspect>` в тип данных;

   - добавить :ref:`шаблон нумерации<number_template>` в тип данных.
