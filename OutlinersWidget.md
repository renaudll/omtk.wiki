OMTK is bundle with outliner-like Widgets.

- WidgetListAll: Similar to the Outliner, show all DAG nodes.
- WidgetListInfluences: List all joins.
- WidgetListMeshes: List all deformable shapes.
- WidgetListModules: Show modules in the scene.
- WidgetComponentList: Show components in the scene.
- WidgetListComponentDef: Show available component definitions. 

To define your own, inherit from ``OmtkBaseListWidget``.

Usage

    from omtk.qt_widgets import widget_outliner
    from omtk.vendor.Qt import QtCore, QtGui, QtWidgets
    
    win = QtWidgets.QMainWindow()
    view = widget_outliner.WidgetListAll(win)
    win.setCentralWidget(view)
    win.show()
