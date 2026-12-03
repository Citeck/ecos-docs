.. _group_actions_journal:

Групповые действия
==================

.. contents::
   :depth: 3

Групповые действия позволяют применять действие к выбранным записям журнала или к результатам текущего запроса. Конкретный исполнитель определяет, обрабатываются ли записи одним запросом, по очереди или партиями. Тот же UI-механизм поддерживает действия для одной записи.

`См. Механизм групповых действий <https://www.youtube.com/watch?v=k6Qd9I4B4cs>`_

В конфигурации журнала используются:

* ``actions`` — ссылки на отдельные UI-действия, например ``uiserv/action@download-zip``;
* ``actionsDef`` — определения действий, используемых только в этом журнале;
* ``actionsFromType`` — наследование действий связанного типа. При ``true`` действия типа добавляются, при ``false`` — не добавляются. При незаданном значении они наследуются, если ``actions`` и ``actionsDef`` не задали собственных действий.

Например, подключение готового действия скачивания архива:

.. code-block:: yaml

   actions:
     - uiserv/action@download-zip

Настройка действий в форме журнала описана в :ref:`new_journal`.

Действия из данного списка могут быть групповыми, для отфильтрованных элементов, для конкретных записей или любая комбинация данных возможностей.

Реализация ActionsExecutor
---------------------------

Возможность выполнения действия определяется реализацией ``ActionsExecutor`` на UI и флагами в конфиге действия. Пример действия на UI:

``execForRecord`` выполняет действие для одной записи, ``execForRecords`` — для набора записей, ``execForQuery`` — для запроса. Флаг применимости может отключить возможность, но не добавляет отсутствующий метод исполнителя. Например, ``server-group-action`` поддерживает ``execForRecords`` и ``execForQuery``.

По умолчанию возможности определяются переопределёнными методами исполнителя. ``features.execForRecord``, ``features.execForRecords`` и ``features.execForQuery`` со значением ``false`` отключают соответствующую возможность; ``true`` не реализует отсутствующий метод. Это настройки интерфейса, а не предоставление серверных прав на операцию.

Ниже сокращённый пример на основе текущего ``DeleteAction``. Импорты и обработка диалога ошибок опущены; для подключения готового удаления используйте ``uiserv/action@delete``.

.. code-block:: javascript

  export default class DeleteAction extends ActionsExecutor {
    static ACTION_ID = 'delete';

    async execForRecord(record, action, context) {
      return this.execForRecords([record], action, context);
    }

    async execForRecords(records, action, context) {
      return new Promise(resolve => {
        dialogManager.showRemoveDialog({
          title: records.length === 1
            ? 'record-action.delete.dialog.title.remove-one'
            : 'record-action.delete.dialog.title.remove-many',
          text: records.length === 1
            ? 'record-action.delete.dialog.msg.remove-one'
            : 'record-action.delete.dialog.msg.remove-many',
          onDelete: () => {
            Records.remove(records)
              .then(() => {
                resolve(true);
              })
              .catch(() => resolve(false));
          },
          onCancel: () => {
            resolve(false);
          }
        });
      });
    }

    getDefaultActionModel() {
      return {
        name: 'record-action.name.delete',
        icon: 'icon-delete',
        theme: 'danger'
      };
    }
  }


Executor реализует два метода: ``execForRecords`` и ``execForRecord``. Это означает, что в конфиге действия мы можем управлять данными фичами, отключая и включая их.

В показанном исполнителе ``execForQuery`` не реализован, поэтому прямое выполнение по запросу недоступно.

Выполнение по запросу и партиями
--------------------------------

При обычном ``execForQuery`` запрос передаётся методу исполнителя. Он сам определяет способ обработки и взаимодействие с сервером.

При включённом ``execForQueryConfig.execAsForRecords`` клиент вместо прямого вызова ``execForQuery`` постранично загружает записи и вызывает ``execForRecords``. Этот путь поддерживает язык ``predicate``; форму общего подтверждения не открывают повторно для каждой порции. Флаг не добавляет отсутствующие методы исполнителя.

Для выбранных записей параметр ``execForRecordsBatchSize`` задаёт число записей в партии: ``0`` — без разбиения, положительное число — разбиение на партии. ``execForRecordsParallelBatchesCount`` задаёт число одновременно обрабатываемых партий; по умолчанию ``1``. При выполнении запроса как набора записей размер порции также берётся из ``execForRecordsBatchSize``.

