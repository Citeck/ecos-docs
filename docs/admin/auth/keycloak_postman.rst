.. _keycloak_postman:

Настройки аутентификации для работы с Records API из внешних систем
===================================================================

.. contents::
   :depth: 3

В статье описана настройка доступа внешней системы к Records API Citeck через OAuth 2.0 с типом выдачи токена **Client Credentials**. Внешняя система получает токен доступа в Keycloak по **Client ID** и **Client Secret**, затем передаёт его в запросах к Citeck.

.. note::

   Инструкция ориентирована на **Keycloak 26**. Названия элементов интерфейса Postman могут отличаться в зависимости от версии.

Подготовка
----------

Для настройки необходимы:

* доступ к административной консоли Keycloak и право создавать клиентов в реалме Citeck;
* права администратора Citeck для создания пользователя и назначения ему разрешений;
* адрес Citeck, адрес Keycloak и имя реалма, используемого Citeck;
* Postman для получения токена и проверки запросов.

В примере используется Client ID ``records-integration``. Замените его своим идентификатором и используйте одно значение во всех шагах.

Создание клиента в Keycloak
-----------------------------

1. Откройте административную консоль Keycloak. Для установки с префиксом ``/ecos-idp/auth`` пример адреса:

   .. code-block:: text

      https://<host>/ecos-idp/auth/admin/master/console/

   Фактический адрес зависит от конфигурации установки. Выберите реалм, который используется Citeck.

.. image:: _static/keycloack_postman/01.png
       :width: 700
       :align: center

2. Перейдите в :guilabel:`Clients` и нажмите :guilabel:`Create client`.

.. image:: _static/keycloack_postman/02.png
       :width: 700
       :align: center

3. На шаге :guilabel:`General settings` укажите:

   * **Client type** — ``OpenID Connect``;
   * **Client ID** — ``records-integration``.

   Нажмите :guilabel:`Next`.

.. image:: _static/keycloack_postman/03.png
       :width: 700
       :align: center

4. На шаге :guilabel:`Capability config` включите:

   * **Client authentication**;
   * **Service accounts roles**.

   Для клиента, предназначенного только для Client Credentials, отключите **Standard flow**, **Direct access grants**, **Implicit flow** и остальные ненужные потоки. Завершите создание клиента кнопкой :guilabel:`Save`; если мастер предлагает дополнительные шаги, перейдите к ним через :guilabel:`Next`.

   Для Client Credentials браузерное перенаправление не используется, поэтому заполнять **Valid redirect URIs** и **Web origins** для этого сценария не требуется.

.. image:: _static/keycloack_postman/04.png
       :width: 700
       :align: center

.. raw:: html

   <div style="height: 1.5rem;"></div>

.. image:: _static/keycloack_postman/05.png
       :width: 700
       :align: center

5. Откройте вкладку :guilabel:`Credentials` созданного клиента. Убедитесь, что выбран способ аутентификации **Client Id and Secret**, и скопируйте **Client secret** для настройки Postman.

   Храните секрет в защищённом месте. При замене секрета обновите его во всех внешних системах, которые используют этого клиента.

.. image:: _static/keycloack_postman/06.png
       :width: 700
       :align: center

.. note::

   В старой консоли Keycloak настройке **Client authentication** соответствует **Access Type: confidential**, а настройке **Service accounts roles** — **Service Accounts Enabled**.

Создание сервисного пользователя в Citeck
-------------------------------------------

Keycloak создаёт для клиента сервисный аккаунт. Для настройки доступа к данным в Citeck создайте соответствующего пользователя.

1. Откройте Citeck, подключённый к выбранному реалму Keycloak. В рабочем пространстве **«Раздел администратора»** перейдите в **«Пользователи»** и откройте форму создания пользователя.

.. image:: _static/keycloack_postman/07.png
       :width: 700
       :align: center

2. В поле **«Системное имя»** укажите:

   .. code-block:: text

      service-account-records-integration

   Имя формируется по шаблону ``service-account-<client-id>``. Используйте именно **Client ID**, а не отображаемое имя клиента в Keycloak. Заполните остальные обязательные поля формы и сохраните пользователя.

