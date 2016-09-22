Für das nächste Meeting:
- Sortieren von dict-compressed columns (Muss immer Materialisiert werden?)
- Union ist eine Sau: Was passiert, wenn wir zwei Tabellen vereinen und dann sortieren? Dann muss die sortierte Posliste wechselweise in zwei Tabellen zeigen. Ist es vielleicht ein Ausweg, Sort immer materialisieren zu lassen, da es immer der letzte Operator sein sollte?