# Домашнее задание к занятию «8.2. Что такое DevOps. CI/CD» — Имя Фамилия

### Задание 1

1. **Установка Jenkins:**  
   Jenkins развёрнут на виртуальной машине Ubuntu в Yandex Cloud из официального репозитория без использования Docker.  
   ![Дашборд Jenkins](img/jenkins-dashboard.png)

2. **Установка Golang:**  
   Установлен компилятор Go (`go1.22.2 linux/amd64`).  
   ![Версия Go](img/go-version.png)

3. **Fork репозитория:**  
   Выполнен форк учебного репозитория: https://github.com

4. **Настройка и запуск Freestyle Project:**  
   Создана задача `Freestyle`, подключён репозиторий `https://github.com` (ветка `*/main`), выполнены шаги сборки `go test .` и `docker build . -t hello-world:v$BUILD_NUMBER`. Сборка завершилась успешно (`Finished: SUCCESS`).  
   
<img width="1431" height="707" alt="image" src="https://github.com/user-attachments/assets/1e8bfd7f-e71b-49ff-be01-1cc4dcf4b95a" />
