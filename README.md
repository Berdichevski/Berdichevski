# Berdichevski

**Python Backend · QA**

Пишу приложения и сервисы на Python. Занимаюсь ручным и автоматизированным тестированием.

## Проекты

### SeatLock

Разработал сервис бронирования билетов на FastAPI и PostgreSQL. Покупатель выбирает место в зале и получает электронный билет после тестовой оплаты.

[Репозиторий](https://github.com/Berdichevski/SeatLock) · [Как устроен сервис](https://github.com/Berdichevski/SeatLock/blob/main/docs/ARCHITECTURE.md)

### DormServices

Сервис для заявок из общежитий. Жители сообщают о бытовых проблемах, диспетчеры назначают исполнителей, а история действий сохраняется в заявке.

[Репозиторий](https://github.com/Berdichevski/DormServices) · [Примеры запросов к API](https://github.com/Berdichevski/DormServices/blob/master/docs/api-examples.http)

### Контроль автоцистерн

Приложение на Python распознаёт автоцистерны в видеопотоке, показывает события на веб-панели и отправляет уведомления в Telegram. Тесты проверяют детектор, обработку видео и отправку уведомлений.

[Репозиторий](https://github.com/Berdichevski/kontrol-avtocistern) · [Тесты](https://github.com/Berdichevski/kontrol-avtocistern/tree/main/tests)

## Тестирование

В SeatLock проверяю, что после оплаты приходит билет, после возврата место снова можно купить, а повтор запроса не создаёт ещё один заказ. Есть отдельный тест на PostgreSQL: из 20 одновременных попыток занять одно место успешна только одна.

[Сценарии и команды запуска](https://github.com/Berdichevski/SeatLock/blob/main/docs/TESTING.md) · [Тесты API](https://github.com/Berdichevski/SeatLock/blob/main/tests/api/test_booking_flow.py) · [Тест бронирования](https://github.com/Berdichevski/SeatLock/blob/main/tests/integration/test_concurrent_booking.py)

### Практика Naumen

В 2026 году прошёл курс Naumen «Контроль качества ПО». В Postman собрал коллекции для проверки REST API Яндекс Диска. В Apache JMeter настроил нагрузочный сценарий на 10 виртуальных пользователей и проверил цепочку создания, поиска и редактирования пользователя.

[QA-портфолио курса Naumen](https://github.com/Berdichevski/naumen-qa-portfolio)
