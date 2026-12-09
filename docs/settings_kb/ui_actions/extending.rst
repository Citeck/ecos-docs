.. _ui_actions_extending:

Расширение и настройка действий
================================

Как добавлять новые действия и типы действий, настраивать списки действий для карточек и журналов, а также технические детали формата результата.

.. contents::
    :depth: 2

Расширение действий
--------------------

Добавление новых экземпляров действий
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Экземпляр действия описывается в JSON или YAML как артефакт типа ``ui/action``. Правила размещения и загрузки артефактов описаны в разделе :ref:`Артефакты <ecos_artifacts>`.

Пример описания:

.. code-block:: json

 {
    "id": "view-record",
    "name": {
        "ru": "Просмотреть запись",
        "en": "View record"
    },
    "type": "view",
    "config": {}
 }

Для тестирования эту конфигурацию можно загрузить в журнале действий вручную, см. :ref:`Создание действия через интерфейс <ui_actions_create_ui>`.

Добавление новых типов действий
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Встроенные обработчики находятся в ``src/components/core/Records/actions/handler`` проекта ecos-ui. Новый исполнитель наследует ``ActionsExecutor`` и регистрируется в ``actionsRegistry``. Доступны только те режимы, методы которых он реализует.

Описать новое действие:

.. code-block:: javascript

    import ActionsExecutor from '@/components/core/Records/actions/handler/ActionsExecutor';

    export default class ShowRecordIdAction extends ActionsExecutor {
      static ACTION_ID = 'show-record-id';

      async execForRecord(record, action, context) {
        return {
          type: 'msg',
          data: { status: 'OK', message: record.id }
        };
      }

      getDefaultActionModel() {
        return { name: 'Показать идентификатор', icon: 'icon-small-eye-show' };
      }
    }

Зарегистрировать новый тип:

.. code-block:: javascript

    import actionsRegistry from '@/components/core/Records/actions/actionsRegistry';
    import ShowRecordIdAction from './ShowRecordIdAction';

    actionsRegistry.register(new ShowRecordIdAction());

Регистрацию нужно выполнить при загрузке модуля интерфейса до получения действий. После этого экземпляр действия может использовать ``type: show-record-id``. Встроенные обработчики регистрируются в ``src/components/core/Records/actions/actions.js``.

Пример экземпляра для зарегистрированного исполнителя:

.. code-block:: json

    {
      "id": "show-record-id",
      "name": { "ru": "Показать идентификатор", "en": "Show record ID" },
      "type": "show-record-id",
      "config": {}
    }

Загрузите этот артефакт и подключите его к типу данных или журналу. Реестр связывает ``type`` с ``ACTION_ID`` исполнителя. Список **Тип действия / Action Type** в стандартной форме задан отдельно: регистрация исполнителя сама по себе не добавляет в него новый пункт. Для выбора нового типа в этой форме нужно также расширить её список значений.

Реестр также доступен как ``window.Citeck.ActionsRegistry``. Подключаемому модулю нужно обеспечить доступ к совместимому базовому классу исполнителя; один JSON-артефакт не добавляет новый JS-обработчик. Для выполнения произвольного кода над записью можно использовать существующий тип :ref:`script <ui_action_script>`.

Для значений модели по умолчанию используется ``getDefaultActionModel()``, для ограничения по контексту интерфейса — ``isAllowedInContext(context)``. Проверка серверных прав и условий доступности настраивается отдельно.

Настройки списка действий
-------------------------

.. _ui_actions_card_settings:

Настройка действий для карточки
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Настройка действий для карточки осуществляется в журнале типов данных, который располагается в системных журналах:

.. image:: ../_static/ui_actions/Action_settings.png
       :align: center
       :alt: Настройка действий
       :width: 600

- **1** — поле **Действия / Actions** (``actions``): выбрать действия для типа.
- **2** — флажок **Наследовать действия / Inherit actions** (``inheritActions``): к действиям родителя добавляются действия текущего типа без повторов. Если флажок выключен, используются только действия текущего типа.

Пример поля в конфигурации типа данных:

.. code-block:: json

  {
    "inheritActions": true,
    "actions": [
      "uiserv/action@create-supplementary-agreement"
    ]
  }

.. _ui_actions_journal_settings:

Настройка действий в журналах
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Настройка действий для журнала осуществляется в разделе **Конфигурация UI - Журналы**, который располагается в системных журналах:

.. image:: ../_static/ui_actions/Action_settings_journal.png
       :align: center
       :alt: Настройка действий
       :width: 600

