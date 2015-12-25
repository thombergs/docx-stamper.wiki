# Feature Description
This feature allows the replacement of expressions in paragraphs of text in the main document and in tables as well as nested tables. To define an expression, simply use the expression language notation like **${expression}** in your docx template. During stamping, expressions are then replaced by the value the expression resolves to. If the expression resolves to null or an error occurs while resolving the expression, the error is logged and the variable is not replaced.

# This Feature in Action
Run the following test cases with the system property "keepOutputFile" set to "true" (so that the resulting docx file is not deleted, so you can view it).
* VariableReplacementInGlobalParagraphs.java: Open the .docx file that was created by the test case (see log output) and compare it to the template file VariableReplacementInGlobalParagraphs.docx.
* VariableReplacementInTables.java: Open the .docx file that was created by the test case (see log output) and compare it to the template file VariableReplacementInTables.docx.