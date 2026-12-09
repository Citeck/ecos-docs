.. _form_examples:

Примеры компонент. How to
==========================

.. contents::
     :depth: 3

В данном разделе собраны практические примеры настройки компонент форм платформы Citeck, а также типовые сценарии («How to») — скрипты и конфигурации для решения часто встречающихся задач: управление видимостью полей, автозаполнение, обработка событий и другие.

Columns
--------

.. _sample_columns_component:

.. dropdown:: Columns
   :color: secondary



   Компонент **Columns** позволяет удобно расположить компоненты формы.

   .. image:: _static/form_examples/columns_1.png
          :width: 200
          :align: center

   **Свойства столбца** - основной параметр настройки, позволяет определить как по колонкам будет разбиваться компонент. Компонент основан на использовании Bootstrap Grid.

   .. image:: _static/form_examples/columns_2.png
          :width: 600
          :align: center

   На вкладке **«Вид»** в разделе **Свойства столбца** указать количество столбцов и их размер.

   .. image:: _static/form_examples/columns_3.png
          :width: 400
          :align: center

   Далее нажать **"Сохранить"**. Результат:

   .. image:: _static/form_examples/columns_4.png
          :width: 600
          :align: center

Text field
------------

.. _sample_text_field_component:

.. dropdown:: Text field
   :color: secondary



   **Text field** - текстовый компонент.

   На вкладке **«Базовые»** заполняется:

   .. list-table::
      :header-rows: 1
      :widths: 20 80
      :class: tight-table

      * - Поле
        - Описание
      * - **Название поля** (1)
        - Имя компонента, как оно будет отражаться на форме.
      * - **Имя свойства** (2)
        - Имя свойства в типе данных.

   Обязательность поля выставляется отдельным чекбоксом. **(3)**

   .. image:: _static/form_examples/Text_field_1.png
          :width: 600
          :align: center

   Автофокус - автоматическая устанавка курсора ввода, без необходимости кликать на него мышью:

   .. image:: _static/form_examples/Text_field_2.png
          :width: 600
          :align: center


ECOS Select Component
----------------------

.. _sample_ecos_select_component:

.. dropdown:: ECOS Select Component
   :color: secondary



   **ECOS Select Component** - компонент формы для выбора значения из списка.

   На вкладке **«Базовые»** заполняется:

   .. list-table::
      :header-rows: 1
      :widths: 20 80
      :class: tight-table

      * - Поле
        - Описание
      * - **Название поля** (1)
        - Имя компонента, как оно будет отражаться на форме.
      * - **Имя свойства** (2)
        - Имя свойства в типе данных.

   Обязательность поля выставляется отдельным чекбоксом. **(3)**

   .. image:: _static/form_examples/ECOS_Select_1.png
          :width: 600
          :align: center

   На вкладке **«Данные»** в **"Типе источника данных"** выбрать **Values** **(1)**.

   **Data Source Values** заполняется значениями, которые должны быть для выбора в списке **(2)**:

   .. list-table::
      :header-rows: 1
      :widths: 20 80
      :class: tight-table

      * - Поле
        - Описание
      * - **Название поле**
        - Отображаемое имя.
      * - **Значение**
        - Значение, которое содержится.

   .. image:: _static/form_examples/ECOS_Select_2.png
          :width: 400
          :align: center


Date / Time Component
----------------------

.. _sample_date_time_component:

.. dropdown:: Date / Time Component
   :color: secondary



   **Date / Time Component** - компонент даты / времени.

   На вкладке **«Базовые»** заполняется:

   .. list-table::
      :header-rows: 1
      :widths: 20 80
      :class: tight-table

      * - Поле
        - Описание
      * - **Название поля** (1)
        - Имя компонента, как оно будет отражаться на форме.
      * - **Имя свойства** (2)
        - Имя свойства в типе данных.

   Обязательность поля выставляется отдельным чекбоксом. **(3)**

   .. image:: _static/form_examples/Date_Time_1.png
          :width: 600
          :align: center

   На вкладке **«Вид»** указать формат даты **(5)** и возможность ручного ввода **(4)**.

   .. image:: _static/form_examples/Date_Time_2.png
          :width: 400
          :align: center

   Для изменения формата даты/времени перейдите во вкладку - **вкладка «Вид» - Формат**:

   .. image:: _static/form_examples/Date_Time_3.png
          :width: 600
          :align: center

