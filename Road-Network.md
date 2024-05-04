# Showcase
<img width="625" alt="streets_highlight" src="https://github.com/softvis-research/VISAP/assets/74433800/0bd4a95b-4e8e-4739-88e4-319d0304a5d0">

# Functional Description
**Road Network:** The Road Network shows in the visualization shows, whether call-relationships between involved source code objects exist (e.g. through method calls of the classes). This makes aspects of the coupling of the system visible at a glance. 
_Note: As roads can converge and, furthermore, are inherently bidirectional, individual call relationships (and their directions) cannot be clearly identified with the static road network alone._
**Selection to highlight specific relationships: **To trace specific call relationships in detail, respective districts can be selected by click. This triggers the creation of **lanes** on the streets, which display all the connected districts which are connected to the selected district _unambiguous_.
Coding: 
* The right-hand lane (green) shows all isCalled relationships, i.e. the source code objects that the selected object actively calls. 
* The left lane (magenta) shows the path to all source code objects that call the selected source code object, i.e. the isCalled relationship. * If there are both left and right lanes to a source code object, this indicates a bidirectional relationship.