Для действия с формой подтверждения используйте ``confirm.formRef``. В ``confirm.attributesMapping`` ключ — путь внутри ``action.config``, значение — путь в данных отправленной формы. См. :ref:`ui_actions`.

Конфигурация действия
-----------------------

Ниже актуальная конфигурация действия ``download-zip`` из ``ecos-uiserv``. Она разрешает скачивание для выбранных записей с контентом или вложенными документами; одиночная и запросная возможности выключены.

.. code-block:: json

  {
    "id": "download-zip",
    "type": "download-zip",
    "config": {
      "targetApp": "transformations"
    },
    "features": {
      "execForQuery": false,
      "execForRecord": false,
      "execForRecords": true
    },
    "predicate": {
      "t": "or",
      "v": [
        {"t": "eq", "a": "_has._content?bool!", "v": true},
        {"t": "eq", "a": "_has.docs:documents?bool!", "v": true}
      ]
    }
  }

Для записей ECOS Model скачивание архива делегируется серверному групповому действию в сервисе ``transformations`` с исполнителем ``export-zip``. Доступность сервиса и обработчика обязательна; одних флагов применимости недостаточно.

Серверные групповые действия
-----------------------------

В текущем UI есть два разных исполнителя:

.. list-table::
   :widths: 25 35 40
   :header-rows: 1
   :class: tight-table

   * - Тип
     - Возможности
     - Назначение
   * - ``server-group-action``
     - ``execForRecords``, ``execForQuery``
     - Совместимость с прежним API групповых действий через ``api/journals/group-action``. Для одной записи отдельный метод не реализован.
   * - ``server-group-action-v2``
     - ``execForRecord``, ``execForRecords``, ``execForQuery``
     - Создание серверного задания через RecordsAPI ``{targetApp}/group-action@`` с параметрами ``values``, ``execution`` и при необходимости ``output``.

Для ``server-group-action-v2`` в ``config`` задаются:

* ``targetApp`` — приложение, в котором зарегистрирован источник ``group-action`` и требуемые обработчики;
* ``valuesParams`` — дополнительные параметры источника значений. По умолчанию выбранные записи передаются как ``records-list``, запрос — как ``records-query``;
* ``executionParams`` — тип и конфигурация серверной обработки;
* ``outputParams`` — необязательный тип и конфигурация вывода результата.

Клиент отслеживает статус задания и прогресс. Для вывода ``email`` он возвращает сообщение об отправке, не ожидая завершения в диалоге прогресса. Это другой формат API: переименование ``server-group-action`` в ``server-group-action-v2`` без изменения конфигурации не является миграцией.

Миграция со старого формата groupActions
-------------------------------------------

В текущем ``JournalDef`` поля ``groupActions`` нет. Для новых конфигураций используйте ``actions`` или ``actionsDef``. Пример ниже относится к переносу старой XML-конфигурации при сохранении прежнего серверного обработчика.

Перенос в ``server-group-action`` возможен, если в вашей системе по-прежнему доступен соответствующий API и обработчик ``complete-document-task``:

Было:

.. code-block:: xml

  <group-actions>
    <action id="complete-document-task" title="journal.group-action.payments.approve">
      <param name="actionId">complete-document-task</param>
      <param name="tasks">[
        {"taskId": "confirm-task", "transition": "Confirmed"}
      ]</param>
    </action>
  </group-actions>


Стало:

.. code-block:: json

  {
    "id": "complete-confirm-task",
    "type": "server-group-action",
    "name": "journal.group-action.payments.approve",
    "features": {
      "execForRecord": false,
      "execForRecords": true,
      "execForQuery": true
    },
    "config": {
      "id": "complete-document-task",
      "params": {
        "tasks": "[{ \"taskId\": \"confirm-task\", \"transition\": \"Confirmed\" }]",
        "actionId": "complete-document-task"
      }
    }
  }

Внешний ``id`` идентифицирует UI-действие, ``config.id`` сохраняет идентификатор прежнего группового действия, а ``config.params.actionId`` передаётся в API как ``actionId``. В примере ``tasks`` остаётся строкой JSON, как в исходной конфигурации; задачи, переходы и формат параметров определяет установленный серверный обработчик.

Если старому действию нужна форма, её ключ можно перенести в ``config.formKey``. Для новых действий используйте общую :ref:`настройку форм и подтверждения <ui_actions>`.
