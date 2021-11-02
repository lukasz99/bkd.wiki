Currently implemented methods (in pseudocode; see WSDL file for full specification of function calls and details of the dxf format):

* `List<NodeType> getNode(String ns, String ac, String sequence, String match, String detail, String format)`

       * ns/ac    - namespace/accession of the retrieved node
          or  
       * sequence - exact sequence of the protein node to be retrieved (not implemented).
      
       * detail   - returned level of detail (not implemented; full record returned).
       * format   - returned record format (not implemented; dxf records only).

* `List<NodeType> getLink(String ns, String ac, String match, String detail, String format)`

       * ns/ac    - namespace/accession of the link or link component to be retrieved
       * match    - a flag specifying the type of record ('link'/'node'; default: 'link') 
                    that the ns/ac pair refers to. 
       * detail   - returned level of detail (not implemented; full record returned).
       * format   - returned record format (not implemented; dxf records only ).
   
* `List<NodeType> getLinksByNodeSet(DatasetType dataset, String match, String detail, String format)`

       * dataset  - should be composed of dxf nodes, each with ns/ac  pointing to a component
                    of the link to be retrieved
       * match    - a flag specifying the type of match (not implemented; exact match between 
                    the set of query nodes and components of the record is required).  

* `List<NodeType> setNode(DatasetType dataset, String mode)`

       * dataset  - a single node to be submitted. If specified, ns/ac identifies the node to be 
                    updated or, if yet unused, to be created. missing ns/ac will result in creation
                    if a new node record.
       * mode     - a flag ('mirror'/'add'/'update') specifying mode of operation. 'mirror' returns the 
                    request with no operation performed, 'add' adds a new record (or returns 
                    the old one, if it already exists at the requested ns/ac), 'update' updates the old
                    record providing it already exists at the requested ns/ac.        

* `List<NodeType> setLink(DatasetType dataset, String mode)`

       * dataset  - a single node element describing the link to be created. If provided, top-level 
                    ns/ac specifies the link accession to be created; the parts/nodes of the top level  
                    element correspond to the full set of (already existing !!!) linked node records. 
       * mode     - a flag ('mirror'/'add') specifying mode of operation. 'mirror' returns the 
                    request with no operation performed, 'add' adds/updates a records.    