Значение по умолчанию — текущая дата
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. dropdown:: Значение по умолчанию — текущая дата
   :color: secondary


   Для установки текущей даты в качестве значения по умолчанию используйте свойство **customDefaultValue** на вкладке **«Данные»**. Свойство принимает JavaScript-выражение, результат которого присваивается переменной ``value``.

   .. note::

      Статическое свойство ``defaultValue`` не поддерживает динамические значения (например, ``"now"`` не работает). Для динамических значений всегда используйте ``customDefaultValue``.

   Пример JSON-конфигурации компонента:

   .. code-block:: json

      {
        "key": "startDate",
        "type": "datetime",
        "input": true,
        "format": "yyyy-MM-dd",
        "enableTime": false,
        "customDefaultValue": "value = new Date();",
        "defaultValue": ""
      }

   В поле **Custom Default Value** в билдере форм введите:

   .. code-block:: javascript

      value = new Date();

   Пустое поле при создании записи может быть заполнено текущей датой. Применение значения по умолчанию зависит от компонента и начальных данных; оно не предназначено для безусловной перезаписи уже заполненного поля. Подробнее см. :ref:`customDefaultValue<custom_default_value>`.


Select Journal Component
-------------------------

.. _sample_select_journal_component:

.. dropdown:: Select Journal Component
   :color: secondary



   **Select Journal Component** - компонент для выбора значения из журнала.

   На вкладке **«Базовые»** заполняется:

   .. list-table::
      :header-rows: 1
      :widths: 20 80
      :class: tight-table

      * - Поле
        - Описание
      * - **Название поля** (1)
        - Имя компонента, как оно будет отражаться на форме.
      * - **Имя свойства** (2)
        - Имя свойства в типе данных.

   Обязательность поля выставляется отдельным чекбоксом. **(3)**

   .. image:: _static/form_examples/Select_Journal_1.png
          :width: 600
          :align: center

   На вкладке **«Данные»** заполняется **ID журнала** - идентификатор журнала, который будет использовать в компоненте. (4)

   .. image:: _static/form_examples/Select_Journal_2.png
          :width: 400
          :align: center

Select Orgstruct Component
----------------------------

.. _sample_select_orgstruct_component:

.. dropdown:: Select Orgstruct Component
   :color: secondary



   **Select Orgstruct Component** - компонент для выбора из оргструктуры.

   На вкладке **«Базовые»** заполняется:

   .. list-table::
      :header-rows: 1
      :widths: 20 80
      :class: tight-table

      * - Поле
        - Описание
      * - **Название поля** (1)
        - Имя компонента, как оно будет отражаться на форме.
      * - **Имя свойства** (2)
        - Имя свойства в типе данных.

   .. image:: _static/form_examples/form_4.png
          :width: 600
          :align: center

   На вкладке **«Кастомные»** - можно указать:

   - допустимый **«Разрешенный тип полномочий»** **(3)**
   - **Текущий пользователь по умолчанию** - настройка, позволяющая подставить в компонент пользователя, который открыл форму на создание **(4)**.

Текущий пользователь по умолчанию
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. dropdown:: Текущий пользователь по умолчанию
   :color: secondary


   Для автоматической подстановки текущего пользователя используйте **currentUserByDefault**. Подстановка выполняется для пустого поля, ещё не изменённого пользователем, при ``options.formMode = 'CREATE'`` и вне режима чтения. Режим задаётся в options формы; JSON компонента его не устанавливает. Подробные условия см. в :ref:`настройке текущего пользователя по умолчанию<current_user_by_default>`.

   Пример JSON-конфигурации:

   .. code-block:: json

      {
        "key": "responsible",
        "type": "selectOrgstruct",
        "input": true,
        "allowedAuthorityType": "USER",
        "currentUserByDefault": true,
        "defaultValue": ""
      }

   .. note::

      Свойство ``currentUserByDefault`` — встроенная настройка компонента ``selectOrgstruct``. Для других типов компонентов используйте ``customDefaultValue`` (см. :ref:`Custom Default Value <custom_default_value>`).

   .. image:: _static/form_examples/form_5.png
          :width: 600
          :align: center

   Для выбора подразделения:

   .. image:: _static/form_examples/form_5_1.png
          :width: 600
          :align: center

Button Component
---------------------

.. _sample_button_component:

