# Changelog

## Agent-facing changes

### 1.0.48 — 2026-12-18

- Каналы: новый тул `edit_channel_post` — меняет или убирает кнопки уже опубликованного поста (Telegram; пост — по ссылке t.me или channel_message_id, кнопки — step_id или clear_buttons); повтор тех же кнопок отвечает unchanged; отказы CHANNEL_POST_NOT_OURS и CHANNEL_POST_NOT_FOUND. `get_public_channels` и `set_public_channel` возвращают can_post — может ли бот публиковать в канале; без права публикации `post_channel_step` отвечает CHANNEL_BOT_LACKS_RIGHT.
- Воронки: цель шага channel_joined — человек подписался на канал бизнеса; закрывает прогон статусом completed, подписанный заранее засчитывается при входе на шаг. Новый тул `stop_chain_run` останавливает живые прогоны человека — по одной воронке (chain_id) или все сразу; человеку ничего не приходит, новые входы не блокируются.
- Онбординг: после завершения онбординга, пока аванс пробного периода ждёт оплаты, открыты `onboarding_prepare_first_payment`, `onboarding_execute_first_payment` и `onboarding_confirm_payment_webhook`; остальные тулы онбординга отвечают ONBOARDING_JOURNEY_ALREADY_COMPLETED. Аванс закрепляет только реальная оплата через подключённую платёжную систему — не Stars и не криптовалюта; поле purchase_zone из подготовки первой оплаты убрано.

### 1.0.47 — 2026-12-08

- Платежи: новый постоянный тул `probe_payment_provider` — проверка сохранённого провайдера в любой момент, и после онбординга. Prodamus отвечает честно: «linked» — ключ подошёл, «rejected» — магазин отказал в подписи (скопируйте Секретный ключ заново), «unknown» — про ключ ничего не узнали. `get_payment_config` показывает test_mode и shop_domain (без секретов). `mark_paid` проводит и онлайн-заказ, уведомление провайдера о котором не дошло: ссылки снимаются, заказ переходит на ручную оплату, settlement_note становится заметкой заказа. `issue_provider_credential_link` отдаёт две ссылки — url (Telegram без входа) и browser_url.

### 1.0.46 — 2026-12-07

- Воронки: шаг-предложение — шаг с целью и кнопкой-диплинком на товар — получил два ребра: goal_next_step_id (куда идёт прогон, когда покупатель выполнил целевое действие) и unpaid_next_step_id (ветка напоминания по таймеру, если заказ с мгновенной оплатой создан и не оплачен). `update_chain_step` принимает оба (`null` снимает), `debug_chain_run` показывает их в блоке timer; ребро, нарушающее правила, отказывает CHAIN_STEP_OUTCOME_EDGE_INVALID. Новый рецепт «шаг-предложение» — в справке навыка references/auto-funnel.md и в плейбуках каталога сценариев; встроенное AI-напоминание о неоплаченном заказе есть только с AI-менеджером, на Starter владелец получает этот рецепт.

### 1.0.45 — 2026-12-06

- Возвраты: возврат идёт по платежу заказа, а не только по заказу. `prepare_refund` принимает необязательный payment_id (номер платежа); без него полный возврат берёт самый новый платёж заказа — включая продление подписки — и отвечает «возвращать нечего», если этот платёж уже возвращён (более старый платёж — только по явному payment_id). Ответы `prepare_refund` и `execute_refund` несут payment_id выбранного платежа. Возврат платежа подписки отменяет и завершает подписку.

### 1.0.44 — 2026-12-05

- Продажи: новая справка навыка — references/sell-to-one-buyer.md. «Продать конкретному человеку» по умолчанию — персональное предложение `prepare_preselection_card` → `execute_preselection_card`: покупатель открывает карточку, один раз вводит контакт в оформлении мини-аппа и платит. Ручная продажа `execute_manual_sale` — только для сделки, уже согласованной или оплаченной вне платформы; платная ручная продажа покупателю без email и телефона отвечает FAILED_PRECONDITION с полем buyer_contact и рецептом — отправить персональное предложение. Платную воронку проверяют предложением на свой тестовый аккаунт.
- Заказы: `create_order` принимает расчёт `quote_order`, выданный на конкретного покупателя (user_id), — раньше такой расчёт отклонялся INVALID_PRICING_QUOTE.

### 1.0.43 — 2026-12-02

