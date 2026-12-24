# Источники звука

Всё под CC0 1.0 (общественное достояние): можно свободно хранить, менять и раздавать.

| Файлы | Источник | Обработка |
|---|---|---|
| `note-*`, `power-*`, `palm-*` | Guitar by Carbonthief, 7-струнный Ibanez, https://files.renoise.com/forum/downloads/Instruments/Carbonthief-Seven_String_Guitar/ | обрезка до атаки, выравнивание громкости, 24 кГц FLAC; у глушёных подчёркнут медиатор и ускорено затухание |
| `kick*`, `snare*`, `hat*`, `crash*` | Virtuosity Drums, https://github.com/sfzinstruments/virtuosity_drums | сведение микрофонов, лёгкая компрессия |
| `cab-a.wav`, `cab-b.wav` | Nave, `resources/irs/modelled_4x12_ceramic_*`, https://github.com/basilica-audio/Nave | без изменений; это расчётная модель кабинета, а не запись |

Собирается командой `python tools/build_audio.py` (инструкция внутри файла).
