## **NOTE**: this is a documention mockup

[Table_and_Operator_Model.pdf](/uploads/8b95fe560c18cfde7737a2bf4c94068b/Table_and_Operator_Model.pdf)

Every operator inherits from abstract_operator.

Abstract operator has a clear defined in- and output. Think of it as an implementation of the relational algebra: every operator takes a set of tables as its input and returns a table as its output.

The output table stores chunks (of course), but these might contains columns of different types. On top of the regular raw column and dictionary-encoded column there is a column type called "reference column" that stores a list of positions (+ a reference to the original column and table for later materialization). 

**Example of a scan with an filter that filters many rows out:**
 * let us assume the scan returns a materialized column that includes the n qualifying tuples
 * since we shall output a table, we need to include all other columns as they might be needed by the following operators (assuming they have not been excluded via a previous projection)
 * for all these columns, we store a "reference column" referring to their origin column and pointer lists (the positions that the scan operation found)
 * for performance reasons the reference columns store shared pointers so that the position list will only be stored once