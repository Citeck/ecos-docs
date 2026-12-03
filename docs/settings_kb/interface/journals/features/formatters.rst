.. _formatters:

Форматтеры
===========

.. contents:: Содержание
   :depth: 3

Форматтеры (formatters) определяют способ отображения значений атрибутов в ячейках колонок журнала. Каждый тип форматтера задаёт собственный внешний вид и поведение ячейки — от простого текста до цветных индикаторов, ссылок, дат и скриптовых вычислений. Форматтер задаётся в конфигурации колонки журнала в поле ``formatter``.

.. note::

   В форматтерах могут использоваться :ref:`вычисляемые атрибуты <computed_attributes>`.

   Форматтер меняет отображение ячейки, а не значение в записи или серверные правила поиска и сортировки. Множественные значения форматируются поэлементно. Если исходное значение ``null`` или ``undefined``, общий сервис не вызывает форматтер и показывает пустую ячейку.

Настройки
---------

В административном рабочем пространстве откройте **Журналы (Journals)**, найдите журнал и выберите **Редактировать (Edit)**. На вкладке **Основные (Main)** нажмите **Дополнительно (Additional)** у нужной колонки. Расположение журнала в меню зависит от конфигурации рабочего пространства.

.. grid:: 2
   :gutter: 2

   .. grid-item::

      .. image:: _static/formatter/formatter_1.png
         :width: 500
         :align: left

   .. grid-item::

      .. image:: _static/formatter/formatter_2.png
         :width: 500
         :align: left

В панели **Форматтер колонки (Column Formatter)** выберите **Тип форматтера (Formatter type)**. Для большинства типов параметры задаются в таблице **Конфигурация (Configuration)** как **Ключ (Key)** и **Значение (Value)**. У ``script`` и ``colored`` есть отдельные панели **Конфигурация скрипта (Script Configuration)** и **Конфигурация цветового форматтера (Colored Formatter Configuration)**.

.. grid:: 2
   :gutter: 2

   .. grid-item::

      .. image:: _static/formatter/formatter_3.png
         :width: 500
         :align: center

   .. grid-item::

      .. image:: _static/formatter/formatter_4.png
         :width: 500
         :align: center


Типы
---------

AssocFormatter / Ассоциация
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Тип: ``assoc``

Конфигурация:

.. list-table::
   :widths: 5 40
   :header-rows: 1

   * - Ключ
     - Значение
   * - **sourceId**
     - Идентификатор источника Records для построения ссылки на связанную запись
   * - openInBackground
     - Открыть во вкладке Citeck в фоне, не переключаясь на неё
   * - openNewBrowserTab
     - Открыть в новой вкладке браузера

``sourceId`` заменяет источник в ссылке, сохраняя локальную часть идентификатора после ``@``. Если значение уже является полной ссылкой на нужную запись, параметр не требуется.

ActionFormatter / Действие
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Тип: ``action``

Конфигурация:

.. list-table::
   :widths: 5 40
   :header-rows: 1

   * - Ключ
     - Значение
   * - **type**
     - Тип исполнителя действия; используется, если не задан ``actionId``
   * - actionId
     - Идентификатор или ссылка конкретной конфигурации действия, загружаемой для записи

Предполагается в строке журнала наличие **id** или **recordRef** — ref записи, необходимый для выполнения действия.

**Пример:**

По клику на информацию в поле **(1)** в соседней вкладке Citeck открывать дашборд с данными документа **(2)**:

.. image:: _static/formatter/action_formatter_example_1.png
   :width: 600
   :align: center


Настройка форматтера:

.. image:: _static/formatter/action_formatter_example.png
   :width: 300
   :align: center

где:

- ``actionId`` — ``uiserv/action@view-dashboard`` (краткий Id ``view-dashboard`` также используется в конфигурациях).
- ``type: view`` нужен только при отсутствии ``actionId``; если оба параметра заданы, используется действие по ``actionId``.

BooleanFormatter / Логическое выражение
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Тип: ``bool``

Конфигурация:

Простой форматтер, который отдаёт «Да» или «Нет» в ячейке.

.. _ColoredFormatter:

ColoredFormatter / Цвет
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Тип: ``colored``

Универсальный форматтер для отображения значений с цветовой индикацией.

Функции
""""""""

- Поддержка как предопределённых цветов (через классы CSS), так и пользовательских цветов HEX.
- Использование идентификатора для сопоставления цветов и локализованного значения для отображения.
- Возможность отображения цветного индикатора в качестве указателя или фона.
- Если в ``showPointer`` установлено значение **false**, цвет фона отображается в виде закруглённого овала.

