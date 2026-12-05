# Maven-проект для UI-PRJ-02

Небольшой самостоятельный проект для проверки пользовательского пути TeamCity:
подключение Git, обнаружение Maven step, первая успешная сборка, просмотр JUnit-результатов
и скачивание артефакта.

## Локальный запуск

Требуются JDK 17 или новее и Maven 3.9.x.

```bash
mvn -B clean package -Dmaven.test.failure.ignore=false
```

## Контракт результатов

| Результат | Ожидание |
| --- | --- |
| Maven step | Обнаруживается по корневому `pom.xml` |
| Suite | `demo.CalculatorTest` |
| Тесты | `addsPositiveNumbers`, `addsNegativeNumbers` |
| Количество | Всего 2; успешных 2; ошибок, падений и пропусков 0 |
| Артефакт на агенте | `target/fixture.jar` |
| Файл внутри JAR | `fixture-info.txt` |

Содержимое `fixture-info.txt` в UTF-8, с переводом строки LF после каждой строки:

```text
fixture=teamcity-ui-prj-02
version=1
```

## Настройки сборки TeamCity

После выбора автоматически обнаруженного Maven step установить через интерфейс:

- POM location: `pom.xml`.
- Goals: `clean package`.
- Additional Maven command line parameters: `-Dmaven.test.failure.ignore=false`.
- Artifact paths в General Settings: `target/fixture.jar`.

При запуске Run ожидается SUCCESS. Во вкладке Tests должны быть оба теста,
а во вкладке Artifacts — скачиваемый `fixture.jar` с указанным файлом внутри.

Проект не обращается к TeamCity и не запускает основной набор API- или UI-автотестов.
Изменение состава тестов или содержимого артефакта требует обновления ожиданий UI-PRJ-02.