.. dropdown:: Button Component
   :color: secondary



   **Button Component** - компонент для добавления кнопок для выполнения различных действий в форме.

   На вкладке **«Базовые»** заполняются:

   .. list-table::
      :header-rows: 1
      :widths: 20 80
      :class: tight-table

      * - Поле
        - Описание
      * - **Название поля** (1)
        - Наименование кнопки, как оно будет отражаться на форме.
      * - **Имя свойства** (2)
        - Имя свойства кнопки.
      * - **Действия** (3)
        - Указать действие кнопки.

   .. image:: _static/form_examples/button.png
          :width: 600
          :align: center

   Для отображения кнопки на всю ширину ячейки на вкладке **«Вид»** включите настройку ``block``. Она задаёт ширину кнопки; запрет нажатия настраивается отдельно через ``disabled`` (**«Заблокирован ввод»**).

   .. image:: _static/form_examples/button_1.png
          :width: 600
          :align: center

Panel
-------

.. _sample_panel_component:

.. dropdown:: Panel
   :color: secondary



   **Panel**  - компонент - заголовок, в который помещаются близкие по смыслу компоненты.

   .. image:: _static/form_examples/form_2.png
          :width: 200
          :align: center

   Заполняется **«Имя свойства»** - имя компонента.

   .. image:: _static/form_examples/form_3.png
          :width: 600
          :align: center

   На вкладке **«Вид»** заполните заголовок панели (``title``) **(2)**. Ключ компонента (``key``) и отображаемый заголовок задаются отдельно:

   .. image:: _static/form_examples/form_14.png
          :width: 600
          :align: center

Async Data Component
----------------------

.. _sample_async_data_component:

.. dropdown:: Async Data Component
   :color: secondary



   **Async Data Component** - асинхронный компонент.

   .. image:: _static/form_examples/form_12_1.png
          :width: 500
          :align: center

   Справочник **Грейд** (тип данных hr-grades-type) содержит в себе информацию о должности (offerposition), вилке оклада (gradesSalary) и премии (gradesPrize).

   При выборе **Должности** автоматически заполнятся соответствующие ей поля **Грейд** и **Зарплатная вилка и премия**:

   .. image:: _static/form_examples/form_6.png
          :width: 200
          :align: center

   На вкладке **«Асинхронные данные»** заполняется:

   - **Название поля** - имя компонента, как оно будет отражаться на форме **(1)**.
   - **Тип данных** - тип данных **(2)**.

   .. image:: _static/form_examples/form_7.png
          :width: 600
          :align: center

   Пояснения к скрипту **(3)**:

   .. image:: _static/form_examples/form_8.png
          :width: 500
          :align: center

   - **emodel/type@hr-grades-type** - тип, из которого необходимо получить данные.
   - **gradesSimpleRoleTypeAssoc** - сравниваемое свойство типа, из которого получаем данные.
   - **offerPosition** - свойство, которое используем для сравнения со свойством типа, из которого получаем данные.

   В **«Атрибуты»** указываются атрибуты, который необходимо получить **(4)**.

   На вкладке **«Расширенные настройки»** заполняется:

   - **Обновлять при** -параметр, в котором указывается элемент формы, которые следует отслеживать **(5)**.

   .. image:: _static/form_examples/form_9.png
          :width: 400
          :align: center

   На вкладке **«API»** заполняется:

   - **Имя свойства** - имя свойства компонента **(6)**.

   .. image:: _static/form_examples/form_10.png
          :width: 400
          :align: center

   Чтобы компонент формы реагировал на асинхронный компонент, необходимо сделать следующие настройки во вкладке **«Данные»** в компоненте **Грейд**:

   .. image:: _static/form_examples/form_11.png
          :width: 400
          :align: center

   В **Обновлять при** указать компонент, при изменении которого будет реагировать компонент, для которого необходимо получить данные из асинхронного компонента.

   В **Вычисляемые значения**:

   .. image:: _static/form_examples/form_12.png
          :width: 400
          :align: center

   Теперь при выборе **Должности** в компонент формы **«Грейд»** в зависимости от значения компонента **«Должность»**, будет автоматически выставлено значение.

   :ref:`Подробнее об Async Data<async_data_component>`



.. _sample_select_hierarchical_component:

Select Hierarchical Component
------------------------------