.. image:: _static/keycloack_postman/08.png
       :width: 500
       :align: center

3. Назначьте пользователю группы и разрешения, необходимые для чтения или изменения нужных записей через Records API. Набор разрешений зависит от выполняемых операций и настроек доступа к данным.

.. note::

   Если включена :ref:`синхронизация пользователей Citeck с Keycloak <keycloak_ecos_integration>`, сохранение пользователя может вызвать обновление соответствующего аккаунта в Keycloak. После настройки проверьте получение токена и выполнение запроса с правами сервисного пользователя.

Получение адреса выдачи токена
--------------------------------

Адрес выдачи токена зависит от внешнего адреса Keycloak и имени реалма. Чтобы определить его, откройте discovery-документ нужного реалма. Для установки с префиксом ``/ecos-idp/auth``:

.. code-block:: text

   https://<host>/ecos-idp/auth/realms/<realm>/.well-known/openid-configuration

Замените ``<host>`` адресом сервера, а ``<realm>`` — именем реалма Citeck. Из JSON-ответа скопируйте значение ``token_endpoint``. Для указанного примера оно имеет вид:

.. code-block:: text

   https://<host>/ecos-idp/auth/realms/<realm>/protocol/openid-connect/token

Используйте фактическое значение из discovery-документа. Если Keycloak доступен по другому адресу или префиксу, путь будет отличаться.

Настройка Postman
-----------------

1. Создайте запрос в Postman. На вкладке :guilabel:`Authorization` выберите тип **OAuth 2.0**.

2. Выберите добавление токена в заголовки запроса (**Request Headers**) и укажите **Header Prefix** — ``Bearer``.

3. В разделе :guilabel:`Configure New Token` заполните настройки:

.. list-table::
   :class: tight-table
   :header-rows: 1
   :widths: 35 65

   * - Поле
     - Значение
   * - **Token Name**
     - Произвольное имя, например ``Citeck Records API``.
   * - **Grant Type**
     - ``Client Credentials``.
   * - **Access Token URL**
     - Значение ``token_endpoint`` из discovery-документа.
   * - **Client ID**
     - ``records-integration``.
   * - **Client Secret**
     - Секрет со вкладки **Credentials** клиента Keycloak.
   * - **Client Authentication**
     - ``Send as Basic Auth header``.

.. image:: _static/keycloack_postman/09.png
       :width: 700
       :align: center

При выборе **Send as Basic Auth header** Postman передаёт Client ID и Client Secret в заголовке Basic Auth при обращении к Keycloak за токеном. Полученный токен доступа используется отдельно — в запросах к Records API с префиксом ``Bearer``.

4. Нажмите :guilabel:`Get New Access Token`. После успешного получения токена нажмите :guilabel:`Use Token`.

.. image:: _static/keycloack_postman/10.png
       :width: 700
       :align: center

.. raw:: html

   <div style="height: 1.5rem;"></div>

.. image:: _static/keycloack_postman/11.png
       :width: 700
       :align: center

Отправка запроса к Records API
--------------------------------

1. Укажите метод **POST** и адрес нужной операции. Например, для поиска или чтения атрибутов записей:

   .. code-block:: text

      https://<host>/gateway/api/records/query

2. На вкладке :guilabel:`Body` выберите **raw** и формат **JSON**. Заполните тело по подходящему :ref:`примеру использования Records API <API_examples>`.

3. Убедитесь, что в настройках авторизации выбран полученный токен. Postman должен передать следующие заголовки:

   .. code-block::

      Authorization: Bearer <access_token>
      Content-Type: application/json

4. Нажмите :guilabel:`Send` и проверьте ответ. Убедитесь, что сервисному пользователю доступны ожидаемые данные и операции.

.. image:: _static/keycloack_postman/12.png
       :width: 700
       :align: center

Получение нового токена
------------------------

Токен доступа имеет ограниченный срок действия. После его истечения повторно нажмите **Get New Access Token → Use Token**.

