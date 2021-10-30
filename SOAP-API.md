Currently implemented methods (in pseudocode; see WSDL for full specification of function calls):

* `NodeType getNode(String ns, String ac, String sequence, String match, String detail, String format)`

* `List<NodeType> getLink(String ns, String ac, String match, String detail, String format)`
       
* `List<NodeType> getLinksByNodeSet(DatasetType dataset, String match, String detail, String format)`

* 'List<NodeType> setNode(DatasetType dataset, String mode)`

* `List<NodeType> setLink(DatasetType dataset, String mode)`