.. dropdown:: Select Hierarchical Component
   :color: secondary


   Компонент **Select Hierarchical** позволяет выбирать элементы из иерархически организованного справочника. Для его настройки необходимо предварительно подготовить тип данных с самореферентной ассоциацией.

   **Шаг 1. Подготовить тип данных**

   В типе данных добавить атрибут — ассоциацию, ссылающуюся на саму себя. При необходимости выставить множественность.

   .. image:: _static/form_examples/Hierarchical_01.png
          :width: 700
          :align: center

   **Шаг 2. Добавить компонент на форму**

   Добавить на форму компонент **Select Hierarchical**, указав в поле **Имя свойства** название атрибута из типа данных:

   .. grid:: 2
      :gutter: 2

      .. grid-item::

         .. image:: _static/form_examples/Hierarchical_02.png
            :width: 500
            :align: left

      .. grid-item::

         .. image:: _static/form_examples/Hierarchical_03.png
            :width: 500
            :align: left

   **Результат:**

   .. image:: _static/form_examples/Hierarchical_04.png
          :width: 700
          :align: center

   Подробно :ref:`см.<hierarchical-view>`

   Тип данных через ассоциацию может быть использован в другом типе данных.

   Для этого необходимо добавить в другом типе данных атрибут-ассоциацию на тип данных с иерархией

   .. image:: _static/form_examples/Hierarchical_08.png
          :width: 700
          :align: center

   На форме использовать компонент **Select Hierarchical**, указав в поле **Имя свойства** название атрибута-ассоциации. На вкладке **Кастомные** указать иерархический тип данных, который был подготовлен на **шаге 1**.

   .. grid:: 2
      :gutter: 2

      .. grid-item::

         .. image:: _static/form_examples/Hierarchical_06.png
            :width: 500
            :align: left

      .. grid-item::

         .. image:: _static/form_examples/Hierarchical_07.png
            :width: 500
            :align: left

   **Результат:**

   .. image:: _static/form_examples/Hierarchical_05.png
          :width: 600
          :align: center

How to
------------

Сделать компонент нередактируемым
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. dropdown:: Сделать компонент нередактируемым
   :color: secondary


   На вкладке **«Базовые»** включите **«Заблокирован ввод»** (``disabled``). Компонент останется видимым, но ввод будет запрещён. Настройка **«Скрыть поле»** (``hidden``) скрывает компонент и задаётся отдельно.

   .. image:: _static/form_examples/form_13.png
          :width: 600
          :align: center


Скрыть поле на форме, если оно пустое
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. dropdown:: Скрыть поле на форме, если оно пустое
   :color: secondary


   Полезно, например, на :ref:`канбан-доске<kanban_board>`:

   .. image:: _static/form_examples/form_15.png
          :width: 450
          :align: center

   Для текстового поля можно использовать следующий скрипт:

   .. code-block::

         show = !_.isEmpty(value)

   Для числовых и логических полей используйте проверку, соответствующую типу данных: ``_.isEmpty`` считает пустыми также числа и логические значения. Например, чтобы скрывать поле только при ``null`` или ``undefined``:

   .. code-block:: javascript

         show = value !== null && value !== undefined;


Статус
~~~~~~~~~~~~~~~~~~

.. dropdown:: Статус
   :color: secondary


   На форме документа :ref:`статус<associations>` может быть отражен следующим образом:

   .. image:: _static/form_examples/form_status.png
          :width: 700
          :align: center

   В компоненте  :ref:`Text field <Text_Field>`:

   - название поля может быть любым,
   - имя свойства -  **_status**,
   - скрыть и заблокировать на ввод, если необходимо не отображать на форме.


Показывать поле  через "логику"
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. dropdown:: Показывать поле  через "логику"
   :color: secondary


   На вкладке **«Отображение»** перейдите в **Расширенные условия отображения**:

   .. image:: _static/form_examples/form_mode_1.png
          :width: 600
          :align: center

   .. code-block::

         show = _.get(data, 'asyncDataField.boolAttribute', false);

   Вместо **asyncDataField** и **boolAttribute** ваши данные. Если нужно, то логику в скрипте можно расширить.

   Если необходима логика на несколько атрибутов, то можно использовать компонент **Панель**. И внутри нее уже разместить нужные атрибуты. Визуально панель можно настроить, чтобы её присустствие никак не отображалось.


Показывать поле только в определенном режиме формы
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. dropdown:: Показывать поле только в определенном режиме формы
   :color: secondary


   На вкладке **«Отображение»** перейдите в **Расширенные условия отображения**:

   .. image:: _static/form_examples/form_mode.png
          :width: 600
          :align: center

   .. code-block::

         const {options} = instance || {};
         const {formMode} = options || {};
         var isCreateMode = formMode === 'CREATE';

         show = !isCreateMode;

   где **formMode** может быть:

     - **CREATE** -  форма создания;
     - **VIEW** - форма просмотра;
     - **EDIT** - форма редактирования;
     - **CLONE** - форма клонирования.

   Условие выше скрывает поле только в ``CREATE`` и оставляет видимым в ``CLONE``. Если поле нужно скрывать и при клонировании, учитывайте оба режима.


