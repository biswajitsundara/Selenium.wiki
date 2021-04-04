An "axis" represents a relation from the current node(context node) to other nodes in the DOM tree.
* XPath has a total of 13 different axes
* The XPath axis tells the XPath processor which "direction" to head to locate the relative nodes.
<br>

| SL   | XPath Axis Name    | Description                                                                                             |
| :---:| :---:              | :---:                                                                                                   |
| 1    | Self               | Selects the current (context) node                                                                      |
| 2    | following          | Selects all nodes that occur after the current node                                                     |
| 3    | following-sibling  | Selects all nodes after the current node but under the same parent                                      |
| 4    | Preceding          | Selects all nodes that occur before the current node                                                    |
| 5    | Preceding-Sibling  | Selects all nodes that occur before the current node but under same parent                              |
| 6    | Parent             | Selects the parent of the current node if exists                                                        |
| 7    | child              | Selects all children of the parent node                                                                 |
| 8    | Ancestor           | Selects all ancestors (parent, grand parent) of the current node                                        | 
| 9    | Ancestor-or-self   | Selects all ancestors (parent, grandparent, etc.) of the current node and the current node itself       |
| 10   | Descendant         | Selects all descendants (children, grandchildren, etc) of the current node                              |
| 11   | Descendant-or-self | Selects all descendants (children, grandchildren, etc) of the current node and the current node itself  |
| 12   | attribute          | Selects all attributes of the current node                                                              |
| 13   | namespace          | Selects all namespace nodes of the current node                                                         | 