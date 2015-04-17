The entire process of form generation and data acquisition is controlled by a user-defined XML configuration. This configuration file specifies: input and output information, bindings to ontology entities, and layout of form elements. A document type definition (DTD) defines the building blocks of configuration files, imposing necessary constraints to ensure the configuration file is gracefully interpreted by the tool. The most important elements and sub-elements of the configuration file are:

* input: contains an ontology child element, and an optional imports element
  * ontology (mandatory): absolute path or URL to the main ontology
  * imports (optional): contains ontology child elements, which have an attribute: iri , giving the IRI of the ontology file
* output: contains the child elements below
  * file: defines, via a title attribute, the title of the form. Optionally, a path can be specified within the file element to serialize the HTML form file
  * cssStyle: the CSS style class to be used
* bindings: contains the child elements below
  * classBindings
  * propertyBindings
  * questionTypeBindings
* form

The layout of the form is given in the configuration file: we start by defining a form element, and specifying the IRI of the OWL individual which represents the form, by means of an iri element; this is done so that one can, for example, extract data pertaining to the same subject from different forms. Next we define section elements, each of which with its OWL individual IRI pointer. The attributes made available to define a section are laid out in Table 1.

<table>
<caption>Table 1 - Acceptable attributes on section elements</caption>
<tr>
<th>Attribute name</th>
<th>Accepted values</th>
<th>Description</th>
</tr>
<tr>
<td>numbered</td>
<td>true/false</td>
<td>Whether this element should be numbered or not</td>
</tr>
<tr>
<td>type</td>
<td>question_section<br>subject_section<br>evaluator_section</td>
<td></td>
</tr>
</table>

Within a section we can have information or question lists. The difference between these elements is in the resulting output: input given to a question is asserted (in the OWL output) as a response to that specific question, while all answers given to info elements within an infoList are asserted as responses to the individual IRI of that infoList. The attributes one can use to define these elements are given in Table 2.

<table>
<caption>Table 2 - Acceptable attributes on questionList and infoList elements</caption>
<tr>
<th>Attribute name</th>
<th>Accepted values</th>
<th>Description</th>
</tr>
<tr>
<td>repeat</td>
<td>positive integer</td>
<td>Repeats the elements within this list the specified number of times</td>
</tr>
<tr>
<td>type</td>
<td>inline<br>normal</td>
<td>Presents list elements horizontally grouped (inline) or vertically (normal)</td>
</tr>
</table>

Inside a questionList element we can have multiple question elements, each with a child iri element pointing to the OWL individual representing the question. A question can have sub-questions, which are listed in a questionList element within the question element. The attributes allowed on question elements are specified in Table 3. One can specify the order in which options are displayed in the resulting form: for instance, we can say that the 4th option should be the very last one like such: optionOrder=“*;4”. 

<table>
<caption>Table 3 - Acceptable attributes on question elements</caption>
<tr>
<th>Attribute name</th>
<th>Accepted values</th>
<th>Description</th>
</tr>
<tr>
<td>numbered</td>
<td>true/false</td>
<td>Whether this element should be numbered or not</td>
</tr>
<tr>
<td>required</td>
<td>true/false</td>
<td>Whether an answer to this question is required or not</td>
</tr>
<tr>
<td>showSubquestionsForAnswer</td>
<td>answer IRI</td>
<td>Sub-questions are initially hidden. When the given answer is selected sub-questions appear</td>
</tr>
<tr>
<td>hideSubquestionsForAnswer</td>
<td>answer IRI</td>
<td>Sub-questions are initially visible. When the given answer is selected sub-questions disappear</td>
</tr>
<tr>
<td>optionOrder</td>
<td>semicolon-separated positive integers and "*"</td>
<td>Specifies the order in which options are presented. The symbol “*” stands for “the remaining, non-listed options”</td>
</tr>
<tr>
<td>type</td>
<td>text<br>textarea<br>radio<br>checkbox<br>checkbox-horizontal<br>dropdown<br>none</td>
<td>The type of desired HTML form input element, if any; when ‘none’ is selected, no input field is generated. The ‘checkbox-horizontal’ is a variant of the ‘checkbox’ where options are presented horizontally rather than vertically</td>
</tr>
</table>

Within infoList elements one can specify multiple info elements. Unlike question elements, which map one-to-one with their input, the input given to an info element becomes the filler of a data property assertion (the IRI of which is given as a property attribute in an info element) on the OWL individual specified at the start of the infoList element.

<table>
<caption>Table 4 - Acceptable attributes on info elements</caption>
<tr>
<th>Attribute name</th>
<th>Accepted values</th>
<th>Description</th>
</tr>
<tr>
<td>required</td>
<td>true/false</td>
<td>Whether this element should be numbered or not</td>
</tr>
<tr>
<td>property</td>
<td>data property IRI</td>
<td>The IRI of the data property which binds this element’s input to the individual specified in the surrounding infoList</td>
</tr>
<td>type</td>
<td>text<br>textarea<br>radio<br>checkbox<br>checkbox-horizontal<br>dropdown<br>none</td>
<td>The type of desired HTML form input element, if any; when ‘none’ is selected, no input field is generated. The ‘checkbox-horizontal’ is a variant of the ‘checkbox’ where options are presented horizontally rather than vertically</td>
</tr>
</table>