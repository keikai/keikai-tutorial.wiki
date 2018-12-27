

# Mouse Hover

```java
Settings clone = Settings.DEFAULT_SETTINGS.clone();
clone.set(Settings.Key.SPREADSHEET_CONFIG, Maps.toMap("enableMouseEvent", true));
Spreadsheet spreadsheet = Keikai.newClient(..., clone);

spreadsheet.addEventListener(Events.ON_CELL_MOUSE_ENTER, mouseEnterHandler::apply);
spreadsheet.addEventListener(Events.ON_CELL_MOUSE_LEAVE, mouseEnterHandler::apply);
```