An "axis" represents a relation from the context(current node) to other nodes in the DOM tree.
* XPath has a total of 13 different axes
* An XPath axis tells the XPath processor which "direction" to head to locate the relative nodes.
<br>

| SL   | XPath Axis Name    | Description                                                                 |
| :---:| :---:              | :---:                                                                       |
| 1    | Self               | Selects the context (current) node                                          |
| 2    | following          | Selects all nodes that occur after the current node                         |
| 3    | following-sibling  | Selects all nodes after the current node but under the same parent          |
| 4    | Preceding          | Selects all nodes that occur before the current node                        |
| 5    | Preceding-Sibling  | Selects all nodes that occur before the current node but under same parent  |
| 6    | Parent             | Selects the parent of the current node if exists                            |
| 7    | child              | Selects all children of the parent node                                     |
| 8    | Ancestor           | Selects the ancestors (parent, grand parent) of the current node            |  