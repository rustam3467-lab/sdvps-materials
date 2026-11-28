# Домашнее задание к занятию «8.2. Что такое DevOps. CI/CD» — Расулов Рустам

### Задание 1

1. **Установка Jenkins:**
   Jenkins развёрнут на виртуальной машине Ubuntu в Yandex Cloud из официального репозитория без использования Docker.
<details>
<summary>Показать скриншот: Дашборд Jenkins</summary>

![Дашборд Jenkins](/img/jenkins-dashboard.PNG)

</details>
   

2. **Установка Golang:**
   Установлен компилятор Go (`go1.22.2 linux/amd64`).
<details>
<summary>Показать скриншот: Версия Go</summary>

![Версия Go](/img/go-version.PNG)

</details>
  

3. **Fork репозитория:**
   Выполнен форк учебного репозитория: https://github.com

4. **Настройка и запуск Freestyle Project:**
   Создана задача `Freestyle`, подключён репозиторий `https://github.com` (ветка `*/main`), выполнены шаги сборки `go test .` и `docker build . -t hello-world:v$BUILD_NUMBER`. Сборка завершилась успешно (`Finished: SUCCESS`).
   
<details>
<summary>Показать скриншот: Успешная сборка Freestyle</summary>

![Успешная сборка Freestyle](img/freestyle-success.PNG)

</details>



---

### Задание 2

1. **Создание проекта Pipeline и описание сборки в виде кода (Declarative Pipeline):**
   Создан проект `Pipeline`, конфигурация сборки переписана в декларативный конвейер (`Git`, `Test`, `Build`).
<details>
<summary>Показать скриншот: Настройки Pipeline</summary>

![Настройки Pipeline](img/pipeline-config.png)

</details>
   

2. **Результат выполнения сборки:**
   Сборка `#2` успешно прошла все этапы (`go test .` и `docker build .`) со статусом `Finished: SUCCESS`.
   
<details>
<summary>Показать скриншот: Успешная сборка Pipeline</summary>

![Успешная сборка Pipeline](img/pipeline-success.png)

</details>
---

   ### Задание 3

1. **Установка Sonatype Nexus и создание `raw (hosted)` репозитория:**
   На виртуальную машину установлен Nexus, создан репозиторий `netology-raw` с типом `raw (hosted)`.
  
<details>
<summary>Показать скриншот: Репозиторий Nexus</summary>

![Репозиторий Nexus](img/nexus-repo.png)

</details>

2. **Изменение Pipeline для сборки бинарного файла Go и загрузки в Nexus:**
   В конвейер добавлена компиляция бинарного файла (`CGO_ENABLED=0 GOOS=linux go build -a -installsuffix nocgo -o app .`) и его отправка в репозиторий `netology-raw` с помощью `curl`.
   
<details>
<summary>Показать скриншот: Настройки Pipeline для Nexus</summary>

![Настройки Pipeline для Nexus](img/pipeline-nexus-config.png)

</details>

3. **Результат выполнения сборки и проверка артефакта в Nexus:**
   Сборка `#3` завершилась успешно (`Finished: SUCCESS`, код ответа `201 Created`), бинарный файл `app-v3` загружен в репозиторий `netology-raw`.
   
  
<details>
<summary>Показать скриншот: Успешная сборка с загрузкой в Nexus</summary>

![Успешная сборка с загрузкой в Nexus](img/pipeline-nexus-success.png)

</details>
<details>
<summary>Показать скриншот: Файл app-v3 в Nexus</summary>

![Файл app-v3 в Nexus](img/nexus-artifact.png)

</details>
   ---

### Задание 4*

1. **Настройка версионирования с помощью переменной `BUILD_NUMBER`:**
   Для сохранения истории релизов в имя загружаемого артефакта добавлена встроенная переменная Jenkins `$BUILD_NUMBER` (`app-v$BUILD_NUMBER`).
   
<details>
<summary>Показать скриншот: Настройки версионирования в Pipeline</summary>

![Настройки версионирования в Pipeline](img/pipeline-nexus-config.png)

</details>

2. **Результат выполнения повторной сборки и история релизов в Nexus:**
   После повторного запуска конвейера сборка `#5` завершилась успешно (`Finished: SUCCESS`), а в репозитории `netology-raw` сохранена история релизов (`app-v3` и `app-v5`).
  
  

<details>
<summary>Показать скриншот: Сборка app-v5</summary>

![Сборка app-v5](img/pipeline-v5-success.png)

</details>
<details>
<summary>Показать скриншот: История релизов в Nexus</summary>

![История релизов в Nexus](img/nexus-releases.png)

</details>
