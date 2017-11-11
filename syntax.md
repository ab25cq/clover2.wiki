# Clover2 構文

拡張BNFで構文を書きます。

```
word_and_slash ::= ('./' | '../')? alpha (alpha | '_' | '/')*
word ::= alpha (alpha | '_')*
simple_lambda_params ::= ('|' params_and_entry_to_lvtable (':' type )?)? block
method_params ::= '(' (expression '@' (alpha | '_')* (',' expression '@' (alpha | '_')*)*)? ')' ('{' simple_lambda_params)?

command_method_params ::= ";" | "\n" | 
        while(1) {

            while(1) {
                if('$') {
                    if('{') {

                        while(1) {
                            if(*info->p == '}') {
                                info->p++;
                                break;
                            }
                            else if(*info->p == '\0') {
                                parser_err_msg(info, "require } to close ${ENV}");
                                info->err_num++;
                                break;
                            }
                            else {
                                sBuf_append_char(&env_name, *info->p);
                                info->p++;
                            }
                        }
                    }
                    else {
                        while(isalnum(*info->p) || *info->p == '_') {
                            sBuf_append_char(&env_name, *info->p);
                            info->p++;
                        }
                    }
                }
                | '\\' .
                | '"'
                | '\'') {
                    info->p++;
                    squort = !squort;
                }
                else if(squort || dquort) {
                    sBuf_append_char(&param, *info->p);
                    info->p++;
                }
                else if(*info->p == ' ' || *info->p == '\t' || *info->p == '\n' || *info->p == ';' || *info->p == '\0' || *info->p == '|' || *info->p == '&') 
                {
                    break;
                }
                else {
                    sBuf_append_char(&param, *info->p);
                    info->p++;
                }
            }

            if(*info->p == '\0' || *info->p == '\n' || *info->p == ';' 
                || *info->p == '|' || *info->p == '&') 
            {
                break;
            }
        }
    }

number ::= ('0'|...|'9')+ '.' ('0'|...|'9')+ ('f' | 'F')?
             | ('0'|...|'9')+ ('y' | 'uy' | 's' | 'us' | 'l' | 'ul' | 'u')?
hex_number ::= '0x' ('0'|...|'9'|'a'|...|'f'|'A'|...|'F')+ ('y' | 'uy' | 's' | 'us' | 'l' | 'ul' | 'u')?
oct_number ::= '0' ('0'|...|'7')* ('y' | 'uy' | 's' | 'us' | 'l' | 'ul' |'u')?

if_expression ::= "(" expression ")" "{" block
                  ("elif" "(" expression ")" "{" block)*
                  ("else" "{" block)?
while_expression ::= "(" expression ")" "{" block
for_expression ::= "(" expression ";" expression ";" expression ")" "{" block
return_expression ::= /* empty */ | expression
new_expression ::= type_for_new method_params
throw_expression ::= expression
param ::= word ":" type
params0 ::= (param ("," param)*)? ")" 
params1 ::= (param ("," param)*)? "|"

params_and_entry_to_lvtable0 ::= params0
params_and_entry_to_lvtable1 ::= params1

try_expression ::= "{" block "catch" "(" params_and_entry_to_lvtable0 "{" block
class_type ::= word
type ::= "lambda" ( '(' (type (',' type)*)? ')' )?
                (':' type)? '[]'? ('@' (alpha (alpha | num | '-' | '_' | '[' | ']')* )?)?
              | word ('<' type (',' type)* '>'
                '[]'? ('@' (alpha (alpha | num | '-' | '_' | '[' | ']')* )?)?
type_for_new ::= word ('<' type (',' type)* '>')? ('[' expression "]")?
assign_operator ::= "+=" expression
                  | "-=" expression
                  | "*=" expression
                  | "/=" expression
                  | "%=" expression
                  | "<<=" expression
                  | ">>=" expression
                  | "&=" expression
                  | "^=" expression
                  | "|=" expression

postposition_operator ::=
  ( '..' word (('(' | '{') method_params | assign_operator | '==' expression )?
  | '[' expression "]" (assign_operator | '==' expression)?
  | '->' type ('==' expression)?
  | '++'
  | '--'
  )*

block_object ::= params_and_entry_to_lvtable0 (':' type)? "{" block 
function ::= word "(" params_and_entry_to_lvtable0 (':' type)? "{" block
normal_block ::= block
array_value ::= ']' | expression (',' expression)* ']'
carray_value ::= '}' | expression (',' expression)* '}'
equalable_carray_value ::= '}' | expression (',' expression)* '}'
sortable_carray_value ::= '}' | expression (',' expression)* '}'
hash_value ::= '}' | expression ":" expression (',' expression ":" expression)* '}'
list_value ::= '}' | expression (',' expression)* '}'
equalable_list_value ::= '}' | expression (',' expression)* '}'
sortable_list_value ::= '}' | expression (',' expression)* '}'
tuple_value ::= '}' | expression (',' expression)* '}'
iniherit ::= method_params
string_expression ::= '{' expression '}'

expression_node ::=
      "-" number
    | "+" number
    | hex_number
    | oct_number
    | get_number_FALSE
    | '"' {not '"' | "\\" .} '"'
    | ("B"|"b") '"' {not '"' | '\\0' | '\\n' | '\\t' | '\\r'  | '\\a' | '\\\\' | string_expression | .} '"'
    | ("P"|"p") '"' {not '"' | '\\0' | '\\n' | '\\t' | '\\r'  | '\\a' | '\\\\' | string_expression | .} '"'
    | "'\\n'"
    | "'\\t'"
    | "'\\r'"
    | "'\\a'"
    | "'\\\\'"
    | "'\\0'"
    | "'\\" . "'"
    | "'" [0 - 127] "'"
    | "'" utf8 "'"
    | '[' array_value
    | '{' normal_block
    | "if" if_expression
    | "while" while_expression
    | "for" for_expression
    | "break"
    | "true"
    | "false"
    | "null"
    | "throw" throw_expression
    | "try" try_expressio
    | "return" return_expression
    | "new" new_expression
    | "closure" '(' block_object
    | "lambda" '(' block_object
    | "def" function
    | "inherit" iniherit
    | "list" '{' list_value
    | ("equalable_list" | "elist") '{' equalable_list_value
    | ("sortable_list" | "slist") '{' sortable_list_value
    | "tuple" '{' tuple_value
    | "hash" '{' hash_value
    | "array" '{' carray_value
    | ("equalable_array" | "earray") '{' equalable_carray_value
    | ("sortable_array" | "sarray" '{' sortable_carray_value
    | word_and_slash ':=' expression
    | word_and_slash ':' type '=' expression
    | word_and_slash '=' expression
    | word_and_slash assign_operator
    | word_and_slash type '.' word method_params
    | word_and_slash type '.' word assign_operator
    | word_and_slash type '.' word '==' expression
    | word_and_slash method_params
    | word_and_slash command_method_params { "||" word command_method_params | "&&" | ";" | "\n" }
    | word_and_slash
    | "/" { "\\{" | "\{" string_expression | not "/" }  "/" {"g" | "i" | "s" | "m" | "A" | "D" | "U" | "x" }
    | '(' expression ")"
    | '&' expression

expression_monadic_operator ::= ("++"|"--"|"~"|"!") expression_monadic_operator
                              | expression_node postposition_operator
expression_implements ::= expression_monadic_operator {"implements" word}
expression_mult_div ::= expression_implements {("*"|"/"|"%") expression_implements}
expression_add_sub ::= expression_mult_div {("+"|"-") expression_mult_div}
expression_shift ::= expression_add_sub {("<<=" | ">>=") expression_add_sub}
expression_comparison_operator ::= expression_shift {(">=" | "<=" | ">>" | "<<") expression_shift}
expression_comparison_equal_operator ::= expression_comparison_operator {("=="|"!=") expression_comparison_operator}
expression_and ::= expression_comparison_equal_operator {"&" expression_comparison_equal_operator}
expression_xor ::= expression_and {"^" expression_and}
expression_or ::= expression_xor {"|" expression_xor}
expression_and_and_or_or ::= expression_or {("&&" | "||") expression_and_and_or_or}
expression_conditional_operator ::= expression_and_and_or_or {"?" expression ":" expression }
expression ::= expression_conditional_operator
```