Для Client Credentials Keycloak по умолчанию не возвращает refresh token. Внешняя система получает новый access token повторным запросом с Client ID и Client Secret.

Дополнительная информация
---------------------------

* :ref:`Примеры использования Records API для внешних систем <API_examples>`.
* :ref:`Аутентификация в Citeck <authentication>`.
* `Сервисные аккаунты Keycloak <https://www.keycloak.org/docs/latest/server_admin/index.html#_service_accounts>`_.
* `Настройка OAuth 2.0 в Postman <https://learning.postman.com/latest-v-12/docs/use/send-requests/authorization/oauth-20>`_.

Пример проверочного запроса
----------------------------

После получения токена можно проверить чтение сервисного пользователя, созданного в Citeck. Пользователь должен существовать, а сервисному аккаунту должны быть доступны его данные.

В Postman укажите метод **POST** и адрес Citeck:

.. code-block:: text

   https://<host>/gateway/api/records/query

Для локальной установки, доступной по ``http://localhost``, адрес запроса будет ``http://localhost/gateway/api/records/query``.

На вкладке :guilabel:`Authorization` выберите полученный токен. На вкладке :guilabel:`Body` выберите **raw → JSON** и вставьте:

.. code-block:: json

   {
     "records": [
       "emodel/person@service-account-records-integration"
     ],
     "attributes": {
       "name": ".disp"
     }
   }

Если используется другой Client ID, замените ``service-account-records-integration`` системным именем соответствующего пользователя Citeck.

Нажмите :guilabel:`Send`. При успешном чтении ответ содержит запись с указанным ``id`` и атрибут ``name`` с её отображаемым именем. Проверьте статус **200 OK**, возвращённые данные и отсутствие сообщений об ошибках. Одного статуса **200 OK** недостаточно для проверки результата операции.

Ошибка получения административного токена Keycloak
----------------------------------------------------

При создании пользователя в Citeck с включённой синхронизацией с Keycloak может появиться ошибка:

.. code-block:: text

   Cannot obtain Keycloak admin token. Status: 401

Она означает, что Citeck не удалось аутентифицироваться для получения административного токена Keycloak. Проверьте настройки :ref:`интеграции с Keycloak <keycloak_ecos_integration>` в микросервисе **ecos-model**. В конфигурации запуска они могут задаваться переменными окружения:

.. code-block:: yaml

   ECOS_INTEGRATIONS_KEYCLOAKADMIN_ENABLED: "true"
   ECOS_INTEGRATIONS_KEYCLOAKADMIN_URL: "http://keycloak:8080"
   ECOS_INTEGRATIONS_KEYCLOAKADMIN_USER: "<административный пользователь Keycloak>"
   ECOS_INTEGRATIONS_KEYCLOAKADMIN_PASSWORD: "<пароль административного пользователя>"

Значения приведены как шаблон. Адрес должен быть доступен из **ecos-model** и соответствовать внутреннему адресу и префиксу Keycloak в вашей установке.

Для устранения ошибки:

1. Проверьте вход в Keycloak с логином и паролем, указанными в настройках интеграции, в реалме, используемом для административной аутентификации. Открытая ранее сессия браузера не подтверждает актуальность пароля в конфигурации.
2. Проверьте фактические настройки запущенного **ecos-model**: значения могут переопределяться переменными окружения и дополнительными файлами конфигурации.
3. Проверьте адрес Keycloak. Если он работает с префиксом ``/ecos-idp/auth``, этот префикс должен присутствовать во внутреннем URL интеграции. Если префикс добавляет только внешний прокси, внутренний адрес может отличаться. В контейнере ``localhost`` указывает на сам контейнер.
4. Исправьте учётные данные или адрес и примените конфигурацию. При изменении переменных окружения контейнера пересоздайте контейнер **ecos-model**, затем повторите создание пользователя.

Административные учётные данные этой интеграции используются для синхронизации пользователей. Настройки **Client ID** и **Client Secret** клиента ``records-integration`` используются отдельно — для получения токена внешней системой в Postman.
