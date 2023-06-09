## Что такое Tabula Python?

Tabula в Python – это базовая оболочка tabula-java, которая позволяет пользователям извлекать таблицу и преобразовывать файл PDF непосредственно в фреймы данных или JSON. Пользователь также может извлекать таблицы из PDF и преобразовывать их в файлы формата TSV, CSV или JSON, так же есть возможность отдельно извлекать более одной таблицы.

Табула – это инструмент, основанный на приложении с графическим интерфейсом пользователя(GUI); однако tabula-java – это инструмент, основанный на пользовательском интерфейсе командной строки(CUI). tabula-java предоставляет привязки для Ruby, R и NodeJS, но не для Python. Таким образом, разработчики представили концепцию tabula-py, которая обеспечивает привязку Python.

## Реализация на Python

**Установка библиотеки**

Поскольку tabula-py – это библиотека Python с открытым исходным кодом, мы будем использовать установщик pip для установки библиотеки.

    $ pip install tabula-py 

## Чтение файла PDF

Библиотека tabula-py позволяет пользователям читать PDF-файл с помощью функции, известной как read_pdf().

Синтаксис:

    obj = tabula.read_pdf(filename, args[]) 

Параметры:

filename: Параметр filename – это имя файла pdf, данные которого мы хотели бы прочитать.

    # importing the library 
    import tabula 
    # address of the file 
    myfile = 'marksheet_table.pdf' 
    # using the read_pdf() function 
    mytable = tabula.read_pdf(myfile, pages = 1) 
    # printing the table 
    print(mytable[0]) 

Объяснение:

В приведенном выше примере мы импортировали необходимую библиотеку и определили переменную, в которой хранится адрес файла данных pdf. Затем мы использовали функцию read_pdf(), чтобы прочитать данные из PDF и распечатать.

Примечание. pages в функции read_pdf() для чтения данных с указанных страниц.

## Обработка нескольких таблиц на одной странице файла PDF

Мы можем обрабатывать более одной таблицы в одной и той же, используя дополнительный параметр, известный как multiple_tables. Параметр multiple_tables принимает логическое значение, для которого функция read_pdf() считывает несколько таблиц как независимые таблицы, если истинно, или считывает несколько таблиц как одну таблицу, если ложь.


    # importing the library 
    import tabula 
    # address of the file 
    myfile = 'marksheet_table.pdf' 
    # using the read_pdf() function 
    mytable = tabula.read_pdf(myfile, pages = 2, multiple_tables = True) 
    # printing the table 
    print(mytable[0]) 
    print(mytable[1]) 

## Преобразование файла PDF напрямую в файл CSV

Мы можем преобразовать файл PDF, содержащий табличные данные, непосредственно в файл CSV с помощью метода convert_into() в библиотеке таблиц.

Синтаксис:
tabula.convert_into("filename.pdf", "newfilename.csv", args[]) 

Давайте рассмотрим следующий пример, иллюстрирующий преобразование файла PDF в файл CSV.

Пример:
    
    # importing the library 
    import tabula 
    # address of the file 
    myfile = 'marksheettable.pdf' 
    # using the read_pdf() function 
    tabula.convert_into(myfile, "marksheet.csv") 
    print("The PDF file has been converted successfully.")

**Более подробную информацию вы найдете перейдя по ссылке**
[Tabula в Python – извлечение табличных данных из PDF ](https://pythonpip.ru/osnovy/tabula-v-python-izvlechenie-tablichnyh-dannyh-iz-pdf)
