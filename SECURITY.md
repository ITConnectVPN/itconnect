# Безопасность

## Как сообщить об уязвимости

Не пишите об уязвимости в открытом issue. Сообщите закрыто одним из способов:

- [Private vulnerability reporting](https://github.com/ITConnectVPN/itconnect/security/advisories/new) в этом репозитории;
- Telegram-бот [@itconnect_app](https://t.me/itconnect_app), с пометкой «Уязвимость».

Опишите, что нашли, на какой версии и платформе, и как это повторить. Мы ответим и сообщим, когда выйдет исправление.

## Какие версии исправляются

Исправления выходят в последней версии для каждой платформы. Установленная программа получает их сама через автообновление.

## Как проверить, что сборка наша

- Скачивайте IT Connect только из [Releases](https://github.com/ITConnectVPN/itconnect/releases), с [itconnect.app](https://itconnect.app/), с `daichi.online` или из бота.
- Сверьте SHA-256 файла с `SHA256SUMS.txt` в выпуске.
- APK для Android подписан нашим ключом, отпечаток сертификата SHA-256:
  `7B:EC:C4:E4:D3:2A:94:42:56:52:B2:53:F3:E4:B9:EF:4F:ED:95:65:21:53:6D:92:31:90:97:2D:D6:35:71:16`
- Обновления внутри программы приходят с цифровой подписью, программа проверяет её перед установкой.

---

## Reporting a vulnerability

Please do not open a public issue. Use [private vulnerability reporting](https://github.com/ITConnectVPN/itconnect/security/advisories/new) or message the Telegram bot [@itconnect_app](https://t.me/itconnect_app). Fixes ship in the latest version for each platform and reach installed copies through signed automatic updates.