- **1** — **Добавить действия из типа / Add actions form type** (``actionsFromType``; английская подпись приведена как в текущей форме). Флажок имеет три состояния: ``true`` — добавить действия из типа, ``false`` — не добавлять, ``null`` — добавить, только если ``actions`` и ``actionsDef`` пусты.

- **2** — поле **Действия / Actions** (``actions``): выбрать действия журнала. Встроенные определения ``actionsDef`` также добавляются к итоговому списку. Действия из типа берутся с учётом его наследования; служебное действие ``record-actions`` при этом пропускается.

Пример поля в конфигурации журнала:

.. code-block:: json

  {
    "actionsFromType": false,
    "actions": [
      "uiserv/action@download-zip",
      "uiserv/action@edit",
      "uiserv/action@view-dashboard",
      "uiserv/action@view-dashboard-in-background"
    ]
  }

Настройка действия просмотра, которое доступно для записей с определённым MIME-типом контента:

.. code-block:: json

 {
    "id": "view-office-document",
    "name": { "ru": "Просмотреть документ", "en": "View document" },
    "type": "view",
    "config": {},
    "evaluator": {
        "type": "predicate",
        "config": {
            "predicate": {
                "t": "in",
                "att": "_content.mimetype?str",
                "val": [
                    "application/vnd.openxmlformats-officedocument.wordprocessingml.document",
                    "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet",
                    "application/vnd.openxmlformats-officedocument.presentationml.presentation",
                    "text/plain",
                    "text/csv"
                ]
            }
        }
    }
 }

Здесь серверный ``evaluator`` проверяет ``_content.mimetype?str`` на вхождение в список MIME-типов. Действие открывает карточку записи. Конфигурация загружается как экземпляр действия, а затем подключается к типу данных или журналу.

Техническая информация
----------------------

Вспомогательные параметры
~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
      :widths: 5 40
      :header-rows: 1
      :class: tight-table
      :align: center

      * - Параметр
        - Описание
      * - **actionRecord**
        - | В формах ``create`` и ``open-submit-form`` — исходный ``record.id``. В обычной форме ``edit`` — ``config.recordId`` или текущая запись.
          | Передаётся через ``options``. В ``create`` значение из ``config.options.actionRecord`` перезаписывается автоматически.
          | В task-ветке ``edit`` и форме ``task-outcome`` универсальной передачи этого параметра нет.
      * - **actionRecords**
        - Список записей, передаваемый в options групповой формы подтверждения. Для одиночного подтверждения используется ``actionRecord``. ``confirm.formOptions`` может переопределять автоматически сформированные options.

.. _ui_actions_result:

Ожидаемый формат результата действия
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Рекомендуемый формат — объект ``{type, data}``. Булев результат не показывает подробности выполнения. Массив поддерживается для совместимости: если у первого элемента есть ``url``, он преобразуется в результат ``link``, если есть ``error`` — в ``error``, иначе — в ``results``.

Если возвращён объект с поддерживаемым ``type``, отображаются подробности выполнения. При групповом выполнении окно может появляться уже при запуске и закрываться при булевом результате. Режимы выполнения по запросу и обработки пакетами управляют окнами отдельно.

**link**

Ссылка на скачивание отчёта. В ``data.url`` укажите действительный URL файла.

.. code-block:: json

  {
    "type": "link",
    "data": {
      "url": "https://example.org/report.pdf"
    }
  }

**results**

Таблица записей с результатом выполнения действия

.. code-block:: json

  {
    "type": "results",
    "data": {
    "results": [
      {
        "recordRef": "emodel/someType@a2fb0374-d69c-4861-8d03-4a30e395fb2d",
        "disp": "название записи",
        "status": "OK",
        "message": "Все хорошо"
      }
    ]
    }
  }

**error**

Вывод ошибки.
Объект ``{"error": "Текст ошибки"}`` также преобразуется в этот формат общим обработчиком результата. Автоматический показ исключений зависит от режима выполнения и исполнителя.

.. code-block:: json

  {
    "type": "error",
    "data": {
    "message": "..."
    }
  }

**msg** и **info**

Тип ``msg`` показывает строку таблицы с ``data.status`` и ``data.message``. Тип ``info`` показывает информационный результат; например, серверное групповое действие использует строку ``data`` для уведомления об отправке результата по электронной почте.

.. code-block:: json

    {
      "type": "msg",
      "data": {
        "status": "OK",
        "message": "Действие выполнено"
      }
    }
