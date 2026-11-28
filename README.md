# Домашнее задание к занятию «8.2. Что такое DevOps. CI/CD» — Расулов Рустам

### Задание 1

1. **Установка Jenkins:**
   Jenkins развёрнут на виртуальной машине Ubuntu в Yandex Cloud из официального репозитория без использования Docker.
   ![Дашборд Jenkins](/img/jenkins-dashboard.png)

2. **Установка Golang:**
   Установлен компилятор Go (`go1.22.2 linux/amd64`).
   ![Версия Go](/img/go-version.png)

3. **Fork репозитория:**
   Выполнен форк учебного репозитория: https://github.com

4. **Настройка и запуск Freestyle Project:**
   Создана задача `Freestyle`, подключён репозиторий `https://github.com` (ветка `*/main`), выполнены шаги сборки `go test .` и `docker build . -t hello-world:v$BUILD_NUMBER`. Сборка завершилась успешно (`Finished: SUCCESS`).
   ![Успешная сборка Freestyle](../img/freestyle-success.png)

### Задание 2

1. **Создание проекта Pipeline и описание сборки в виде кода (Declarative Pipeline):**
   Создан проект `Pipeline`, конфигурация сборки переписана в декларативный конвейер (`Git`, `Test`, `Build`).
   ![Настройки Pipeline](img/pipeline-config.png)

2. **Результат выполнения сборки:**
   Сборка `#2` успешно прошла все этапы (`go test .` и `docker build .`) со статусом `Finished: SUCCESS`.
   ![Успешная сборка Pipeline](img/pipeline-success.png)