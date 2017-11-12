# Clover2 構文

拡張BNFで構文を書きます。

```
alpha             ::= 'a'|...|'z'|'A'|...|'Z'
num               ::= '0'|...|'9'
num_postfix       ::= ('y'|"uy"|'s'|"us"|'l'|'ul'|'u')
number            ::= ('1'|...|'9') ('0'|...|'9')* '.' ('0'|...|'9')+ ('f'|'F')?
                    | ('1'|...|'9') ('0'|...|'9')* num_postfix?
hex_number        ::= '0x' ('0'|...|'9'|'a'|...|'f'|'A'|...|'F')+ num_postfix?
oct_number        ::= '0' ('0'|...|'7')* num_postfix?
boolean           ::= "true" | "false"
word_and_slash    ::= ("./"|"../")? alpha (alpha|'_'|'/')*
word              ::= alpha (alpha | '_')*
annotation        ::= '@' (alpha (alpha | num | '-' | '_' | '[' | ']')* )?
ann               ::= '@' (alpha | '_')*

class_type        ::= word
type              ::= "lambda" ('(' type_list? ')')? (':' type)? '[]'? annotation?
                    | word ('<' type_list '>')? '[]'? annotation?
type_list         ::= type (',' type)*

literal           ::= ("-"|"+")? number | hex_number | oct_number | boolean | "null"
                    | charactor_literal
                    | string_literal | path_literal | buffer_literal | regexp_literal

charactor_literal ::= "'" '\' ('n'|'t'|'r'|'a'|'\'|'0'|.) "'"
                    | "'" [0 - 127] "'"
                    | "'" utf8 "'"
string_expression ::= '{' expression '}'
escape_sequence   ::= '\' ('0'|'n'|'t'|'r'|'a'|'\'|string_expression|.)
string_literal    ::= '"' (not('"'|'\') | escape_sequence)* '"'
path_literal      ::= ("P"|"p") '"' (not('"'|'\') | escape_sequence)* '"'
buffer_literal    ::= ("B"|"b") '"' (not('"'|'\') | escape_sequence)* '"'
regexp_literal    ::= '/' ('\' '\' '{' | '\' string_expression | not "/")* "/"
                      ('g'|'i'|'s'|'m'|'A'|'D'|'U'|'x')*

collection_expression
                  ::= list | equalable_list | sortable_list
                    | array_value | array | equalable_array | sortable_array
                    | hash | tuple

expressions       ::= (expression (',' expression)*)?
expression_pair   ::= expression ":" expression
array_value       ::= '[' expressions ']'
array             ::= "array" '{' expressions '}'
equalable_array   ::= ("equalable_array" | "earray") '{' expressions '}'
sortable_array    ::= ("sortable_array" | "sarray") '{' expressions '}'
list              ::= "list" '{' expressions '}'
equalable_list    ::= ("equalable_list" | "elist") '{' expressions '}'
sortable_list     ::= ("sortable_list" | "slist") '{' expressions '}'
hash              ::= "hash" '{' (expression_pair (',' expression_pair)*)? '}'
tuple             ::= "tuple" '{' expressions '}'

control_expression ::=
                    | normal_block
                    | if_expression | while_expression | for_expression | "break"
                    | throw_expression | try_expression
                    | return_expression | new_expression
                    | "closure" block_object | "lambda" block_object | function
                    | iniherit

normal_block      ::= block
if_expression     ::= "if" "(" expression ")" block
                      ("elif" "(" expression ")" block)*
                      ("else" block)?
while_expression  ::= "while" "(" expression ")" block
for_expression    ::= "for" "(" expression ";" expression ";" expression ")" block
throw_expression  ::= "throw" expression
try_expression    ::= "try" block "catch" params_and_entry_to_lvtable0 block
return_expression ::= "return" expression?
new_expression    ::= "new" type_for_new method_params
block_object      ::= params_and_entry_to_lvtable0 (':' type)? block 
function          ::= "def" word params_and_entry_to_lvtable0 (':' type)? block
iniherit          ::= "inherit" method_params

param             ::= word ":" type
params_list       ::= (param ("," param)*)?
params_and_entry_to_lvtable0
                  ::= "(" params_list ")"
block             ::= "{" (expression ";"?)* "}"
type_for_new      ::= word ('<' type_list '>')? ('[' expression "]")?

assign_expression ::=
                    | word_and_slash ':=' expression
                    | word_and_slash ':' type '=' expression
                    | word_and_slash '=' expression
                    | word_and_slash assign_operator expression
assign_operator   ::= "+="|"-="|"*="|"/="|"%="|"<<="|">>="|"&="|"^="|"|="

method_expression ::=
                    | word_and_slash type '.' word method_params
                    | word_and_slash type '.' word assign_operator expression
                    | word_and_slash type '.' word '==' expression
                    | word_and_slash method_params
                    | word_and_slash command_method_params
                      ("||" word command_method_params|"&&"|";"|"\n")*

method_params     ::= ('(' (expression ann (',' expression ann)*)? ')')?
                      simple_lambda_params?
simple_lambda_params
                  ::= '{' ("|" params_list "|" (':' type)?)? (expression ";"?)* '}'
command_method_params
                  ::= ";" | "\n" | '${' (not '}')* '}'
                    | "$" (alpha|number|'_')* | '\' . | '"' . * '"' | "'" . * "'" *

expression_node   ::= collection_expression | assign_expression | method_expression
                    | literal | word_and_slash | '(' expression ')' | '&' expression

postposition_operator
                  ::= '..' word (method_params|(assign_operator|'==') expression)?
                    | '[' expression "]" ((assign_operator|'==') expression)?
                    | '->' type ('==' expression)?
                    | '++' | '--'
expression_monadic_operator
                  ::= ("++"|"--"|"~"|"!") expression_monadic_operator
                    | expression_node postposition_operator*
expression_implements
                  ::= expression_monadic_operator ("implements" word)*
expression_mult_div
                  ::= expression_implements (("*"|"/"|"%") expression_implements)*
expression_add_sub
                  ::= expression_mult_div (("+"|"-") expression_mult_div)*
expression_shift  ::= expression_add_sub (("<<=" | ">>=") expression_add_sub)*
expression_comparison_operator
                  ::= expression_shift ((">="|"<="|">>"|"<<") expression_shift)*
expression_comparison_equal_operator
                  ::= expression_comparison_operator
                      (("=="|"!=") expression_comparison_operator)*
expression_and    ::= expression_comparison_equal_operator
                      ("&" expression_comparison_equal_operator)*
expression_xor    ::= expression_and ("^" expression_and)*
expression_or     ::= expression_xor ("|" expression_xor)*
expression_and_and_or_or
                  ::= expression_or (("&&"|"||") expression_and_and_or_or)*
expression_conditional_operator
                  ::= expression_and_and_or_or ("?" expression ":" expression)*
expression        ::= expression_conditional_operator
```
