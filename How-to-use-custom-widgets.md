**/!\ This wiki is in progress**

# PanelPrimitiveValue

Note: using `initializeNumberVariable` method here but can be any kind of other initialization:
* `initializePrimitives()`
* `initializeParameterEvent()`
* `initializeNumberVariable()`
* `initializeNumber(QStandardItemModel *parameters, QStandardItemModel*properties, bool isInteger = true)`
* `initializeDataBaseCommandId(QStandardItemModel *dataBase, QStandardItemModel *parameters, QStandardItemModel *properties)`
* `initializeMessage(QStandardItemModel *parameters = nullptr, QStandardItemModel *properties = nullptr)`

### Inside a command event

    panel->initializeNumberVariable();
    panel->initializeCommand(command, i);

    panel->getCommand(command);

### Anywhere else

    panel->initializeNumberVariable(); // Init the kind of panel
    panel->initializeModel(model); // Link it to the PrimitiveValue model
    panel->updateModel(); // Sync PrimitiveValue model to the UI

# WidgetSong

Model reprensented by a EventCommand * object.

    widget->initialize(model, SongKind::Music, nullptr, nullptr);
    connect(widget, SIGNAL(updated()), this, SLOT(what_to_do()));