Автосабмит формы при выборе в списке или чекбоксе
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. dropdown:: Как настроить автосабмит
   :color: secondary

   Подпишитесь на событие изменения компонента. Не вызывайте отправку из **Вычисляемого значения**: такое выражение может выполняться при инициализации и нескольких проходах расчёта.

   В этом примере автосабмит включается пользователем после загрузки формы:

   1. Добавьте список с ключом ``selectWithSubmit`` и Checkbox с ключом ``submitOnCheckBox``.
   2. Добавьте кнопку **«Включить автосабмит»**, выберите **Действия: Custom**. Поля **Вычисляемое значение** и **Обновлять при** у этой кнопки оставьте пустыми.
   3. В **Button Custom Logic** поместите обработчик:

   .. code-block:: javascript

         const form = instance.root;
         if (!form._autoSubmitOnSelection) {
           const keys = new Set(['selectWithSubmit', 'submitOnCheckBox']);
           let timer;
           let pending = false;
           let busy = false;

           const flush = () => {
             timer = null;
             if (!form.element || !form.element.isConnected) {
               pending = false;
               return;
             }
             if (!pending || busy) {
               return;
             }
             if (form.submitting) {
               timer = setTimeout(flush, 200);
               return;
             }
             pending = false;
             busy = true;
             Promise.resolve()
               .then(() => form.submit())
               .catch(error => console.error('Auto-submit failed', error))
               .finally(() => {
                 busy = false;
                 if (pending) {
                   timer = setTimeout(flush, 200);
                 }
               });
           };

           const onChange = event => {
             const flags = event && event.flags || {};
             if (!event || !keys.has(event.component && event.component.key) ||
                 !(flags.modified || flags.changeByUser)) {
               return;
             }
             pending = true;
             clearTimeout(timer);
             timer = setTimeout(flush, 200);
           };
           form._autoSubmitOnSelection = onChange;
           form.on('componentChange', onChange);
         }
         instance.disabled = true;

   Откройте форму и нажмите **«Включить автосабмит»**. Затем пользовательское изменение одного из указанных полей запускает отправку после паузы 200 мс, включая снятие флажка или очистку списка. Обработчик учитывает флаги события ``modified`` / ``changeByUser``; обычная программная установка значений без этих флагов не запускает отправку.

   Кнопка включения блокируется после регистрации; повторная регистрация на той же форме не создаёт вторую подписку. Параллельные отправки исключены, а изменения во время отправки обрабатываются после её завершения. Ошибки отправки записываются в консоль; после исправления данных следующее изменение поля запускает новую попытку.

   Этот пример подходит для самостоятельной формы сохранения записи. Для формы задачи учитывайте, что отправка может завершать задачу, и настраивайте её только как явное действие пользователя.

   :download:`json с данными формы <../files/submit-on-select-example.json>`


Как загрузить на форму изображение с внешнего файлового хранилища?
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. dropdown:: Загрузка изображения с внешнего хранилища
   :color: secondary

   Для автозаполнения полей на форме можно добавить кнопку и настроить **"Действия"** = **Custom**. При этом выборе внизу появляется поле для ввода произвольного javascript кода. В это поле можно загрузить нужные данные и проставить их на форму следующим образом:

   .. code-block::

         const submission = instance.root.submission;
         instance.root.submission = {
         ...submission,
         data: {
         ...(submission.data),
         // Заполняем поле с файлом
         uploadField: contentData,
         // Заполняем текстовое поле
         textField: 'Размер файла: ' + contentData[0].size
         }
         };

   где

         - **instance** - текущий компонент (кнопка);
         - **instance.root** - форма, в которой находится наша кнопка;
         - **instance.root.submission** - данные формы.

   С простыми текстовыми/числовыми/булевыми полями в **data** можно просто положить требуемое значение. Для полей с контентом нужно предварительно загрузить контент на сервер как временный файл.

   .. code-block::

         const formData = new FormData();

         formData.append('file', file);
         formData.append('ecosType', 'temp-file');
         formData.append('mimeType', file.type);
         formData.append('name', file.name);

         return ecosFetch('/gateway/emodel/api/ecos/webapp/content', {
         method: 'POST',
         body: formData
         }).then(r => r.json()).then(data => data.entityRef);

   где

   - **file** - инстанс File - https://developer.mozilla.org/en-US/docs/Web/API/File

   В результате этого запроса получим **RecordRef** временного файла.

   Затем нужно из временного файла получить **json описание**, которое нужно для компонента на форме:

   .. code-block::

         Records.get(tempFile).load('_as.content-data[]?json').then(items =>
           items.map(element => ({
             ...element,
             data: { ...(element.data || {}), entityRef: element.recordRef }
           }))
         );

   Полученные данные можно проставить на форму, как показано в первом скрипте.

   Пример конфигурации:

   .. image:: _static/form_examples/download-and-fill.png
          :width: 500
          :align: center

   Пример типа и формы:

   :download:`yaml с данными типа <../files/example-with-download-and-fill-form-data-type.yml>`

   :download:`json с данными формы <../files/example-with-download-and-fill-form-data.json>`

   Можно загрузить эти артефакты, открыть журнал http://localhost/v2/journals?journalId=type$example-with-download-and-fill-form-data-type , создать новую сущность и нажать на форме кнопку **Download**.


