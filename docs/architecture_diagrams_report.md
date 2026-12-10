# Лабораторна робота № 2. C4 Model та UML

Варіант: 3, Smart Campus  
Студент:Смирний Ілля Вітальйович
Група:3ПР1
Репозиторій і тег lr2:https://github.com/ilyaSmirniy/Lab1IDs/tree/lr2

## 1. C4 Model

### System Context
Порталом користуються студенти, викладачі та деканат. Зовнішні системи: провайдер облікових записів і поштовий сервіс.

![1_context](diagrams/img/1_context.png)

Код: [1_context.puml](diagrams/1_context.puml)

### Container
Вебзастосунок викликає Backend через HTTPS/JSON. Вхід виконується через Keycloak. Перевірка тестів іде асинхронно через RabbitMQ (AMQP).

![2_container](diagrams/img/2_container.png)

Код: [2_container.puml](diagrams/2_container.puml)

## 2. Статична структура

### Component
Компоненти модуля заяв. Коло означає наданий інтерфейс, півколо — потрібний.

![3_component](diagrams/img/3_component.png)

Код: [3_component.puml](diagrams/3_component.puml)

### Class
Group і Student пов'язані агрегацією (студент існує без групи в моделі як окремий об'єкт). Test і Question — композиція (питання не існує без тесту).

![4_class](diagrams/img/4_class.png)

Код: [4_class.puml](diagrams/4_class.puml)

## 3. Поведінка

### Sequence: подання заяви
loop — виправлення помилок, opt — необов'язковий файл, alt — успіх або помилка.

![5_sequence_application](diagrams/img/5_sequence_application.png)

Код: [5_sequence_application.puml](diagrams/5_sequence_application.puml)

### Sequence: проходження тесту
Бали рахуються асинхронно після завершення спроби.

![6_sequence_test](diagrams/img/6_sequence_test.png)

Код: [6_sequence_test.puml](diagrams/6_sequence_test.puml)

### State Machine: заява
![7_state](diagrams/img/7_state.png)

Код: [7_state.puml](diagrams/7_state.puml)