- Каналы: публикация в MAX принимает шаг с текстом; шаг с GIF, стикером или видеосообщением («кружком») отклоняется отказом CHANNEL_STEP_UNSUPPORTED.
- Каналы: бот владельца приветствует нового участника публичного канала или закрытого чата шагом воронки, который видит только он (только Telegram), и публикует подготовленный шаг в канал как обычный пост (Telegram и MAX). Новые инструменты: `get_private_access_channel`, `set_private_access_channel`, `remove_private_access_channel` (закрытый доступ теперь привязывается через агента), `set_channel_welcome` и `post_channel_step`; `get_public_channels`, `set_public_channel` и `remove_public_channel` отдают в каждом канале блок welcome (step_id, ready, reason). Права — флаг «доступ к настройкам». Отказы несут рецепты: CHANNEL_ACCESS_NOT_BOUND, CHANNEL_STEP_NOT_FOUND, CHANNEL_STEP_UNSUPPORTED, CHANNEL_NOT_SUPPORTED, CHANNEL_BOT_LACKS_RIGHT, CHANNEL_CHAT_RESERVED (чат уже занят супергруппой операторов или вторым чатом доступа). `post_channel_step` принимает необязательный request_key: повтор с тем же ключом не публикует пост второй раз. Новая справка навыка — references/channels-welcome-and-post.md; новый сценарий в каталоге — приветствие нового участника канала кнопкой мини-приложения.

### 1.0.42 — 2026-11-30

- Подключение бота: сразу после токена платформа сама включает нужные настройки бота — вход в группы, выключенный Group Privacy (у бота, созданного вручную в @BotFather), общение бота с ботами (Bot-to-Bot). Владельцу в @BotFather остаётся главное мини-приложение (и необязательный Direct Link). `BOT_SETTINGS_INCOMPLETE` от `register_existing_bot` и `resume_bot_connection` теперь означает, что платформа не смогла включить настройку из details.missing автоматически или что главное мини-приложение не задано; прежний ручной путь в @BotFather остаётся запасным, повтор `resume_bot_connection` включает настройки заново.
- Инфраструктура: блокировка `BOT_TO_BOT_DISABLED` наступает только после одной автоматической попытки платформы включить Bot-to-Bot; дальше — проверка в @BotFather и `resume_infrastructure`.

### 1.0.41 — 2026-11-18

- Интеграции v1, CRM: новый инструмент `list_crm_pipelines` читает из подключённой CRM (bitrix24, amocrm) воронки и их стадии по идентификаторам самой CRM — значения для pipeline_id, default_stage_id и paid_stage_id в `configure_integration`. amoCRM подключается долгоживущим токеном: `configure_integration` принимает `{type: amocrm, subdomain, access_token}`; `list_integrations` и `delete_integration` работают и с amocrm. Отказ CRM при подключении — `CRM_CONNECTION_FAILED`, ничего не сохранено.
- Форма сайта: `site_form_declare` принимает order_mode (none, auto, manual) — заказ по заявке с товаром формы; без catalog_id отказывает `FORM_ORDER_MODE_NEEDS_CATALOG`, с итогом оформления (checkout) — `FORM_ORDER_MODE_CONFLICTS_CHECKOUT`.
- Платежи: GetCourse — одиннадцатый платёжный провайдер в `get_payment_config` и `configure_payment_credentials`; провайдер, ещё не открытый платформой для бизнеса, отказывает `PAYMENT_PROVIDER_NOT_AVAILABLE`. Каталог: идентификатор предложения GetCourse (`external_refs.getcourse`) читает `get_catalog_item` и меняет `update_catalog_item`.
- Каналы: `connect_channel` работает и для подключённого бизнеса, неудачный статус несёт одну причину (credentials_invalid, registration_failed, reconciliation_required, channel_not_available); новый `disconnect_channel` (REST `POST /api/v1/tools/onboarding/channel/disconnect`) отключает канал MAX или VK, повтор безопасен.

### 1.0.40 — 2026-11-17

- Платежи: Точка Банк (tochka) — десятый платёжный провайдер в `get_payment_config` и `configure_payment_credentials` и в рецептах ошибок.

### 1.0.39 — 2026-11-15

- Сайт: уточнены независимые ограничения опубликованных HTML-страниц по тарифу и технический предел 10 000 файлов бандла на любом тарифе. Ресурсы, приватные фрагменты, скрытые и автоматические страницы не занимают лимит страниц; лишние страницы сохраняются с `published:false`. Лимиты считаются отдельно для каждого хоста.

### 1.0.38 — 2026-11-14

- Мини-приложение: помощник страниц получил открытие ссылки мессенджера (openLink) и атрибут ссылки data-tgf-open-link — канал, чат или бот открываются внутри Telegram (ссылка t.me) и MAX (ссылка max.ru), вне мини-приложения ссылка остаётся обычной. SDK мессенджера для этого вызывать не нужно; описание — в `site_widgets_list`.

### 1.0.37 — 2026-11-14