.. image:: _static/formatter/color_formatter_0.png
   :width: 500
   :align: center

Параметры конфигурации
""""""""""""""""""""""""

.. list-table::
   :widths: 5 5 5 10
   :header-rows: 1
   :align: center
   :class: tight-table

   * - Параметр
     - Тип
     - По умолчанию
     - Описание
   * - **colors**
     - Object
     - {}
     - Карта значение → { backgroundColor (цвет фона), color (цвет текста) }. Имеет приоритет над ``color`` для соответствующего значения.
   * - **color**
     - Object
     - {}
     - Карта значение → цвет фона. Поддерживается для совместимости.

   * - **showPointer**
     - Boolean
     - false
     - Показывать ли цветной указатель. Если **false**, показывает овальный фон со скруглением.
   * - **defaultColor**
     - String
     - ``'#FFFFFF'``
     - Запасной цвет фона. Используйте HEX или одно из поддерживаемых имён, перечисленных ниже.
   * - **fn**
     - String/Function
     -
     - Скрипт или функция для определения цвета фона. Доступны ``Records``, ``cell``, ``row``, ``index``, ``rowIndex``.

Непустой результат ``fn`` задаёт фон с наивысшим приоритетом. Если его нет, используется объект ``colors[value]``: цвет фона из ``backgroundColor`` (или ``defaultColor``) и цвет текста из ``color``. При отсутствии объекта используется ``color[value]``, затем ``defaultColor``. При срабатывании ``fn`` цвет текста из ``colors`` не применяется.

Предопределённые цвета
***********************

Форматтер поддерживает следующие предопределённые цвета фона:

- green;
- yellow;
- pink;
- red;
- blue;
- currentColor.

