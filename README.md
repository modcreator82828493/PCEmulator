# PC Emulator (Android)
Эмулятор x86 ПК на базе v86 в WebView. Загружает KolibriOS.

## Сборка
1. Создайте репозиторий на GitHub, загрузите все файлы (включая папку .github).
2. Вкладка Actions → Build APK → дождитесь окончания.
3. Скачайте APK из Artifacts.

Свой образ ОС: положите .img/.iso в app/src/main/assets/v86/ и поправьте index.html (fda / cdrom).