- Каталог: `get_catalog` и `get_catalog_item` возвращают признак товара «создавать заказ по нажатию» (is_create_order_on_click) — создаёт ли нажатие на товар заказ сразу. Меняет признак `update_catalog_item`.

### 1.0.36 — 2026-11-13

- Воронки, шаг-продолжение: `update_chain_step` принимает нулевой таймаут (timeout_minutes 0) вместе с целью таймаута — следующий шаг уходит сразу после доставки этого, ответом на него. Так собирается «баннер с подписью до 1024 знаков и длинный текст следом». На шаге с нулевым таймаутом нет кнопок и условия таймаута, подряд не больше трёх таких шагов; нарушение отказывает `CHAIN_INSTANT_STEP_INVALID`.
- Закрытые блоки сайта: скрипт блоков получил проверку подписки на канал (checkChannel) для страницы со своей кнопкой «проверить подписку»; описание — в `site_widgets_list`.

### 1.0.35 — 2026-11-13

- Форма сайта с бесплатным товаром: `site_form_declare` с итогом оформления (funnel_outcome checkout) и бесплатным товаром каталога создаёт заказ сразу при отправке формы; платный товар, как раньше, открывает оформление в чате бота. Ответы формы и её скрытые поля попадают в комментарий оператора к заказу, покупатель их не видит. Стадию нового заказа задаёт признак товара «создавать заказ по нажатию» (is_create_order_on_click) — его ставит `update_catalog_item`.
- Рассылки: ответ `prepare_broadcast_launch` несёт подсказку следующего шага (поле execute_with) — готовый вызов `execute_broadcast_launch`; устаревшая подготовка отказывает `BROADCAST_LAUNCH_SNAPSHOT_STALE`, подготовьте запуск заново.
- Сайт на бесплатном уровне: `site_fetch_file` и `site_list_pages` доступны без оплаченного тарифа.
- Запись и календарь: если календарная интеграция платформы не настроена, инструменты календаря отказывают `INTEGRATION_NOT_CONFIGURED`, а не `INVALID_INPUT` — повтор с другими аргументами не поможет.
- Корзина: строка корзины с вариантом товара несёт подпись варианта (variant_label); замена строки без примечания сохраняет прежнее примечание.

### 1.0.34 — 2026-11-07

- События с одобрением: `create_event` и `update_event` принимают поле одобрения заявок (requires_approval). Заявка несёт выбранные билеты; `approve_event_registration` создаёт заказ с кнопкой оплаты и держит места на срок брони события, `reject_event_registration` отказывает покупателю. Зал и места — `put_hall_layout`, `hold_event_seats`.
- Оплата заказа: `set_order_payment_type` переключает онлайн и ручную оплату; ручная при включённой онлайн-оплате без отправленной карты отказывает `FAILED_PRECONDITION`. `unmark_paid` снимает отметку оплаты.
- Публичный канал бизнеса: `get_public_channels`, `set_public_channel` и `remove_public_channel`; канал задаётся числовым id или именем через @, бот бизнеса должен быть администратором канала. Правило доступа сайта проверяет подписку на этот канал.
- Корзина держит одну запись: вторая запись отказывает `ONE_VISIT_PER_ORDER`, занятое время — `VISIT_SLOT_UNAVAILABLE`. Строку, которую больше нельзя купить, корзина показывает заметкой `LINE_UNAVAILABLE`: её можно только удалить.
- Подключение платёжного провайдера: после `issue_provider_credential_link` покажите владельцу ссылку и текст `say_to_user` одним сообщением — в нём шаги в кабинете провайдера и адрес нашего вебхука, поле `webhook_setup`: способ доставки, адрес, метод, события, обязательные и необязательные шаги. Те же шаги возвращают `configure_payment_credentials` и проверка провайдера; передавайте их как есть.

### 1.0.33 — 2026-11-01

- Онбординг без тарифного этапа: настройка завершается выбором приложения ИИ — сохраните его через `onboarding_save_ai_preferences({app, questions_revision})`; ответы об устройстве, платной подписке и предложение тарифа больше не спрашиваются. Инструменты onboarding_defer_tariff и onboarding_send_tariff_checkout_card сняты: карточку оплаты выбранного тарифа владельцу отправляет `send_tariff_checkout_card`, например когда кончился пробный период. Прямую ссылку мини-приложения бота проверяет `check_direct_app`.
- Имя подключения в ИИ-клиентах — «TelegaFirst CRM» (`telegafirst-crm` в командах и конфигах); в руководствах подключения имя обновлено.
- Сайт: подвал каждой страницы ссылается на `/terms`, `/privacy` и `/legal`; юридических страниц в комплекте сайта нет — их строит платформа по реквизитам бизнеса.

