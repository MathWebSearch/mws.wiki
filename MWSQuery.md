MwsQuery is the raw query method that the MathWebSearch system can process. It is not a query language at its basis, but rather an extension of [MathML](http://www.w3.org/TR/MathML2/) which introduces a few query specific tags and attributes.

The introduced tags are `query`, `expr` and `qvar`, all defined in the mws namespace. The root element of a MwsQuery is always a `mws:query` and it can take the following attributes:
* `limitmin` - offset within the range of solutions (INT)
* `answsize` - the maximum number of solutions to be returned (INT)
* `totalreq` - boolean showing if a total count is requested besides the specified number of solutions ("yes"/"no")
* `output` - format of the MwsAnswerSet ("xml"|"json")

The children of a `mws:query` are `mws:expr` nodes which contain the actual Math, encoded as ContentMathML. The important addition is that within the ContentMathML, one can freely use `mws:qvar` tags to specify universal variables. Note that the text content of a `mws:qvar` is considered its name and qvars with the same name will match to the same expressions.

The children of a `mws:query` are `mws:expr` nodes which contain the actual Math, encoded as ContentMathML. The important addition is that within the ContentMathML, one can freely use `mws:qvar` tags to specify universal variables. Note that the text content of a `mws:qvar` is considered its name and qvars with the same name will match to the same expressions.
