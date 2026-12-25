# 🪪 Пропуск на территорию

<p align="center">
  <img src="https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white" alt="Android 8.0+">
  <img src="https://img.shields.io/badge/Kotlin-2.0-7F52FF?logo=kotlin&logoColor=white" alt="Kotlin 2.0">
  <img src="https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?logo=jetpackcompose&logoColor=white" alt="Jetpack Compose">
  <img src="https://img.shields.io/badge/Room-2.6-FF6F00?logo=sqlite&logoColor=white" alt="Room">
  <img src="https://img.shields.io/badge/license-MIT-green" alt="MIT">
</p>

<p align="center">
  <b>Android-приложение для оформления, хранения и проверки пропусков посетителей на территорию предприятия.</b><br>
  Сотрудник заказывает пропуск гостю, приложение выдаёт QR-код, охранник на КПП сканирует его
  и отмечает вход и выход. Всё работает <b>без сети</b> — данные лежат в локальной базе Room (SQLite).
</p>

---

## 📋 О проекте

| | |
|---|---|
| **Тип работы** | Производственная практика по ПМ.01 «Разработка модулей программного обеспечения для компьютерных систем» |
| **Автор** | **Аранчеев Александр Станиславович**, группа **РПО-2** |

---

## ✨ Возможности

### 👤 Роль «Сотрудник»

- 📝 Создание заявки на пропуск
- 📂 Список своих заявок
- 🔍 Поиск и фильтр по статусу
- 📱 Карточка пропуска с QR-кодом
- ✏️ Изменение и аннулирование
- 🗑️ Удаление закрытых заявок
- 🕘 История событий

### 🛡️ Роль «Охрана»

- 📋 Список всех пропусков
- 📷 Проверка по QR-коду камерой или по номеру вручную
- 🚪 Отметка входа и выхода
- 📖 Журнал событий с отказами

### 🔄 Статусы пропуска

