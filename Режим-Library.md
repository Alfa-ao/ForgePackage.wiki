Режим предназначен для инициализации репозитория библиотеки и создания базового манифеста.

## Принцип работы

При выборе второго режима работы открывается диалоговое окно выбора директории.
Указывается папка с исходным кодом библиотеки.
Выполняется рекурсивное сканирование с учетом `.gitignore` и списка исключений.

## Исключения при сканировании

По умолчанию игнорируются:
- Каталоги: `Packages`, `Backups`, `.git`.
- Файлы и маски: `.gitignore`, `forge.json`, `.editorconfig`, `*.md`, `*.png`, `*.tga`, `*.code-workspace`.
Список настраивается в `Classes\ForgeConfig.ps1`.

## Генерация конфигурации

На основе результатов сканирования создается файл `forge.json`:
- Всем найденным `.lua` скриптам автоматически присваивается стартовый приоритет `20`.
- Файлы `.(WidgetCss).xdb` автоматически добавляются в `styleSheets`.
- Секция `forge.downloads` создается с раскрытием масок для однотипных файлов.

**Пример сгенерированного файла:**
```json
{
    "version": "v2",
    "name": "SyntaxHighlighter",
    "type": "Library",
    "ScriptFileRefs": {
        "/Mods/SampleCommon/CoreScripts/AddonBase.lua": 100,
        "SyntaxHighlighter.lua": 20
    },
    "styleSheets": [
        "Styles.(WidgetCss).xdb"
    ],
    "forge": {
        "downloads": [
            "LICENSE",
            "Styles.(WidgetCss).xdb",
            "SyntaxHighlighter.lua"
        ]
    }
}
```

После сохранения файл требуется проверить, при необходимости изменить приоритеты и прикрепить к релизу GitHub (см. [forge.json из Release Assets](https://github.com/Alfa-ao/ForgePackage/wiki/forge.json-из-Release-Assets)).