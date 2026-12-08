# Fragment 1-Year Lister

## 🇬🇧 English
A lightweight, zero-dependency single-file web app that lets you list your **Telegram Collectible Username NFTs** on **Fragment** for up to **365 days (1 year)** — either at a **fixed price (instant buyout)** or as a standard auction.

### How it works
- Paste your TON wallet address (`UQ...` / `EQ...`) to load your Telegram Username NFTs via TonAPI.
- Pick a fixed price (sets `initial_min_bid = max_bid`) and duration (up to `31,536,000` seconds — the maximum allowed by the official Telegram `telemint` smart contract).
- Generates an official `app.tonkeeper.com/transfer/...` link with the `teleitem_msg_start_auction` (`0x487a8e81`) payload directly to your NFT smart contract.
- Supports cancelling a listing anytime before it is bought (`0x371638ae`).

### Security
- **100% client-side & open source** — runs locally in your browser with zero external libraries.
- **Never asks for your seed phrase or private key** — you sign every transaction yourself inside Tonkeeper.

---

## 🇷🇺 Русский
Лёгкое однофайловое веб-приложение без внешних зависимостей, которое позволяет выставлять **коллекционные NFT-никнеймы Telegram** на **Fragment** сроком до **365 дней (1 год)** — по **фиксированной цене (мгновенный выкуп без ставок)** или в формате аукциона.

### Как это работает
- Вставьте адрес своего TON-кошелька (`UQ...` / `EQ...`), чтобы загрузить список ваших NFT-никнеймов через TonAPI.
- Укажите цену и срок (до `31 536 000` секунд — максимум официального смарт-контракта Telegram `telemint`).
- Инструмент формирует официальную ссылку `app.tonkeeper.com/transfer/...` с payload `teleitem_msg_start_auction` (`0x487a8e81`) напрямую на смарт-контракт вашего NFT.
- Поддерживается снятие с продажи в любой момент, пока ник ещё не куплен (`0x371638ae`).

### Безопасность
- **Полностью открытый код** — работает локально в браузере, без сторонних скриптов и серверов.
- **Не запрашивает seed-фразу и приватный ключ** — все транзакции вы проверяете и подписываете сами в Tonkeeper.