Как обеспечить подсветку/выделение текста по флагу?
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. dropdown:: Подсветка / выделение текста по флагу
   :color: secondary

   1. **Для настройки произвольных стилей внутри формы можно**

         а) Добавить на форму панель (**Макет → Panel**), в которую добавить все элементы формы и настроить **"Пользовательский CSS класс"** на вкладке **"Вид"**, который будет однозначно идентифицировать нашу форму. Это нужно чтобы избежать влияния стилей на другие части системы (назовем этот класс в нашем примере ROOT_PANEL_CLASS).

         б) Добавить на форму компонент html (**Расширенные → HTML Element**), который настраиваем следующим образом:

               1. В вкладке **"Базовые"** ставим галку на **"Скрыть поле"**

               2. В вкладке **"Вид"** в поле **"Контент"** пишем вначале  произвольный текст (это нужно чтобы компонент было видно в редакторе и была возможность его отредактировать) и затем размещаем открывающий и закрывающий тэги *<style></style>*, внутри которых настраиваем произвольные стили. Чтобы стили работали только в пределах нашей формы нужно их описывать в формате .ROOT_PANEL_CLASS .inner_class { __стили__ }, где **ROOT_PANEL_CLASS** - класс, который мы настроили в п.1, а inner_class - класс элемента внутри формы.

   2. Для того чтобы **по значению флага выделялся некоторый текст** можно сделать следующее:

         а) Добавить на форму HTML компонент

               1. В поле **"Вид" → "Пользовательский CSS класс"** вводим класс, который будет однозначно идентифицировать наш html компонент (допустим HTML_TO_HIGHLIGHT)

               2. В поле **"Вид" → "Контент"** пишем произвольный текст, который будет отображаться пользователю и размечаем части этого текста, которые нужно будет подсветить в зависимости от условий используя классы.

               Например:

               .. code-block::

                 Текст до <span class="text-to-select">текст для выделения</span> текст после

         б) Добавить на форму **"Основные компоненты" → Checkbox** и делаем его скрытым в **"Базовые" → "Скрыть поле"**  если пользователю его значение знать и менять не нужно.

         в) Добавить еще один html компонент:

               3. Выставить **"Базовые" → "Скрыть поле" → "Да"**

               4. В поле **"Вид" → "Контент"** написать произвольный текст, чтобы поле было видно в редакторе

               5. **Данные → Обновлять при → Checkbox** (из пункта б)

               6. Во вкладке **"Логика"** добавляем новую логику:

                 Триггер: Простая логика - когда компонент формы **Checkbox** (из пункта б) равен **true**.

                 Действия:  Тип - Свойство, Свойство компонента: Content, В появившемся поле **Content** вводим наши стили внутри тэгов *<style></style>* не забывая про  указание класса из пункта **(а)**, чтобы случайно не поменять вид других частей системы. Например:

                 .. code-block::

                     <style>
                     .HTML_TO_HIGHLIGHT .text-to-select {
                     color: red;
                     font-weight: bold;
                     }
                     </style>

   Во вложении форма с примером настройки:

   :download:`json с данными формы <../files/html-highlight-example.json>`

   .. grid:: 2
      :gutter: 2

      .. grid-item::

         .. image:: _static/form_examples/highlight_01.png
            :width: 500
            :align: left

      .. grid-item::

         .. image:: _static/form_examples/highlight_02.png
            :width: 500
            :align: left