### 1.0.32 — 2026-10-30

- Сообщения клиентам: send_card, send_entity_card, manage_message и MCP-инструмент send_notification сняты. Новое сообщение клиенту, в том числе карточку сущности (поле entity_card элемента пакета), отправляйте через `prepare_reply_batch` и `execute_reply_batch`, а правку или удаление уже отправленного сообщения — через `prepare_message_changes` и `execute_message_changes`. Результат каждого сообщения несёт статус доставки: delivered значит доставлено, queued и unknown не повторяйте. Новые отказы: `ENTITY_CARD_NOT_FOUND`, `ENTITY_CARD_NOT_OPENED`, `ENTITY_CARD_UNAVAILABLE`, `MESSAGE_NOT_FOUND`, `MESSAGE_CHANGE_FAILED`, `MESSAGE_CHANGE_INVALID`, `MESSAGE_CHANGE_UNCONFIRMED`, `DIALOGS_SWITCHED_OFF`.

### 1.0.31 — 2026-10-25

- Ответы инструментов описаны схемой: у каждого инструмента, кроме `execute_admin_read` и `execute_admin_write`, есть `outputSchema`, и `structuredContent` ей соответствует. Если ответ записи или денежной операции разошёлся со схемой, операция всё равно выполнена: результат приходит текстом без `structuredContent` — не повторяйте вызов. `search_admin_tools` и `load_domain` тоже отдают ответ по схеме.
- Состав заказа: товары с разными партнёрскими ставками нельзя объединить в одном заказе — создание заказа, котировка, корзина и добавление позиции отказывают `MIXED_PARTNER_RATES`; оформите такой товар отдельным заказом. Разные валюты отказывают `MIXED_CURRENCY`, товары без общего платёжного провайдера — `NO_COMMON_PAYMENT_PROVIDER`, неполный адрес доставки — `INVALID_DELIVERY_ADDRESS`. Удаление позиции и смена количества у уже собранного заказа работают как раньше.
- Идентификаторы в ответах: поля tool_id и preparation_id подготовки — непрозрачные строки, передавайте их как есть.

### 1.0.30 — 2026-10-25

- Закрытые разделы сайта: `site_gate_set`, `site_gate_list`, `site_gate_remove` и `site_gate_tree` задают, показывают и снимают правила доступа к папке сайта (пароль, подписка на канал, товар или сохранённый сегмент). Пароль раздела заводится через `site_password_set`, смотрится через `site_password_list`, снимается через `site_password_remove`, а `site_password_reveal` показывает владельцу значение одного пароля. REST: PUT, GET и DELETE на /api/v1/tools/site/access-rules и /api/v1/tools/site/passwords. Файл tgf-gate.json доступ больше не задаёт: публикация с ним отказывает `SITE_GATE_FILE_RETIRED`. Новые отказы несут рецепт в hint: SITE_ACCESS_RULE_INVALID, SITE_ACCESS_CATALOG_NOT_FOUND, SITE_ACCESS_CHANNEL_NOT_CONNECTED, SITE_ACCESS_SAVED_SEGMENT_NOT_FOUND, SITE_ACCESS_SEGMENT_INVALID, SITE_ACCESS_RULE_LIMIT, SITE_PASSWORD_NOT_FOUND, SITE_PASSWORD_IN_USE, SITE_PASSWORD_TOO_SHORT, SITE_PASSWORD_LIMIT, SITE_ACCESS_LOGIN_PATH_GATED и SITE_ACCESS_LOGIN_PATH_WITHOUT_PASSWORD. Рецепт «раздел за паролем» лежит в навыке сайта: пароль в самой странице не проверяют.
- Ссылки страниц: ответ `site_publish` отдаёт ссылки каждой опубликованной страницы, а `site_list_pages` — любой страницы позже: ссылку для браузера без входа, универсальную ссылку-выбор мессенджера и ссылку мини-приложения по каждому подключённому мессенджеру. Отдайте владельцу все ссылки с пояснением, что для чего; руками их не собирайте.
- Страницы-практикумы в мини-приложении: `site_widgets_list` перечисляет платформенные скрипты для страниц; в навыке сайта два рецепта — кнопка «Дальше» с прогрессом в браузере и форма с одним скрытым полем с шагом воронки. Свой код кладите в файл комплекта, не в страницу.
- Деньги и удаления: `prepare_admin_action` готовит операцию и показывает её сводку, `execute_admin_write` исполняет удаление или денежную операцию только по подготовке, которую клиент подтвердил. Отказы несут рецепт: PREPARATION_REQUIRED, PREPARED_SECRETS_REQUIRED, PREPARED_ARGUMENTS_CHANGED, PREPARED_TOOL_MISMATCH, PREPARED_SCENARIO_MISMATCH и TOOL_NOT_FOUND (с ближайшими именами инструментов). Подготовка, у которой истёк срок, отказывает `PREPARED_SCENARIO_UNAVAILABLE`.
- Рассылки и обращения: по умолчанию пишите каждому свой текст через `prepare_reply_batch` и `execute_reply_batch`, а `create_broadcast` берите только для одного одинакового сообщения сегменту; `sample_segment_audience` отдаёт получателей с ответом на согласие на рекламу. Пакет принимает пустое поле reply_to_message_id, и тогда сообщение уходит новым, а не ответом. Отчёт об ошибке подаётся только на технический сбой и несёт цель, инструмент, шаги, код и текст ошибки, trace id и время.
- Публикация поста в топик, чей исход Telegram не подтвердил, не повторяется и отказывает `CONTENT_PUBLICATION_UNCONFIRMED`; цель реферальной награды, которой нет или которая выключена, отказывает `REFERRAL_GOAL_TARGET_UNAVAILABLE`.

