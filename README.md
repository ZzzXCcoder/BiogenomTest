Технологический стек и границы системы
По истории работ в проекте есть веб-приложение для чатов с локальной языковой моделью и отдельные функции перевода и обработки документов. Ниже перечислены технологии и меры, которые явно упоминались в переписке. Это описание по истории чата, а не независимый аудит исходного кода или конфигурации.
Компоненты
Область	Технологии и назначение
Веб-интерфейс	Angular, TypeScript, SCSS. Фронтенд показывает чаты, историю, статусы обработки, загрузку файлов и перевод.
Сервер	C#, ASP.NET Core 6. Сервер предоставляет API и раздаёт собранный фронтенд.
Обмен в реальном времени	SignalR — передача сообщений, статусов обработки и потоковых ответов между сервером и интерфейсом.
HTTP API	API на ASP.NET Core; для просмотра и ручного вызова маршрутов использовался Swagger.
Хранение данных	SQLite через Entity Framework Core. В переписке также упоминался отдельный каталог для вложений.
Языковые модели	Ollama для локального запуска моделей, в том числе обсуждались Qwen3 8B и Qwen2.5-VL. Для другого сценария использовался сервис моделей MLflow.
Потоковая выдача	Ответы модели передавались по мере поступления; для одного из сценариев проверялся поток SSE.
Документы и OCR	Обработка PDF и изображений; для OCR обсуждались Docling, Python, Transformers и SGLang / SG Lang. Часть этого контура в переписке описана как планируемая или пилотная.


Меры безопасности, упомянутые в переписке
- Проверка владельца чата добавлена для операций API и SignalR, чтобы пользователь не мог работать с чужим чатом, зная его идентификатор.
- Исправлялась обработка истории и сообщений, включая передачу контекста модели и потоковых ответов.
- Обсуждались настройки CORS для раздельного размещения фронтенда и бэкенда.
- Для удалённого доступа описывалась настройка HTTPS-сертификата Kestrel и проверка сетевой доступности сервера.
- Для локального сервера упоминалось отключение проблемного провайдера журнала Windows Event Log.
- Для публикации описывался перенос сборки приложения с сохранением appsettings.json, базы данных и вложений отдельно от пакета обновления.
Что безопасникам стоит уточнить
В переписке не подтверждены конкретный механизм аутентификации и управления сессиями, способ хранения паролей и секретов, правила авторизации для всех API-маршрутов, шифрование SQLite и файлов, сроки хранения и удаление загруженных документов, аудит действий, ограничения размера и типов загрузок, а также настройки сетевого доступа к Ollama и MLflow. Эти пункты лучше сверить с актуальной конфигурацией и исходным кодом.

Также для контура OCR нужно отдельно подтвердить, какие именно компоненты реально развёрнуты: Docling, Python, Transformers, SGLang и связанные модели упоминались в обсуждении обработки документов, но не все они обязательно входят в текущую рабочую сборку.
23:40

https://disk.yandex.ru/d/YJvHFjpXLKt9EQ ГАЙДЫ

https://exercism.org/dashboard

https://disk.yandex.ru/d/HqPmnzlqkv6I5g Видосы все необходимое 26.10.2026


https://disk.yandex.ru/d/52HM9vc9ZnQnpQ

https://disk.yandex.ru/d/HqPmnzlqkv6I5g
https://disk.yandex.ru/d/HqPmnzlqkv6I5g

https://disk.yandex.ru/d/HqPmnzlqkv6I5g
https://disk.yandex.ru/d/HqPmnzlqkv6I5g


https://disk.yandex.ru/i/-j0H50Ob5f60Pw

https://disk.yandex.ru/d/N3-LVUwm5Fu0AQ

https://disk.yandex.ru/d/N3-LVUwm5Fu0AQ

https://cloud.mail.ru/public/xMJ2/YfojdU7GD

https://cloud.mail.ru/public/DTkQ/MjE2nqsjG

https://cloud.mail.ru/public/fAcy/wHBydGQvW

https://cloud.mail.ru/public/hZya/V8ogQfAP8

https://cloud.mail.ru/public/hZya/V8ogQfAP8

https://cloud.mail.ru/public/gHHV/DKEsZjrxC

https://cloud.mail.ru/public/fAcy/wHBydGQvW

https://cloud.mail.ru/public/DbbF/yrocpNibT
https://cloud.mail.ru/public/DbbF/yrocpNibT

https://cloud.mail.ru/public/hZya/V8ogQfAP8

https://cloud.mail.ru/public/UTpc/tdk8Uw8my



https://cloud.mail.ru/public/ZNMX/iGUSqEuTH

https://cloud.mail.ru/public/RwT9/A5sJUJexV

https://cloud.mail.ru/public/e5jR/Ctag99ULY

https://cloud.mail.ru/public/JpCw/pGq456xFb

https://disk.yandex.ru/i/-j0H50Ob5f60Pw



https://cloud.mail.ru/public/rty7/fK2FYTLSu


https://cloud.mail.ru/public/rty7/fK2FYTLSu

https://cloud.mail.ru/public/rty7/fK2FYTLSu
https://cloud.mail.ru/public/rty7/fK2FYTLSu


https://disk.yandex.ru/d/K_icAOslIm-RAQ
https://disk.yandex.ru/d/K_icAOslIm-RAQ
https://disk.yandex.ru/d/K_icAOslIm-RAQ


https://disk.yandex.ru/d/XZfeuq1-eXoJdw
https://disk.yandex.ru/d/XZfeuq1-eXoJdw
https://disk.yandex.ru/d/XZfeuq1-eXoJdw

