# Clover2 構文

拡張BNFで構文を書きます。

```
alpha ::= 'a'|...|'z'|'A'|...|'Z'
num ::= '0'|...|'9'
integer_postfix ::= ('y'|"uy"|'s'|"us"|'l'|'ul'|'u')
number ::= ('1'|...|'9') ('0'|...|'9')* '.' ('0'|...|'9')+ ('f'|'F')?
         | ('1'|...|'9') ('0'|...|'9')* integer_postfix?
hex_number ::= '0x' ('0'|...|'9'|'a'|...|'f'|'A'|...|'F')+ integer_postfix?
oct_number ::= '0' ('0'|...|'7')* integer_postfix?
boolean ::= "true" | "false"
word_and_slash ::= ("./"|"../")? alpha (alpha|'_'|'/')*
word ::= alpha (alpha | '_')*
ann ::= '@' (alpha | '_')*
method_params ::= ('(' (expression ann (',' expression ann)*)? ')')? simple_lambda_params?
simple_lambda_params ::= '{' (params_and_entry_to_lvtable1 (':' type )?)? (expression ";"?)* '}'

command_method_params ::= ";" | "\n" | ('${' (not '}')* '}' | "$" (alpha | number | '_')* | '\' .  | '"' . * '"' | "'" . * "'" )*

if_expression ::= "if" "(" expression ")" block
                  ("elif" "(" expression ")" block)*
                  ("else" block)?
while_expression ::= "while" "(" expression ")" block
for_expression ::= "for" "(" expression ";" expression ";" expression ")" block
return_expression ::= "return" expression?
new_expression ::= "new" type_for_new method_params
throw_expression ::= "throw" expression
param ::= word ":" type
params_and_entry_to_lvtable0 ::= "(" (param ("," param)*)? ")"
params_and_entry_to_lvtable1 ::= "|" (param ("," param)*)? "|"
annotation ::= '@' (alpha (alpha | num | '-' | '_' | '[' | ']')* )?
try_expression ::= "try" block "catch" params_and_entry_to_lvtable0 block
class_type ::= word
type ::= "lambda" ('(' (type (',' type)*)? ')')? (':' type)? '[]'? annotation?
       | word ('<' type (',' type)* '>')? '[]'? annotation?
type_for_new ::= word ('<' type (',' type)* '>')? ('[' expression "]")?
assign_operator ::= "+=" | "-=" | "*=" | "/=" | "%=" | "<<=" | ">>=" | "&=" | "^=" | "|="

postposition_operator
  ::= '..' word (method_params | (assign_operator | '==') expression )?
    | '[' expression "]" ((assign_operator | '==') expression)?
    | '->' type ('==' expression)?
    | '++'
    | '--'

block ::= "{" (expression ";"?)* "}"
block_object ::= params_and_entry_to_lvtable0 (':' type)? block 
function ::= "def" word params_and_entry_to_lvtable0 (':' type)? block
normal_block ::= block
expressions ::= (expression (',' expression)*)?

collection_expression
    ::= list
      | equalable_list
      | sortable_list
      | array_value
      | array
      | equalable_array
      | sortable_array
      | hash
      | tuple

array_value ::= '[' expressions ']'
array ::= "array" '{' expressions '}'
equalable_array ::= ("equalable_array" | "earray") '{' expressions '}'
sortable_array  ::= ("sortable_array" | "sarray") '{' expressions '}'
list ::= "list" '{' expressions '}'
equalable_list ::= ("equalable_list" | "elist") '{' expressions '}'
sortable_list ::= ("sortable_list" | "slist") '{' expressions '}'
hash ::= "hash" '{' (expression ":" expression (',' expression ":" expression)*)? '}'
tuple ::= "tuple" '{' expressions '}'

iniherit ::= "inherit" method_params

literal ::= ("-"|"+")? number
          | hex_number
          | oct_number
          | boolean
          | "null"
          | charactor_literal
          | string_literal
          | path_literal
          | buffer_literal
          | regexp_literal

string_expression ::= '{' expression '}'
charactor_literal ::= "'" '\' ('n'|'t'|'r'|'a'|'\'|'0'|.) "'"
                    | "'" [0 - 127] "'"
                    | "'" utf8 "'"
string_literal ::= '"' (not('"'|'\') | '\' ('0'|'n'|'t'|'r'|'a'|'\'|string_expression|.))* '"'
path_literal   ::= ("P"|"p") '"' (not('"'|'\') | '\' ('0'|'n'|'t'|'r'|'a'|'\'|string_expression|.))* '"'
buffer_literal ::= ("B"|"b") '"' (not('"'|'\') | '\' ('0'|'n'|'t'|'r'|'a'|'\'|string_expression|.))* '"'
regexp_literal ::= '/' ('\' '\' '{' | '\' string_expression | not "/")* "/" ('g'|'i'|'s'|'m'|'A'|'D'|'U'|'x')*

control_expression ::=
    | normal_block
    | if_expression
    | while_expression
    | for_expression
    | "break"
    | throw_expression
    | try_expression
    | return_expression
    | new_expression
    | "closure" block_object
    | "lambda" block_object
    | function
    | iniherit

assign_expression ::=
    | word_and_slash ':=' expression
    | word_and_slash ':' type '=' expression
    | word_and_slash '=' expression
    | word_and_slash assign_operator expression

method_expression ::=
    | word_and_slash type '.' word method_params
    | word_and_slash type '.' word assign_operator expression
    | word_and_slash type '.' word '==' expression
    | word_and_slash method_params
    | word_and_slash command_method_params ("||" word command_method_params | "&&" | ";" | "\n")*

expression_node ::=
    | literal
    | collection_expression
    | assign_expression
    | method_expression
    | word_and_slash
    | '(' expression ')'
    | '&' expression

expression_monadic_operator ::= ("++"|"--"|"~"|"!") expression_monadic_operator
                              | expression_node postposition_operator*
expression_implements ::= expression_monadic_operator ("implements" word)*
expression_mult_div ::= expression_implements (("*"|"/"|"%") expression_implements)*
expression_add_sub ::= expression_mult_div (("+"|"-") expression_mult_div)*
expression_shift ::= expression_add_sub (("<<=" | ">>=") expression_add_sub)*
expression_comparison_operator ::= expression_shift ((">=" | "<=" | ">>" | "<<") expression_shift)*
expression_comparison_equal_operator ::= expression_comparison_operator (("=="|"!=") expression_comparison_operator)*
expression_and ::= expression_comparison_equal_operator ("&" expression_comparison_equal_operator)*
expression_xor ::= expression_and ("^" expression_and)*
expression_or ::= expression_xor ("|" expression_xor)*
expression_and_and_or_or ::= expression_or (("&&" | "||") expression_and_and_or_or)*
expression_conditional_operator ::= expression_and_and_or_or ("?" expression ":" expression)*
expression ::= expression_conditional_operator
```