### 1.0.29 — 2026-10-23

- Единое правило адресации на всех внешних поверхностях (Hub REST, MCP, вебхуки, WS/SSE): все ключи — в snake_case (created_at, is_active, manifest_digest, upload_id). Объект тенанта адресуется своим номером в поле `id` или `<entity>_id` — это тот же номер, что владелец видит в CRM и в боте («Заказ #1042»); прежние seq_id, seqNum и seq_num во входах больше не принимаются, MCP отвечает на них ошибкой. Пути REST — `{id}` и `{order_id}` вместо `{seqNum}`/`{seq_id}`. Ссылки шага в подсказках ошибок — `$ref:'s1.id'`. Правило целиком — `identifiers-and-pagination.md`.
- Согласие на cookie на сайте: платформа сама показывает баннер согласия и не запускает счётчики и пиксели, пока посетитель не согласится. `site_publish` предупреждает `KNOWN_TRACKER_GATED`, когда нашёл и отложил известный счётчик, а счётчик, который отложить нельзя, отказывает публикацию с `SITE_TRACKER_NOT_GATEABLE`. Свой баннер кладите в `_fragments/consent-banner.html`: без скриптов и без ссылок `javascript:` (`SITE_CONSENT_BANNER_HAS_SCRIPT`), с кнопками решения и ссылкой на политику (`SITE_CONSENT_BANNER_INCOMPLETE`).

### 1.0.28 — 2026-10-23

- Подключение Gemini Apps (Custom MCP): добавьте приложение в веб-Gemini по каноническому MCP URL, подтвердите согласие в Telegram и вернитесь на страницу подключения; то же подключение работает в мобильном Gemini через `@`. Карточка согласия показывает `oauth-redirect.googleusercontent.com` с пометкой «не проверено» — это ожидаемо. Девять стартовых действий — рабочая поверхность, остальное доступно через meta-инструменты; установка пакета навыков в Gemini Apps не подтверждена.
- Поиск каталога: пустой ответ поиска по каталогу значит лишь, что публично в каталоге ничего не нашлось; товар, на который покупатель пришёл по ссылке, может быть скрыт из каталога и при этом существовать — не говорите, что его нет.

### 1.0.27 — 2026-10-21

- Кнопки в ответах и сообщениях: в send_card, `prepare_reply_batch`, manage_message (оба сняты в плане 431: их заменили `execute_reply_batch` и `execute_message_changes`) и рассылках кнопка принимает стиль (`primary`, `success` или `danger`), значок из кастомного эмодзи и адрес мини-приложения — такая кнопка открывает мини-приложение; цвет и значок задавайте только когда они несут смысл.
- Вход ИИ-агента: после подтверждения в Telegram вернитесь на страницу подключения и не закрывайте её — она возвращает владельца в ИИ и завершает вход. Ответ 401 от MCP теперь несёт рецепт в `hint`: если ИИ пишет «подключено», но инструментов нет, вход не завершён — удалите подключение в ИИ и подключите заново.
- Смена бота: `disconnect_bot` (только владелец) снимает бота с бизнеса, пока не привязана ни одна операторская группа; затем подключите другого через `init_managed_bot` или `register_existing_bot`. Сайт, адрес и пробный период сохраняются.
- Главное мини-приложение: `get_mini_app_links` отдаёт адрес главной страницы мини-приложения и ссылку запуска по каждому каналу; ссылку руками не собирайте.
- Операторские топики: `read_forum_topic_messages` читает переписку любого операторского топика от новых сообщений к старым с `messageId` для правки и удаления.

### 1.0.26 — 2026-10-18

- Ссылки для публикации: `get_share_links` отдаёт готовые ссылки и QR на товар, событие, запись, форму, страницу, цепочку или кампанию по `{content_type, seq_num}` — универсальную ссылку `landing`, переход в бота по каждому включённому каналу и ссылку мини-приложения у контента со страницей; ссылку руками из slug, кода или номера не собирайте.
- Чтение заказов: `list_orders` и `get_order` (скоуп `pull:orders`; REST `listOrders` принимает фильтр is_paid, любое другое значение отвергается как INVALID_FILTER); отказ `ORDER_ALREADY_PAID` несёт подсказку `hint`.
- Проверка настроек бота: для бота, созданного владельцем в @BotFather, шаг bot_settings теперь требует и выключенный Group Privacy (can_read_all_group_messages); перечень недостающего приходит в `BOT_SETTINGS_INCOMPLETE`, подключение продолжается через `resume_bot_connection`.

### 1.0.25 — 2026-10-16

- Привязка операторских групп идёт по ссылкам `startgroup`: `issue_supergroup_bind_links` выдаёт владельцу по одной одноразовой ссылке на каждую ещё не привязанную роль (Settings, Operations, Open Lines); владелец открывает ссылку в Telegram, выбирает или создаёт форум-супергруппу, бот сам привязывает её к роли и добавляет технический аккаунт. Статус по ролям читается в `get_onboarding_state` (`body.supergroups.roles`); новые отказы `SG_BIND_LINK_INVALID`, `SG_BIND_NOT_OWNER`, `SG_BIND_ROLE_BOUND`, `SG_ALREADY_BOUND`, `SG_NOT_FORUM`, `SG_BIND_BOT_RIGHTS_MISSING`, `SA_ADMIN_NOT_EDITABLE`.
- Удалены тулы обнаружения и подтверждения операторских групп (discover_supergroups и confirm_supergroups, REST discoverSupergroups и confirmSupergroups), шаги онбординга supergroups_admin и supergroups_confirm, отказы DISCOVERY_IN_FLIGHT и DISCOVERY_COOLDOWN; совместимости нет — до посадки клиентов публичный контракт меняется сразу.
- Проверка настроек бота: после подключения бота Hub сверяет его мини-приложение с адресом сайта и отказывает `BOT_SETTINGS_INCOMPLETE` с перечнем недостающего; в онбординге появился шаг bot_settings, а признак mini_app_not_opened убран.
- `list_connections` показывает поле client_declared_name — имя, которым клиент назвался при регистрации (не проверено: клиент может назваться любым именем).

### 1.0.24 — 2026-10-15

- Онлайн-запись: услуга задаёт длительность (режимы fixed, list, range) и лестницу цен, запись принимает добавки и конец диапазона, `booking_search_availability` возвращает длину услуги; новые отказы OUTSIDE_WINDOW и ORDER_BOUND_TO_BOOKING, QUANTITY_LIMIT описывает длину услуги; рецепт — `references/booking-service.md`, включая «размножить ×N» циклом `booking_create_resource`.
- Дожим со страницы сайта: `site_page_nudge_get` / `site_page_nudge_set` / `site_page_nudge_stats` (REST `getSitePageNudge` / `setSitePageNudge` / `getSitePageNudgeStats`) — если посетитель страницы не дошёл до цели, бот пишет ему шагом цепочки или ИИ-текстом; разрешение на сообщения мини-приложение спрашивает один раз за открытие; новые отказы SITE_NUDGE_*.
- Сайт и каталог: на бесплатном уровне страницы выбираются `site_pages_set_visibility` (до 10 страниц и 10 MiB); товар без цены создаётся; условие `when` варианта формы проверяется при записи; отказы несут подсказку `hint`.

### 1.0.23 — 2026-10-14

- Каталог сценариев и блоков: `list_playbooks`, `get_playbook`, `list_blocks`, `get_block` доступны на любом тарифе с MCP; рядом с `tools.json` публикуется `generated/playbooks.json`, навык планирует воронки, события, запись и базу знаний от сценария (`references/plan-from-playbooks.md`), а проактивную автоворонку с таймаутами и окном оффера описывает `references/auto-funnel.md`.
- Помощник оператора: `list_dialogs` (новое имя прежнего list_unanswered, окно `since` не дальше семи дней), `get_user_timeline`, `get_operator_report` и пара `prepare_reply_batch` → `execute_reply_batch` для ответов на одобрение; отказы названы точно (`REPLY_BATCH_USER_WROTE_AFTER_PREPARE`, `REPLY_BATCH_DUPLICATE_RECIPIENT`, `DIALOG_NOT_FOUND`, `REPLY_SEND_FAILED` и др.).
- Профиль бота читается `get_bot_profile` и меняется `update_bot_profile` (имя, короткое описание, «Что умеет этот бот?», фото профиля); картинку стартового экрана меняют только в @BotFather.
- Цепочки: `debug_chain_run` показывает путь прогона, `move_user_in_chain` переводит покупателя на шаг; тяжёлый файл многим покупателям отправляется по `references/heavy-file-broadcast.md`, а готовящийся файл отвечает `MEDIA_PREPARING` / `MEDIA_UNAVAILABLE`.

### 1.0.22 — 2026-10-10

- Передача файлов через Hub: `media_import_files` / `POST /media/import` принимают `files[]` (файл хоста с download_url и file_id, например вложение ChatGPT) и `sources[]` (URL, включая файл собственного сайта бизнеса); крупный перенос идёт фоном и отвечает `importing`, статус — `media_get_status`. Отказы названы точно (`MEDIA_SOURCE_NOT_ALLOWED`, `MEDIA_TOO_LARGE` с лимитом тарифа, `MEDIA_MIME_MISMATCH` и др.), повтор после отказа источника переносит файл заново. Новое направление «скачать»: `media_get_download_link` / `GET /media/download-link?media_ref=`.
- Публикация сайта: видео в бандле в пределах лимита тарифа (`SITE_VIDEO_TOO_LARGE`), крупный `data:`-URL в теге — `SITE_HTML_TAG_TOO_LARGE` с путём и лимитом, суточный бюджет загрузок — `MINT_QUOTA_EXCEEDED`; навык «сайт за минуту» описывает разбор встроенных файлов в отдельные.

### 1.0.21 — 2026-10-06

- Руководства подключения описывают пробный период так, как он работает: триал приравнен к AI Manager и открывает каталог и контент; коды отказа различают невыданный scope (`INSUFFICIENT_SCOPE`) и тарифное ограничение (`PLAN_UPGRADE_REQUIRED`).

### 1.0.20 — 2026-10-02

- Руководства подключения используют точный путь `next_action.execution.continue_with`. Безопасное возобновление принятого товара и уже одобренной первой оплаты выполняется агентом по явному инструменту; чтение состояния остаётся без побочных действий.

### 1.0.19 — 2026-10-01

- Обновлены контракты и справочники единого онбординга: полный текущий шаг, проверки товара и доставки, платёжного подключения, анкета ИИ и явное завершение. Сохранены прямые credentials, медиасообщения и выбранный бизнес.
- В руководствах подключения указаны полные пути полей ответа. Контрактные примеры и локальные прогоны отделены от проверки реального хоста.

### 1.0.18 — 2026-10-01

- `NEW-261001-3` RU-руководство Google Spark исправлено: оно описывает подключение пользовательского MCP-сервера в веб-версии и ограничения доступности. Проверка подключения на реальном хосте не заявлена.

### 1.0.17 — 2026-10-01

- `NEW-260930-1` Agents follow executable onboarding instructions, accept direct bot/provider credentials through typed tools, preserve whole product and delivery messages, and stop setup guidance after explicit server completion. File guides explain host import, byte upload and recovery without claiming unavailable host capabilities.
- The first live payment uses the scoped preparation/confirmation/execution pair, an explicit PayPal environment and the actual product card. Platform setup, warmup, reminder and follow-up messages also appear in the platform user's Open Lines topic.
- `NEW-261001-1` Полные RU-руководства подключения для Antigravity, ChatGPT, Claude web/Desktop, Claude Code, Codex, Cursor и Gemini Spark теперь входят в версионируемый Kit как копии канонических руководств. Они описывают настройку, авторизацию, проверку tools и бизнес-операций; существующие EN-руководства сохранены. Статус проверки конкретного хоста указан в руководстве и не означает подтверждённый live-запуск.
- `NEW-261001-2` Справочники REST и MCP раскрывают фактические поля запросов и ответов, ошибки, scopes и заголовки, чтобы агент мог исправить вызов по контракту. Агенту, использующему отдельный `@telegafirst/hub-sdk`, доступен opt-in conditional JSON: ответ с телом и ETag, ответ 304 без тела и структурированная ошибка. SDK не включён в Kit.

### 1.0.16 — 2026-09-30

- Agents start with personal onboarding state and its next action, distinguish owner and operator businesses, and can explicitly create their own business without borrowing another tenant’s permissions.
- Site setup preserves the storefront root and `/bio`, and waits for domain admission before presenting DNS verification records.

### 1.0.15 — 2026-09-30

- Connection guides and generated discovery now use the canonical `https://mcp.telegafirst.com` origin. Public AI requests enter through the Contabo proxy; the Hub and business operations continue to run on Server A.

### 1.0.14 — 2026-09-27

- `FIX-260927-1` The admin skill now directs agents to the available `get_onboarding_state` tool and its next action when setup is incomplete or a bot is silent.

### 1.0.13 — 2026-09-25

- No agent-facing change. Operator cards in the payments and operations supergroups (payment cards, the manager-session card, order notifications, the order task card) now link a MAX or VK buyer to that buyer's own channel profile instead of a `tg://user` link that pointed at an unrelated Telegram account; Telegram buyers keep the same link as before.

### 1.0.12 — 2026-09-25

- No agent-facing change. The platform release builds every Node app from one shared Dockerfile (ADR-308, queue 2): one prebuild compiles all of them once, each app gets a dependency layer that stays the same while its dependencies do, the release builder keeps its working cache under disk pressure, and Server B clones only the release tag.

### 1.0.11 — 2026-09-25

- No agent-facing change. The platform release's live message in the admin supergroup becomes a phone-readable image with a remaining-time estimate from past releases, and the release runner no longer blocks its own clock during migrations and smoke checks.

### 1.0.10 — 2026-09-25

- No agent-facing change. The platform release itself gets faster (ADR-308, queue 1): Trivy scans no longer hold build slots and run three at a time, signatures and health checks are verified in parallel, the gateway image is prefetched on Server B for migrations, and the Hub image's Agent Kit pack is checked from its label instead of pulling the image.

### 1.0.9 — 2026-09-24

- No agent-facing change of its own. It carries `FIX-260924-2` to the platform: the 1.0.8 package was published, but its platform rollout was rolled back when the worker roles took longer to boot than the rollout allowed, so production kept 1.0.6.

### 1.0.8 — 2026-09-24

The package and its GitHub Release were published; the platform rollout was rolled back (worker boot exceeded the 120 s budget), so production kept 1.0.6 and the fix below went live with 1.0.9.

- No agent-facing change of its own. It carries `FIX-260924-2` to the platform: the 1.0.7 package was published, but its platform rollout stopped at image prefetch before any role was updated.

### 1.0.7 — 2026-09-24

The package and its GitHub Release were published; the platform rollout stopped at image prefetch (Server A ran out of its 600 s download budget), so production kept 1.0.6 and the fix below went live with 1.0.8.

- `FIX-260924-2` Advancing `SERVICE_ACCOUNT_INVITED` now also gives the platform's pooled service bots the right to manage topics in all three supergroups, and widens a pooled bot the service account had promoted with fewer rights. Operator topics can then be renamed and closed, instead of every such call failing with `CHAT_ADMIN_REQUIRED`.

### 1.0.6 — 2026-09-24

- `FIX-260924-1` Advancing `SERVICE_ACCOUNT_INVITED` no longer stops on the tenant's own bot when the owner promoted it himself: a bot that is already an admin with the needed rights is left as it is, and one that is short of rights makes the step return a manual-action result that names the rights to switch on, instead of a transient MTProto error.

### 1.0.5 — 2026-09-24

- `FIX-260923-3` Onboarding's service-account step now brings every bot into the tenant's supergroups even when the service account has never met that bot, so advancing `SERVICE_ACCOUNT_INVITED` completes instead of ending in a transient "peer not found" error.

### 1.0.4 — not released

The `v1.0.4` source tag exists, but the release stopped while building and signing images, before the manifest, the GitHub Release or this package was published; its change ships in 1.0.5.

### 1.0.3 — not released

The `v1.0.3` source tag exists, but the release stopped at the image scan before anything was published; its change ships in 1.0.5.

### 1.0.2 — 2026-09-23

- `FIX-260923-2` A refused Hub or MCP call now names its recovery: REST errors carry `hint{reason, recovery, example?, see?}`, and MCP tool errors add one channel-neutral recovery line, so an agent can correct its call instead of guessing.

### 1.0.1 — 2026-09-23

- `FIX-260923-1` Skill archive links in `skills-index.json` now point at the MCP host the platform actually announces (`mcp.telegafirst.ru` until the `.com` zone is live), so agents can download both skills from the index.

### 1.0.0 — 2026-09-20

- `NEW-260920-1` First public agent-kit release: the `telegafirst-admin` and `telegafirst-onboarding-site-in-a-minute` skills, host connection guides, and release-ready package structure.

## Identifier policy

Every agent-facing change receives a permanent `{NEW|FIX|BC}-{YYMMDD}-{N}` identifier. Do not reuse, renumber, or replace an identifier after release; agents and freshness notices may cite it directly.
