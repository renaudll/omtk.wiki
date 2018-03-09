OMTK2 Node Editor is built to replace Maya native implementation. 
The NodeGraphWidget use [pyflowgraph](https://github.com/EricTRocks/pyflowgraph) to display nodes, attributes and connections.
It use a NodeGraphRegistry generaly used as a singleton to store scene informations.
Multiple NodeGraphController bound to this model can interact with multiples NodeGraphView.

- The NodeGraphRegistry is a singleton to store the scene cache.
- The NodeGraphController handle what is displayed.
- The NodeGraphView is a QWidget.
- The NodeGraphWidget include the View and other additional helper widgets.

Example: Using NodeGraphView

    from omtk.qt_widgets import widget_nodegraph
    from omtk.vendor.Qt import QtCore, QtGui, QtWidgets

    win = QtWidgets.QMainWindow()
    view = widget_nodegraph.NodeGraphView()
    model = widget_nodegraph.NodeGraphRegistry()
    ctrl = widget_nodegraph.NodeGraphController(model)
    win.setCentralWidget(view)
    win.show()

Example: Using NodeGraphWidget

    from omtk.qt_widgets import widget_nodegraph
    from omtk.vendor.Qt import QtCore, QtGui, QtWidgets

    win = QtWidgets.QMainWindow()
    widget = widget_nodegraph.NodeGraphWidget()
    win.setCentralWidget(widget)
    win.show()
    
Shortcuts

- ``tab``: Create an instance of a node/component
- ``def``: Delete selected nodes
- ``f``: Frame selected nodes
- ``t``: Create a "transform" node
- ``ctrl`` + ``g``: Group selected nodes