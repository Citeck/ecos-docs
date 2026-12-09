.. _checkbox_component:

Checkbox
========

Компонент **Checkbox** позволяет пользователю выбрать логическое значение (да/нет, ``true``/``false``). Настройка **Доступны три состояния (Three states)** (``hasThreeStates``) включает третье состояние — ``null`` (значение не задано).

`См. описание Checkbox на Form.io <https://help.form.io/userguide/forms/form-components#check-box>`_

:ref:`См. общее описание компонента Checkbox<Checkbox>`

.. contents::
   :depth: 3
   :local:

Три состояния
--------------

На вкладке **Вид (Display)** включите **Доступны три состояния (Three states)** (``hasThreeStates``). При нажатиях значения переключаются по циклу ``null → true → false → null``:

* ``null`` — значение не задано, флажок пустой;
* ``true`` — флажок с отметкой;
* ``false`` — флажок с крестиком.

При включённом режиме в редакторе блокируются поля **Значение по умолчанию (Default Value)** и **Пользовательские значения по умолчанию (Custom Default Value)**. При этом компонент продолжает учитывать значения по умолчанию, заданные в схеме формы. Базовая схема содержит ``defaultValue: false``, поэтому включение **Доступны три состояния (Three states)** само по себе не гарантирует начальное значение ``null``.

В режиме просмотра читаемое поле отображается как «Да» для ``true`` и «Нет» для ``false`` и ``null``. Отдельная надпись для ``null`` не выводится; в данных это значение сохраняет отличие от ``false``.

Видимость компонента: customConditional и Logic
------------------------------------------------

Checkbox поддерживает два независимых механизма управления видимостью:

* **customConditional** — JavaScript-выражение в разделе **Расширенные условия отображения (Advanced Display Conditions) → JavaScript** на вкладке **Отображение (Conditional)**. Переменной ``show`` присваивается ``true`` или ``false``, определяющее, должен ли компонент отображаться.
* **Логика (Logic)** — правила на вкладке **Логика (Logic)**, которые могут программно устанавливать свойство ``component.hidden``.

В обычном режиме формы запреты этих механизмов применяются совместно:

* компонент скрыт, если ``customConditional`` вернул ``false`` **или** Logic установила ``hidden = true``.
* при отсутствии запрещающих условий компонент доступен для показа с учётом общих настроек видимости формы.

Итоговое отображение зависит также от видимости родительских компонентов и компоновки формы. Специальная обработка Checkbox применяется вне редактора форм при непустом списке Logic; её ограничения и поведение в Columns с настройкой **Автоматическая настройка столбцов (Auto adjust columns)** (``autoAdjust``) описаны ниже.

Пример customConditional
~~~~~~~~~~~~~~~~~~~~~~~~~~

Скрыть Checkbox, пока поле ``status`` не равно ``"active"``:

.. code-block:: javascript

   show = data.status === 'active';

Пример совместного использования
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Пусть на форме есть поля ``role`` и ``department``. Требуется разрешить показ Checkbox для роли ``manager``, дополнительно скрывая его при ``department === 'restricted'``.

1. На вкладке **Отображение (Conditional)** в разделе **Расширенные условия отображения (Advanced Display Conditions) → JavaScript** задайте **customConditional**:

   .. code-block:: javascript

      show = data.role === 'manager';

2. На вкладке **Логика (Logic)** нажмите **Добавить логику (Add Logic)** и добавьте правило, выбрав **Триггер (Trigger) → JavaScript**:

   .. code-block:: javascript

      result = data.department === 'restricted';

   В действии типа **Свойство (Property)** выберите свойство **Скрытое поле (Hidden)** (``hidden``) и установите значение ``true``.

3. Для обратного изменения нажмите **Добавить логику (Add Logic)** и добавьте правило с JavaScript-триггером ``result = data.department !== 'restricted';`` и действием **Свойство (Property) → Скрытое поле (Hidden)** со значением ``false``.

Сохраните каждое правило кнопкой **Сохранить логику (Save Logic)**.

В этом примере ``customConditional`` запрещает показ, когда ``data.role !== 'manager'``, а Logic — когда ``data.department === 'restricted'``. Установка ``hidden = false`` снимает запрет Logic; условие ``customConditional`` и ограничения родительской компоновки продолжают действовать.

Особенности реализации (для разработчиков)
-------------------------------------------

Checkbox в Citeck переопределяет метод ``updateVisible`` базового класса formiojs и вызывает функцию ``applyCheckboxVisibility``. Она не изменяет DOM в режиме редактора форм (``options.builder``) и при пустом списке ``component.logic``.

В остальных случаях вычисляется признак необходимости скрытия:

.. code-block:: javascript

   const shouldBeHidden = !!component.hidden || _visible === false;

где:

* ``component.hidden`` — свойство, которое в том числе может задаваться Logic-правилами;
* ``_visible`` — результат обработки условий видимости, включая ``customConditional`` и ``conditional``.

Строгая проверка ``=== false`` для ``_visible`` важна: она предотвращает ложное скрытие компонента,
пока formiojs ещё не инициализировал это поле. Само значение ``undefined`` не запрещает показ.

Логика работы ``updateVisible``
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. list-table::
   :widths: 20 20 20 40
   :header-rows: 1
   :class: tight-table

   * - ``component.hidden``
     - ``_visible``
     - ``shouldBeHidden``
     - Примечание
   * - ``false``
     - ``true``
     - ``false``
     - Нормальное состояние
   * - ``false``
     - ``false``
     - ``true``
     - customConditional запретил показ
   * - ``true``
     - ``true``
     - ``true``
     - Logic скрыла компонент
   * - ``true``
     - ``false``
     - ``true``
     - Оба механизма скрывают
   * - ``false``
     - ``undefined``
     - ``false``
     - formiojs ещё не инициализировал _visible

DOM обновляется только при наличии ``element`` и отличии ``shouldBeHidden`` от текущего состояния атрибута ``hidden``:

* Если ``shouldBeHidden === true``, устанавливаются атрибут ``hidden``, ``visibility: hidden`` и ``position: absolute``. Эта ветка применяется и внутри Columns.
* Если ``shouldBeHidden === false`` и компонент находится в Columns с ``autoAdjust``, устанавливаются ``visibility: hidden`` и ``position: relative``. Эта ветка не снимает атрибут ``hidden``.
* В остальных случаях показа атрибут ``hidden`` снимается, устанавливаются ``visibility: visible`` и ``position: relative``.

Таким образом, таблица описывает вычисляемый признак скрытия, а не гарантирует итоговую видимость элемента во всех режимах компоновки.

Тестирование логики видимости
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Функция ``applyCheckboxVisibility`` вынесена как именованный экспорт из ``Checkbox.js``,
что позволяет тестировать её без рендеринга полного компонента:

.. code-block:: javascript

   import { applyCheckboxVisibility } from '.../Checkbox';

   const ctx = {
     options: { builder: false },
     component: { hidden: false, logic: [{}] },
     _visible: false,
     element: document.createElement('div')
   };
   applyCheckboxVisibility(ctx);
   // ctx.element.hidden === true

.. seealso::

   * :ref:`Компоненты формы — общее описание<form_components>`
   * :ref:`Columns<columns_component>` — контейнер с настройкой **Автоматическая настройка столбцов (Auto adjust columns)**
   * :ref:`Настройки компонентов<manual_override>` — **Пользовательские значения по умолчанию (Custom Default Value)** (``customDefaultValue``), **Разрешить ручное переопределение вычисляемого значения (Allow Manual Override)** и другие настройки
