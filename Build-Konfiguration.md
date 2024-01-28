## Build-Konfiguration

Dieser Helfer unterstützt dabei, die Modulkonfiguration oder JSON-Dateien allgemein auszulesen. Dies ist insbesondere bei der Erweiterung der Build-Funktionalität hilfreich. Er ist in _/src/build/config\_helper.js_ zu finden und exportiert zwei Funktionen:

- _readJSONFile(path)_: Liest die Datei an der Stelle _path_ an und konvertiert den beinhaltenden Text als JSON-Objekt
- _getConfigParameter(parameterName, defaultValue)_: Liest die _buildConfig.json_ aus und gibt den Wert mit dem Namen _parameterName_ zurück. Beinhaltet die Konfigurationsdatei nicht, wird der Standardwert _defaultValue_ zurückgegeben.