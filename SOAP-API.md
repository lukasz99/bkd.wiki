Currently implemented methods (in pseudocode; see WSDL for full specification of function calls):

* `List<NodeType> getNode(String ns, String ac, String sequence, String match, String detail, String format)`

      * ns/ac - namespace/accession of the retrieved node
             or  
      * sequence - exact sequence of the protein node to be retrieved (not implemented)
      
      * detail - returned level of detail (not implemented; full record returned)
      * format - returned record format (not implemented; dxf records only )

* `List<NodeType> getLink(String ns, String ac, String match, String detail, String format)`
       
* `List<NodeType> getLinksByNodeSet(DatasetType dataset, String match, String detail, String format)`

* `List<NodeType> setNode(DatasetType dataset, String mode)`

* `List<NodeType> setLink(DatasetType dataset, String mode)`