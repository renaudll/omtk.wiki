In omtk, a Compound is a functionality (similar to Maya Asset) that allow a group of nodes to be defined as one using a public interface following semantic visioning rules.

Omtk provide tools for dealing with compound and handle the creation, visioning, publishing and updates.

# Registration

For a network to be eligible for Component registration, you need to make sure that it is atomic.
As long as you got a 'inn' and 'out' nodes, you can create a compound.

.. image:: images/component_raw_network.png

You can then register the component using the following code:

.. code-block:: python

    from omtk import component_factory

    # create in-scene metadata
    component_factory.create_from_networks(
        'my_network',
        pymel.PyNode('inn'),
        pymel.PyNode('out')
    )

    # compile and export to a published component
    component_factory.publish()