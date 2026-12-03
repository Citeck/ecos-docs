.. _test_mail:

Отправка тестового сообщения при запуске микросервиса
======================================================

Микросервис **ecos-notifications** может отправлять тестовое письмо после запуска. Настройки задаются в конфигурации приложения, например в ``application.yml``:

.. code-block:: yaml

    ecos-notifications:
        startup-notification:
            enabled: true
            body: Microservice ecos-notifications successfully started and ready for operation. This is a test message – no reply is needed.
            title: Microservice ecos-notifications successfully started and ready for operation
            recipient: admin@example.org

Замените ``admin@example.org`` адресом своего получателя. Перед включением тестового письма настройте :ref:`SMTP-подключение и исходящий адрес<ecos-notifications-settings>`.

.. list-table::
   :header-rows: 1
   :class: tight-table

   * - Параметр
     - Описание
   * - ``enabled``
     - ``true``/``false`` — включена или выключена отправка сообщения
   * - ``body``
     - Тело тестового сообщения. Передаётся как HTML напрямую, без обработки Freemarker.
   * - ``title``
     - Тема тестового сообщения
   * - ``recipient``
     - Один email-адрес получателя. Это строковое поле, а не список пользователей или ролей.

В поставляемом ``application.yml`` отправка включена. Обработчик вызывается после готовности приложения (``ApplicationReadyEvent``), кроме профиля ``test``.

Письмо формируется при каждом таком запуске экземпляра сервиса, а не только после первой установки. Чтобы отключить его, переопределите:

.. code-block:: yaml

    ecos-notifications:
        startup-notification:
            enabled: false

Тестовое письмо отправляется напрямую встроенным email-отправителем: выбор записей журнала «Отправители», их условия и конфигурации, обычная регистрация уведомления и очередь повторов не используются. Отключение ``default-email-sender`` в журнале само по себе не отключает это письмо — используйте ``startup-notification.enabled``.

При выборе From применяются общие настройки ``ecos-notifications.email.from.fixed``, ``from.default`` и ``from.mapping``, описанные в :ref:`настройке SMTP<ecos-notifications-settings>`.

Обработчик запуска не создаёт запись в журнале уведомлений и не ставит неудачную отправку в очередь автоматических повторов. Исключение отправки не перехватывается внутри этого обработчика: диагностируйте его по логам запуска сервиса.

Получение тестового письма подтверждает работу этого SMTP-сценария, но не проверяет всю цепочку шаблонов, маршрутизации и повторов обычных уведомлений.
