Проект со скриптами для облегчения сборки Mediasoup client с WebRTC под Android OS.

</br>

## Сборка
Полная сборка осуществляется через запуск основного скрипт-файла 
`./0_launch_building_android_mediasoup_client.sh`

Процесс всей сборки выглядит следующим образом:
Установка зависимостей для сборки `->` Скачивание исходников WebRTC `->` Сборка WebRTC `->` Скачивание исходников [Mediasoup-client-android](https://github.com/foxaice/mediasoup-client-android) `->` Скачивание зависимостей Android SDK `->` Итоговая сборка

Результат при успешной сборки будет находиться в директории `output`
```bash
./output/mediasoup-client-release.aar
./output/mediasoup-client-debug.aar
./output/libwebrtc.aar
```

## Подключение к проекту
После успешной сборки для подключения Mediasoup Android Client в какой-либо проект, необходимо будет добавить файлы `libwebrtc.aar` и `mediasoup-client-release.aar` в проект.

## Состав проекта
`0_launch_building_android_mediasoup_client.sh` - основной скрипт, в котором находятся константы для сборки, а также запускает другие скрипты.

`1_install_prebuild_dependencies.sh` - скрипт для выкачивания зависимостей необходимых для сборки.

`2_inject_prebuild_dependencies.sh` - задаёт зависимости на время сборки.

`3_get_webrtc_android_sources.sh` - скрипт для выкачивания исходников WebRTC.

`4_checkout_webrtc_working_branch.sh` - скрипт для выбора определённой версии WebRTC. Список версий WebRTC можно найти по [ссылке](https://chromiumdash.appspot.com/branches)

`5_build_webrtc.sh` - сборка WebRTC.

`6_get_actual_android_mediasoup_client_version.sh` - скрипт для выкачивания исходников Mediasoup-client-android.

`7_inject_webrtc_dependencies_to_android_mediasoup_client.sh` - скрипт для подключения исходников WebRTC в проект Mediasoup-client-android.

`8_get_android_sdk_dependecies.sh` - скрипт для выкачивания Android SDK зависимостей.

`9_build_android_mediasoup_client.sh` - скрипт для итоговой сборки.


## Дополнительная информация
Сборка осуществлялась на [Ubuntu 20.04.4 LTS](https://old-releases.ubuntu.com/releases/20.04/ubuntu-20.04.4-desktop-amd64.iso)
<br/>
(во время работы скрипта желательно отключить функцию **Blank Screen**: `Settings -> Power -> Blank Screen -> Never`)

Рекомендовано зарезервировать **75GB** пространства на диске для комфортной сборки

[Список версий WebRTC](https://chromiumdash.appspot.com/branches)