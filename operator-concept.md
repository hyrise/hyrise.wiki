## **NOTE**: this is a documention mockup

[Table_and_Operator_Model.pdf](https://github.com/hyrise/zweirise/blob/master/docs/Table%20and%20Operator%20Model.pdf)

Every operator inherits from abstract_operator.

Abstract operator has a clear defined in- and output. Think of it as an implementation of the relational algebra: every operator takes a set of tables as its input and returns a table as its output.

The output table stores chunks (of course), but these might contains columns of different types. On top of value or dictionary-encoded column, there is a column type called "reference column" that stores tuple positions (+ a reference to the original column and table for later materialization). 

### Example of a scan with a filter that filters many rows out:**
 * since we shall output a table, we need to include all other columns as they might be needed by the following operators (assuming they have not been excluded via a previous projection)
 * for all these columns, we store a "reference column" referring to their origin column and pointer lists (the positions that the scan operation found)
 * for performance reasons the reference columns store shared pointers so that the position list will only be stored once