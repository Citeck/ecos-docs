.. _ecos-notifications-settings:

Настройка подключения микросервиса ecos-notifications
=======================================================

.. contents::

Для отправки писем пользователям необходимо настроить подключение микросервиса ecos-notifications к SMTP-серверу.

Эти параметры задаются в конфигурации сервиса (**spring properties**) и обычно настраиваются не через интерфейс, а при развертывании приложения: например, через application.yml, переменные окружения, Docker Compose, Helm chart или другой способ конфигурации.

Ниже пример для Почты Mail: ``smtp.mail.ru``, порт ``465``, SSL/TLS — согласно `инструкции провайдера <https://help.mail.ru/mail/login/mailer/>`_. Вместо ``user@mail.ru`` укажите свой адрес, а вместо ``REPLACE_WITH_APP_PASSWORD`` — `пароль для внешнего приложения <https://help.mail.ru/mail/faq/password/external/>`_. Обычный пароль ящика для такого подключения не подходит.

.. tab-set::

   .. tab-item:: application.yml

      .. code-block:: yaml

       spring:
         mail:
           host: smtp.mail.ru
           port: 465
           username: user@mail.ru
           password: REPLACE_WITH_APP_PASSWORD
           properties:
             mail:
               smtp:
                 auth: true
                 ssl:
                   enable: true
                 connectiontimeout: 10000
                 timeout: 10000
                 writetimeout: 10000
                 sendpartial: true

       ecos-notifications:
         email:
           from:
             fixed: user@mail.ru

   .. tab-item:: Переменные окружения

      .. code-block:: text

       SPRING_MAIL_HOST=smtp.mail.ru
       SPRING_MAIL_PORT=465
       SPRING_MAIL_USERNAME=user@mail.ru
       SPRING_MAIL_PASSWORD=REPLACE_WITH_APP_PASSWORD
       SPRING_MAIL_PROPERTIES_MAIL_SMTP_AUTH=true
       SPRING_MAIL_PROPERTIES_MAIL_SMTP_SSL_ENABLE=true
       SPRING_MAIL_PROPERTIES_MAIL_SMTP_CONNECTIONTIMEOUT=10000
       SPRING_MAIL_PROPERTIES_MAIL_SMTP_TIMEOUT=10000
       SPRING_MAIL_PROPERTIES_MAIL_SMTP_WRITETIMEOUT=10000
       SPRING_MAIL_PROPERTIES_MAIL_SMTP_SENDPARTIAL=true
       ECOSNOTIFICATIONS_EMAIL_FROM_FIXED=user@mail.ru

В стандартном `Spring Boot binding <https://docs.spring.io/spring-boot/reference/features/external-config.html#features.external-config.typesafe-configuration-properties.relaxed-binding.environment-variables>`_ точки заменяются подчёркиваниями, а дефисы удаляются. Поэтому ``ecos-notifications.email.from.fixed`` соответствует ``ECOSNOTIFICATIONS_EMAIL_FROM_FIXED``. Дополнительные соглашения об именах переменных могут задаваться конфигурацией конкретного развёртывания.

Для другого SMTP-сервера используйте параметры своего провайдера. Если сервер требует порт ``587`` с STARTTLS, задайте ``spring.mail.properties.mail.smtp.starttls.enable=true`` и ``starttls.required=true``, а ``ssl.enable`` выключите. Не смешивайте этот режим с SSL/TLS-подключением на порту ``465``.

Параметры ``spring.mail.*`` задают SMTP-подключение, а настройки **Отправителя / Sender** в интерфейсе определяют, какие уведомления через него обрабатываются. Проверьте активность ``default-email-sender`` в журнале :ref:`Отправители<senders>`.

Выбор исходящего адреса
--------------------------

Параметр ``ecos-notifications.email.from.fixed`` заменяет From любого email-уведомления, включая адрес, заданный в BPMN. Если ``fixed`` пустой, для пустого From сообщения используется ``from.default``, а для непустого нормализованного адреса применяется ``from.mapping``. Эти настройки относятся к блоку ``ecos-notifications.email``.

``spring.mail.username`` — имя входа на SMTP-сервер; оно само по себе не задаёт From уведомления. В примере выше From явно закреплён через ``fixed``. Если ``fixed`` пуст, ``mapping`` не содержит исходный адрес, а From сообщения непустой, используется этот исходный адрес.

Параметры, влияющие на повторные отправки
-------------------------------------------

Помимо параметров подключения, поведение микросервиса при сбоях отправки задаётся блоком
``ecos-notifications.retry`` — см. :ref:`повторные попытки отправки <notifications-label>`.

Значения по умолчанию рассчитаны на типовой сценарий, менять их обычно не требуется.

Некорректные значения параметров retry могут остановить запуск. Несоответствие времени аренды размеру пачки и SMTP-таймаутам диагностируется предупреждением и не исправляется автоматически.

.. warning::

   В поставке ecos-notifications заданы конечные SMTP-таймауты ``10000`` мс и ``sendpartial: true``.
   При изменении таймаутов учитывайте время аренды и размер пачки повторов. Значение ``0``
   не задаёт конечный таймаут; сохраняйте положительные значения.

.. code-block:: yaml

 spring:
   mail:
     properties:
       mail:
         smtp:
           connectiontimeout: 10000
           timeout: 10000
           writetimeout: 10000
           sendpartial: true

.. list-table::
   :header-rows: 1
   :widths: 25 75
   :class: tight-table

   * - Параметр
     - Описание
   * - ``connectiontimeout``, ``timeout``, ``writetimeout``
     - Таймауты подключения, чтения и записи соответственно, в миллисекундах. Должны быть конечными: иначе зависшее соединение может надолго занять обработчик отправки.
   * - ``sendpartial``
     - Доставлять письмо принявшим его получателям вместо отмены отправки целиком, если
       часть адресов отклонена сервером. При обнаруженном частичном принятии уведомление получает SENT с примечанием об отклонённых адресах; автоматического повтора для них не будет. Подробнее — :ref:`Уведомления<notifications-label>`.
