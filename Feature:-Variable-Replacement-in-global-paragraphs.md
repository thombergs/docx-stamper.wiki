# Feature Description
This feature allows the replacement of variables in paragraphs of text that are on the first level of the document (meaning they are not nested within tables). To define a variable use the expression language notation like ${expression}. Variables are then replaced by the value the expression within the parentheses resolves to. If the expression resolves to null or an error occurs while resolving the expression, the error is logged and the variable is not replaced.

# This Feature in Action
Run the test case VariableReplacementInGlobalParagraphs.java with the system property "keepOutputFile" set to "true". Then open the .docx file that was created by the test case (see log output). Compare it to the template file VariableReplacementInGlobalParagraphs.docx.