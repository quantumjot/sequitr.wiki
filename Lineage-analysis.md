## Lineage analysis

Lineage trees can be generated from tracking data using the **LineageTree** class from the analysis module:

```python
import analysis

# create the lineage trees from an XML file from the tracker
trees = analysis.LineageTree.from_xml('./examples/tracks_type1.xml')
trees.create()

# plot them 
trees.plot()
```