Для пользовательского фона используйте HEX из трёх или шести цифр (например, ``#F00`` или ``#FF0000``). Произвольные имена цветов CSS не входят в перечень предопределённых цветов форматтера.

Имена ``green``, ``yellow``, ``pink``, ``red`` и ``blue`` преобразуются в цвета палитры Citeck, а не в одноимённые стандартные цвета браузера. Цвет текста ``colors[value].color`` задаётся CSS-цветом; поддерживаемые имена палитры также преобразуются в HEX.

Визуальное отображение
***********************

При ``showPointer: true`` — перед текстом отображается небольшой цветной кружок
При ``showPointer: false`` — текст отображается с овальным цветным фоном со скруглением


Использование
""""""""""""""""

.. image:: _static/formatter/color_formatter_2.png
   :width: 800
   :align: center

|


.. grid:: 3
   :gutter: 2

   .. grid-item::

      .. image:: _static/formatter/color_formatter_3.png
         :width: 500
         :align: left

   .. grid-item::

      .. image:: _static/formatter/color_formatter_4.png
         :width: 500
         :align: left

   .. grid-item::

      .. image:: _static/formatter/color_formatter_5.png
         :width: 500
         :align: left

**Базовое использование с предопределёнными цветами**

.. code-block:: yaml

  - id: priority
    name:
      ru: Приоритет
      en: Priority
    type: TEXT
    editor:
      type: select
    formatter:
      type: colored
      config:
        color:
          low: green
          medium: yellow
          high: pink
          urgent: red

**Использование с цветами HEX**

.. code-block:: yaml

  - id: priority
    name:
      ru: Приоритет
      en: Priority
    type: TEXT
    editor:
      type: select
    formatter:
      type: colored
      config:
        color:
          low: '#00FF00'
          medium: '#FFFF00'
          high: '#FF69B4'
          urgent: '#FF0000'

**Использование с цветным индикатором**

.. code-block:: yaml

  - id: priority
    name:
      ru: Приоритет
      en: Priority
    type: TEXT
    editor:
      type: select
    formatter:
      type: colored
      config:
        color:
          low: green
          medium: yellow
          high: pink
          urgent: red
        showPointer: true

**Использование с цветом по умолчанию**

.. code-block:: yaml

  - id: priority
    name:
      ru: Приоритет
      en: Priority
    type: TEXT
    editor:
      type: select
    formatter:
      type: colored
      config:
        color:
          low: green
        defaultColor: '#CCCCCC'

**Использование с именованным цветом по умолчанию**

.. code-block:: yaml

  - id: priority
    name:
      ru: Приоритет
      en: Priority
    type: TEXT
    editor:
      type: select
    formatter:
      type: colored
      config:
        color:
          low: green
        defaultColor: 'red'

**Форматирование цвета на основе скрипта**

.. code-block:: yaml

  - id: priority
    name:
      ru: Приоритет
      en: Priority
    type: TEXT
    editor:
      type: select
    formatter:
      type: colored
      config:
        fn: 'if (cell.value === "urgent") return "#DA1E28";'
        defaultColor: '#FFFFFF'

**Использование пользовательского цвета фона и текста**

Чтобы задать одновременно цвет фона и цвет текста (шрифта) для каждого значения, используйте ключ ``colors``. Каждое значение сопоставляется с объектом, содержащим ``backgroundColor`` и ``color``. Эти настройки имеют
приоритет над устаревшей картой ``color`` для того же значения (устаревший ``color`` сохраняется как запасной вариант для значений, отсутствующих в ``colors``).

.. code-block:: yaml

  - id: priority
    name:
      ru: Приоритет
      en: Priority
    type: TEXT
    editor:
      type: select
    formatter:
      type: colored
      config:
        colors:
          low: { backgroundColor: '#24A148', color: '#FFFFFF' }
          medium: { backgroundColor: '#F1C21B', color: '#000000' }
          high: { backgroundColor: '#DA1E28', color: '#FFFFFF' }


ComponentFormatter / Компонент
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Тип: ``component``

Обязательный параметр ``config.Component`` — React-компонент, которому передаётся ``row``. Форматтер предназначен для программной конфигурации: React-компонент нельзя передать обычной строкой в JSON/YAML или таблице ключей и значений.

DateFormatter / Дата
~~~~~~~~~~~~~~~~~~~~~~

Тип: ``date``

Конфигурация:

.. list-table::
   :widths: 5 40
   :header-rows: 1

   * - Ключ
     - Значение
   * - format
     - Временной формат (по умолчанию ``'DD.MM.YYYY'``)

Формат задаётся токенами Moment.js. Дата обрабатывается в контексте часового пояса браузера; отдельного параметра часового пояса у этого форматтера нет.

DateTimeFormatter / Дата и время
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Тип: ``datetime``

Конфигурация:

.. list-table::
   :widths: 5 40
   :header-rows: 1
   :class: tight-table

   * - Ключ
     - Значение
   * - format
     - Временной формат (по умолчанию ``'DD.MM.YYYY HH:mm'``)
   * - relative
     - При ``true`` показывает относительное время, например «несколько минут назад», вместо строки ``format``. Используйте логическое значение, а не строку ``"false"``.
   * - unformattedValueType
     - При значении ``unformatted-time`` строка времени вида ``HHmmss`` преобразуется во время текущей даты перед форматированием.

DefaultFormatter / По умолчанию
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Тип: ``default``

Конфигурация:

Булевы значения отображаются как локализованные «Да» или «Нет». Для объекта используется ``disp``, для остальных значений — само значение. Распознанный URL отображается ссылкой. В текущей реализации числовой ``0`` скрывается из-за проверки значения на ложность.

.. _DurationFormatter:

DurationFormatter / Продолжительность
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Тип: ``duration``

Числовое значение ячейки задаёт продолжительность в миллисекундах.

Конфигурация:

.. list-table::
   :widths: 5 40
   :header-rows: 1

   * - Ключ
     - Описание
   * - **showSeconds**
     - | При применении в журнале отображается запись в формате ``1d 2h 30m 2s``.
       | Возможные значения: ``true`` / ``false``.
       | По умолчанию секунды отображаются — ``showSeconds = true``.
   * - **maxAsHours**
     - | При применении в журнале продолжительность будет трансформироваться в часы, то есть ``2d 3h 30m`` = ``51h 30m``.
       | Возможные значения: ``true`` / ``false``.
       | По умолчанию ``false``.
   * - **hoursPerDay**
     - Положительное число часов в рабочем дне для расчёта продолжительности в днях. Используется при ``maxAsHours: false``. Без параметра применяется обычный расчёт суток.

Пример:

.. code-block:: yaml

  formatter:
    type: duration
    config:
      maxAsHours: true

Длительность ``0`` отображается как ``0s`` или ``0m`` при выключенных секундах. Отрицательное значение выводится со знаком минус; параметры не выполняют расчёт рабочих календарей.

FileNameFormatter / Имя файла
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Тип: ``filename``

Конфигурация:

Всегда отдаёт ссылку на документ вида:

.. code-block:: html

  <a href="${URL.DASHBOARD}?recordRef=${row.id}" target="_blank" rel="noopener noreferrer">
    <icon />
    { НАЗВАНИЕ ЯЧЕЙКИ}
  </a>

HtmlFormatter / HTML
~~~~~~~~~~~~~~~~~~~~~~

Тип: ``html``

Конфигурация:

.. list-table::
   :widths: 5 40
   :header-rows: 1

   * - Ключ
     - Значение
   * - html
     - Обязательная непустая строка с HTML-кодом. Форматтер вставляет её как разметку, без экранирования HTML.

.. _LinkFormatter:

LinkFormatter / Ссылка
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Тип: ``link``

Форматтер отображает значение ячейки как ссылку. Адрес задаётся строкой ``config.url``; без неё используется URL из ячейки, если он распознан как ссылка, либо адрес карточки записи. При программном создании конфигурации можно задать функцию ``config.getUrl(row)``, результат которой имеет приоритет.

Варианты конфигурации открытия ссылки по форматтеру
""""""""""""""""""""""""""""""""""""""""""""""""""""""

Параметры навигации передаются внутри ``config.target`` — объекта либо строки JSON с объектом. Без ``target`` отображается обычная ссылка с ``target="_blank"``. При передаче объекта вызывается сервис навигации Citeck; по умолчанию включён ``openNewTab``. Доступные параметры:

.. code-block:: none

  updateUrl {boolean}
  openNewTab {boolean}
  openNewBrowserTab {boolean}
  reopenBrowserTab {boolean}
  closeActiveTab {boolean}
  openInBackground {boolean}
  pushHistory {boolean}
  replaceHistory {boolean} - default true, if updateUrl is true
  rerenderPage {boolean} - needed to replace link in the router and start rerendering page


Ссылка по шаблону с использованием переменных
"""""""""""""""""""""""""""""""""""""""""""""
Добавлена возможность строить ссылки по шаблону с использованием переменных (атрибутов записи/полей журнала). Шаблон адреса ссылки задаётся в параметрах форматтера для столбца в конфигурации журнала (**Форматтер для колонки**).

Пример шаблона ссылки:

.. code-block:: yaml

  formatter:
    type: link
    config:
      url: "https://example.com/path?var1=${columnId1}&var2=${columnId2}"
      target:
        openNewBrowserTab: true

Здесь ``columnId1`` и ``columnId2`` — атрибуты записи, подставляемые общим механизмом конфигурации журнала. Значения для параметров URL должны иметь подходящее URL-кодирование; сама подстановка его не выполняет.

В качестве текста ссылки используется значение ячейки. Для пустого значения текст необходимо задать отдельно, например другим форматтером.

Во время ввода значения таблица показывает редактор вместо форматтера. Само разрешение редактирования колонки не скрывает ссылку в режиме просмотра.

**Например:**

Выберите **Ссылка (Link)**. Для построения URL с кодированием значений можно использовать вычисляемый атрибут типа ``script``:

.. code-block:: yaml

   formatter:
     type: link
     config:
       url: '${$computed.url}'
       target:
         openNewBrowserTab: true
   computed:
     - id: url
       type: script
       config:
         vars:
           recordRef: '${?id}'
           name: '${?disp}'
         fn: |
           return 'https://example.com/document?recordRef=' +
             encodeURIComponent(vars.recordRef || '') +
             '&name=' + encodeURIComponent(vars.name || '');

В таблице **Конфигурация (Configuration)** форматтера задайте ключ ``url`` со значением ``${$computed.url}``. Для открытия в новой вкладке браузера добавьте ключ ``target`` со значением ``{"openNewBrowserTab":true}``:

.. image:: _static/formatter/link_formatter_1.png
   :width: 500
   :align: center

В панели **Вычисляемые значения (Calculated values)** задайте ``id: url``, ``type: script`` и конфигурацию ``vars`` и ``fn`` из примера выше:

.. image:: _static/formatter/link_formatter_2.png
   :width: 500
   :align: center

Адрес ``example.com`` замените адресом вашего приложения; имена query-параметров определяет принимающая страница.

В журнале выглядит следующим образом:

.. image:: _static/formatter/link_formatter_3.png
   :width: 500
   :align: center

По клику на наименование будет открываться ссылка.


.. _NumberFormatter:

NumberFormatter / Число
~~~~~~~~~~~~~~~~~~~~~~~~~

Тип: ``number``

Конфигурация:

.. list-table::
   :widths: 5 40
   :header-rows: 1

   * - Ключ
     - Описание
   * - **mask**
     - маска, где ``{value}`` — само число
   * - **locales**
     - | Какую локаль использовать для форматирования.
       | От неё зависит, как будут разделяться тысячи и дробные числа (точкой, запятой или пробелом). По умолчанию — текущая локаль.
   * - **maximumFractionDigits**
     - Максимальное число знаков после запятой, по умолчанию 16
   * - **decimalSeparator**
     - как отделяются дробные числа. По умолчанию зависит от локали
   * - **thousandSeparator**
     - как разделяются тысячи. По умолчанию зависит от локали.


Пример:

.. code-block:: yaml

  mask: '{value} руб.'
  locales: ru
  maximumFractionDigits: 16
  decimalSeparator: '.'
  thousandSeparator: ','

``maximumFractionDigits`` задаёт максимум знаков, а не обязательное число: завершающие нули удаляются. Например, при значении ``2`` число ``100.2`` не дополняется до ``100.20``.

Например:

.. list-table::
   :widths: 5 40
   :header-rows: 1

   * - Ключ
     - Описание
   * - **mask**
     - {value} руб
   * - **maximumFractionDigits**
     - 2
   * - **decimalSeparator**
     - .
   * - **thousandSeparator**
     - _

.. image:: _static/formatter/number_formatter_1.png
   :width: 700
   :align: center


ScriptFormatter / Скрипт
~~~~~~~~~~~~~~~~~~~~~~~~~~

Тип: ``script``

Конфигурация:

.. list-table::
   :widths: 5 40
   :header-rows: 1

   * - Ключ
     - Значение
   * - **fn**
     - | Тип: ``String`` или функция
       | Тело функции. В любом месте скрипта можно использовать ``return``.
       | В теле функции доступны следующие параметры:
       | **_** — библиотека Lodash (https://lodash.com/docs/)
       | **Records** — API работы с записями.
       | **t** — вспомогательная функция локализации. Принимает ключ и возвращает локализованное значение, либо сам ключ, если перевод отсутствует.
       | **vars** — переменные из конфигурации.
       | **cell** — значение текущей ячейки.
       | **row** — вся строка.
       | **index** — индекс значения в ячейке (для множественных значений).
       | **rowIndex** — индекс строки.
       | **column** автоматически в скрипт не передаётся.
       |
       | Функция может возвращать значения разных типов:
       | Булево — заменяется на локализованное значение по ключу ``boolean.yes`` для ``true`` и ``boolean.no`` для ``false``;
       | Число или Строка — результат отображается в ячейке;
       | Объект — воспринимается как конфигурация для следующего форматтера в формате ``{"type":"...", "config": {...}}``.
       |          Непустое ``cell`` используется как значение ячейки для следующего форматтера.
       |          В текущей реализации ``0``, ``false``, пустая строка и отсутствие ``cell`` оставляют исходное значение.
       | Возвращаемый Promise ожидается перед форматированием результата.
   * - **vars**
     - | Тип: ``Object``
       | Дополнительные переменные, которые могут понадобиться при выполнении скрипта.
       | Внутри скрипта к ним можно обращаться через ``vars.yourVariable``, где ``yourVariable`` — это имя ключа в объекте ``vars``.
       | Это полезно, например, когда нужно динамически подгрузить дополнительные данные через функционал форматтеров,
       | заменяющий все вхождения вида ``${...}`` на соответствующие значения атрибутов.
       | Например, если указать ``vars: { currency: "${currencyAssoc.code!'unknown'}" }``, то в скрипте через ``vars.currency``
       | можно получить код валюты из ассоциации ``currencyAssoc``.

При пустом результате скрипта общий сервис может показать исходное строковое значение ячейки. Поэтому ``return ''`` не всегда скрывает строку. Ошибки форматирования выводятся в консоль браузера, а ячейка обычно показывает локализованную отметку ошибки.

Пример использования:

.. code-block:: yaml

  formatter:
    type: script
    config:
      vars:
        processingStatus: '${processingStatus}'
      fn: 'return t(vars.processingStatus);'

Если есть необходимость вызвать другой форматтер, например **HtmlFormatter**:

.. code-block:: yaml

  formatter:
    type: script
    config:
      fn: |
        const cellNum = _.parseInt(cell) || 0;
        let link = "";
        if (cellNum > 100000) {
          link = "https://duckduckgo.com/";
        } else if (cellNum > 1000) {
          link = "https://www.yahoo.com/";
        } else {
          link = "https://www.google.com/";
        }
        return {
          "type": "html",
          "config": {
            "html": "<a href='" + link + "' target='_blank' rel='noopener noreferrer'>" + link + "</a>"
          }
        };

WorkflowPriorityFormatter / Приоритет рабочего процесса
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Типы: ``workflowPriority`` и ``workflowPriorityV2``.

Оба форматтера отображают приоритет с цветным индикатором и локализованным названием:

- ``1`` — высокий (``priority.high``);
- ``2`` — средний (``priority.medium``);
- ``3`` — низкий (``priority.low``).

Для остальных значений отображается исходное значение ячейки. Типы различаются оформлением индикатора и используют разные CSS-классы. Дополнительная конфигурация не требуется.
