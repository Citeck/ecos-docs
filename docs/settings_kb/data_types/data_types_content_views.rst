.. _datatypes_content:

Конфигурация контента и Представления
=======================================

Вкладки **Конфигурация контента / Content config** и **Представления / Views** содержат две группы настроек типа данных:

- **Конфигурация контента** — определяет, в каком атрибуте хранится основной файл объекта и где сохраняется контент.
- **Представления** — задаёт доступные режимы отображения объектов типа в журнале (список, плитки, библиотека документов).

Конфигурация контента
----------------------

Работа с контентом в Citeck осуществляется с использованием атрибутов типа **Содержимое / Content** (``CONTENT`` в YAML).

Атрибут _content
~~~~~~~~~~~~~~~~~

Атрибут ``_content`` служит для доступа к основному контенту записи без необходимости узнавать в каком именно атрибуте
хранится контент. По умолчанию атрибут с контентом — ``content``, но этот путь можно переопределить во вкладке **Конфигурация контента / Content config**.

При загрузке нового контента в свойство ``_content`` имя содержимого записывается в свойство **name** сущности (если оно определено в атрибутах).

Контент в свойстве ``_content`` всегда имеет имя, которое совпадает с именем сущности (оно переопределяет имя самого контента).

Настройка типа
~~~~~~~~~~~~~~~

.. image:: _static/tab_content.png
      :width: 600
      :align: center

.. list-table::
      :widths: 10 30 30
      :header-rows: 1
      :align: center
      :class: tight-table

      * - п/п
        - Наименование
        - Описание
      * - 1
        - **Атрибут с основным контентом / Attribute with main content** (``contentConfig.path``)
        - | атрибут, в котором находится контент, который доступен через свойство ``_content``.
          | Может быть сложным с указанием свойства из связанной сущности. Например - **linkedRecord.content**.
          | Если поле пустое, путь наследуется от родительского типа. При отсутствии переопределений используется **content**.

      * - 2
        - **Хранилище / Storage** (``contentConfig.storageRef``)
        - | хранилище, где будет сохраняться контент.
          | Локальное хранилище в БД имеет ссылку ``emodel/content-storage@LOCAL``. Оно задано в поставляемой конфигурации приложения **default-content-storage**, которую можно изменить.
          | Ссылка ``emodel/content-storage@DEFAULT`` обозначает хранилище по умолчанию. Если собственная ссылка на хранилище не задана, настройки наследуются от родителя.
          | Подробно о :ref:`смене типа хранилища<type_content_storage>`.
      * - 3
        - **Атрибут с контентом для предпросмотра / Attribute with content for Preview** (``contentConfig.previewPath``)
        - | атрибут, в котором находится контент, который будет использоваться для предпросмотра документа.
          | Если значение пустое и в текущем типе явно задан собственный основной путь, используется этот путь.
          | Иначе используется непустой путь предпросмотра родителя, затем — разрешённый основной путь.

Java
~~~~~

.. _EcosContentApi:

Для работы с контентом в Java используйте интерфейс ``EcosContentApi`` из пакета ``ru.citeck.ecos.webapp.api.content``. Для Java предусмотрены методы ``writeContentJ`` и ``readContentJ``, позволяющие передавать лямбды без возвращаемого Kotlin-значения ``Unit`` и обрабатывать проверяемые исключения.

В примерах ``contentApi`` и ``recordsService`` — экземпляры соответствующих сервисов. Источник ``emodel/test`` приведён как пример: замените его источником вашего типа с атрибутом ``content`` типа ``CONTENT``. Массив ``pdfBytes`` должен содержать данные PDF.

Загрузка:

.. code-block:: java

  EntityRef tempFile = contentApi.uploadTempFile()
      .withName("example.pdf")
      .withMimeType("application/pdf")
      .writeContentJ(writer -> writer.writeBytes(pdfBytes));

  ObjectData attributeForMutation = ObjectData.create()
      .set("content", tempFile);

  // Создание
  EntityRef newFileWithContent = recordsService.create("emodel/test", attributeForMutation);
  // Обновление
  recordsService.mutate(newFileWithContent, attributeForMutation);

Чтение:

.. code-block:: java

  EntityRef ref = EntityRef.valueOf("emodel/test@localId");
  EcosContentData contentData = contentApi.getContent(ref, "content");
  if (contentData == null) {
      throw new RuntimeException("Content is null");
  }
  // Потоковая запись файла без загрузки всего содержимого в память
  java.nio.file.Path target = java.nio.file.Paths.get("downloaded.pdf");
  contentData.readContentJ(input -> {
      java.nio.file.Files.copy(
          input, target, java.nio.file.StandardCopyOption.REPLACE_EXISTING
      );
  });

Входной поток закрывается API после завершения обработчика. Для небольшого содержимого доступен ``contentData.readContentAsBytes()``; этот метод загружает весь файл в память. Чтобы прочитать основной контент независимо от настроенного пути, используйте ``contentApi.getContent(ref, "_content")``.

.. _datatypes_views:

Представления
--------------

**Представления** определяют, в каком виде будут отображаться объекты типа данных в журнале. По умолчанию используется табличное представление; дополнительно можно включить режимы список, плитки или библиотека документов.

Настройка отображения данных в журнале:

.. image:: _static/tab_views.png
      :width: 600
      :align: center

Возможные варианты с примерами:

- :ref:`Список<publication>`. Режим можно использовать для представления списка новостей, базы знаний, перечисления товаров или оборудования. Выберите чекбокс:

.. grid:: 2
   :gutter: 2

   .. grid-item::

      .. image:: _static/tab_views_2_1.png
         :width: 500
         :align: left

   .. grid-item::

      .. image:: _static/tab_views_2.png
         :width: 500
         :align: left

- :ref:`Плитки<tiles>`. Режим можно использовать для представления списка новостей, базы знаний, перечисления товаров или оборудования. Выберите чекбокс:

.. grid:: 2
   :gutter: 2

   .. grid-item::

      .. image:: _static/tab_views_3_1.png
         :width: 500
         :align: left

   .. grid-item::

      .. image:: _static/tab_views_3.png
         :width: 500
         :align: left

- :ref:`Библиотека документов<document_library>`. Выберите чекбокс:

.. grid:: 2
   :gutter: 2

   .. grid-item::

      .. image:: _static/tab_views_4_1.png
         :width: 500
         :align: left

   .. grid-item::

      .. image:: _static/tab_views_4.png
         :width: 500
         :align: left


Список, плитки
~~~~~~~~~~~~~~~

Сначала включите **Включить режим отображения в виде списка / Enable list view mode**. В появившихся настройках можно дополнительно включить **Включить режим отображения контента в виде плиток / Enable the mode of displaying content in the form of tiles** и выбрать:

- **Атрибут с заголовком для элемента списка / Attribute with title for list element** (``titleAtt``);
- **Атрибут с текстом для элемента списка / Attribute with text for list element** (``textAtt``);
- **Атрибут с изображением для превью / Attribute with preview image** (``previewAtt``, по умолчанию ``listview:preview``).

Для заголовка и текста предлагаются атрибуты TEXT и MLTEXT, для изображения — CONTENT.

.. image:: _static/tab_views_1.png
      :width: 600
      :align: center


Система добавляет в тип данных аспект **listview**.

Настройки попадают в поле ``config`` этого аспекта (можно проверить в JSON): ``titleAtt``, ``textAtt``, ``previewAtt`` и ``isTilesContent``. Аспект управляется через вкладку **Представления / Views** и не показывается в списке пользовательских аспектов на вкладке **Аспекты / Aspects**.

На вкладке **Представления / Views** также есть настройка **Имеет категорию / Has category**, которая подключает аспект ``has-category``.


Библиотека документов
~~~~~~~~~~~~~~~~~~~~~~

Включение флага **Включить режим отображения в виде DocLib / Enable DocLib mode** открывает поле **Тип для папок (по умолчанию "directory") / Directory type ("directory" by default)**. В текущей форме подпись содержит ``directory``, однако реализация ``docLibInfo`` при пустом значении использует тип ``emodel/type@doclib-directory``.

Собственный тип папок позволяет настроить права, действия и другие параметры через тип данных. Для предсказуемой работы рекомендуется наследовать его от ``doclib-directory``. Выбранная ссылка сохраняется в ``config.dirTypeRef`` аспекта ``doclib``.

Система добавляет в тип данных аспект **doclib**. Он управляется через вкладку **Представления / Views** и не показывается в списке пользовательских аспектов на вкладке **Аспекты / Aspects**.

Пошаговая настройка, параметры аспекта и пример YAML приведены в разделе :ref:`Подключение аспекта doclib <doclib_aspect>`.
