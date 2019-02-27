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

    panel->initializeNumberVariableAndUpdate(model);


    panel->initializeDataBaseCommandId(model);


    panel->initializeMessageAndUpdate(model);

# WidgetSong

Model reprensented by a SystemPlaySong object.

    widget->initialize(model);