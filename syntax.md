# Clover2 構文

拡張BNFで構文を書きます。

```
parse_word_and_slash ::= ('./' | '../')? alpha (alpha | '_' | '/')*
parse_word ::= alpha (alpha | '_')*
parse_simple_lambda_params ::= ('|' parse_params_and_entry_to_lvtable (':' parse_type )?)? parse_block
parse_method_params ::= '(' (expression '@' (alpha | '_')* (',' expression '@' (alpha | '_')*)*)? ')' ('{' parse_simple_lambda_params)?

parse_command_method_params ::= ";" | "\n" | 
        while(1) {

            while(1) {
                if(!squort && *info->p == '$') {
                    info->p++;

                    sBuf env_name;
                    sBuf_init(&env_name);

                    if(*info->p == '{') {
                        info->p++;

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

                    char* env = getenv(env_name.mBuf);

                    if(env) {
                        sBuf_append(&param, env, strlen(env));
                    }

                    MFREE(env_name.mBuf);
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
            skip_spaces(info);

            if(param.mLen > 0) {
                unsigned int node = 0;
                node = sNodeTree_create_string_value(MANAGED param.mBuf, NULL, NULL, 0, info);

                sNodeType* command_class = create_node_type_with_class_name("Command");

                MASSERT(command_class != NULL);

                unsigned int params2[PARAMS_MAX];
                int num_params2 = 1;

                params2[0] = node;

                node = sNodeTree_create_class_method_call(command_class, "expandArg", params2, num_params2, info);

                params[*num_params] = node;
                (*num_params)++;

                if(*num_params >= PARAMS_MAX) {
                    parser_err_msg(info, "overflow parametor number for method call");
                    return FALSE;
                }
            }

            if(*info->p == '\0' || *info->p == '\n' || *info->p == ';' 
                || *info->p == '|' || *info->p == '&') 
            {
                break;
            }
        }
    }

get_number ::= ('0'|...|'9')+ '.' ('0'|...|'9')+ ('f' | 'F')?
             | ('0'|...|'9')+ ('y' | 'uy' | 's' | 'us' | 'l' | 'ul' | 'u')?

get_hex_number ::= '0x' ('0'|...|'9'|'a'|...|'f'|'A'|...|'F')+ ('y' | 'uy' | 's' | 'us' | 'l' | 'ul' | 'u')?
get_oct_number ::= '0' ('0'|...|'7')* ('y' | 'uy' | 's' | 'us' | 'l' | 'ul' |'u')?

if_expression ::= "(" expression ")" "{" parse_block
                  ("elif" "(" expression ")" "{" parse_block)*
                  ("else" "{" parse_block)?
while_expression ::= "(" expression ")" "{" parse_block
for_expression ::= "(" expression ";" expression ";" expression ")" "{" parse_block
return_expression ::= /* empty */ | expression
new_expression ::= parse_type_for_new parse_method_params

throw_expression ::= expression

parse_param ::= parse_word ":" parse_type

parse_params0 ::= (parse_param ("," parse_param)*)? ")" 
parse_params1 ::= (parse_param ("," parse_param)*)? "|"

parse_params_and_entry_to_lvtable0 ::= parse_params0
parse_params_and_entry_to_lvtable1 ::= parse_params1

try_expression ::= "{" parse_block "catch" "(" parse_params_and_entry_to_lvtable0 "{" parse_block
parse_class_type ::= parse_word
parse_type ::= "lambda" ( '(' (parse_type (',' parse_type)*)? ')' )?
                (':' parse_type)? '[]'? ('@' (alpha (alpha | num | '-' | '_' | '[' | ']')* )?)?
              | parse_word ('<' parse_type (',' parse_type)* '>'
                '[]'? ('@' (alpha (alpha | num | '-' | '_' | '[' | ']')* )?)?
parse_type_for_new ::= parse_word ('<' parse_type (',' parse_type)* '>')? ('[' expression "]")?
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


    while(*info->p) {
        /// call method or access field ///
        if(*info->p == '.' && *(info->p+1) != '.') {
            info->p++;
            skip_spaces_and_lf(info);

            if(info->get_type_for_interpreter && *info->p == '\0') {
                return TRUE;
            }

            if(isalpha(*info->p)) {
                char buf[METHOD_NAME_MAX];

                if(!parse_word(buf, METHOD_NAME_MAX, info, TRUE, FALSE)) {
                    return FALSE;
                }
                skip_spaces_and_lf(info);

                if(info->get_type_for_interpreter && *info->p == '\0') {
                    return TRUE;
                }

                /// call methods ///
                if(*info->p == '(' || *info->p == '{') {
                    unsigned int params[PARAMS_MAX];
                    int num_params = 0;

                    if(!parse_method_params(&num_params, params, info)) {
                        return FALSE;
                    }

                    *node = sNodeTree_create_method_call(*node, buf, params, num_params, *num_method_chains, info);
                    max_method_chains_node[*num_method_chains] = *node;

                    (*num_method_chains)++;

                    if(*num_method_chains >= METHOD_CHAIN_MAX) {
                        parser_err_msg(info, "overflow method chain");
                        return FALSE;
                    }
                }
                /// access fields ///
                else {
                    if(is_assign_operator(info)) {
                        unsigned int node2 = clone_node(*node);
                        unsigned int node3 = clone_node(*node);

                        /// load field ///
                        *node = sNodeTree_create_fields(buf, node2, info);

                        /// go 
                        if(!assign_operator(node, info)) {
                            return FALSE;
                        }

                        *node = sNodeTree_create_assign_field(buf, node3, *node, info);
                    }
                    else if(*info->p == '=' && *(info->p +1) != '=') {
                        info->p++;
                        skip_spaces_and_lf(info);

                        unsigned int right_node = 0;

                        if(!expression(&right_node, info)) {
                            return FALSE;
                        }

                        if(right_node == 0) {
                            parser_err_msg(info, "Require right value");
                            info->err_num++;

                            *node = 0;
                        }
                        else {
                            *node = sNodeTree_create_assign_field(buf, *node, right_node, info);
                        }
                    }
                    else {
                        *node = sNodeTree_create_fields(buf, *node, info);
                    }
                }
            }
            else {
                parser_err_msg(info, "require method name or field name after .");
                info->err_num++;
                *node = 0;
                break;
            }
        }
        /// access element ///
        else if(*info->p == '[') {
            info->p++;
            skip_spaces_and_lf(info);

            unsigned int index_node = 0;

            if(!expression(&index_node, info)) {
                return FALSE;
            }

            if(index_node == 0) {
                parser_err_msg(info, "Require index value");
                info->err_num++;

                *node = 0;
            }
            else {
                expect_next_character_with_one_forward("]", info);

                if(is_assign_operator(info)) {
                    unsigned int node2 = clone_node(*node);
                    unsigned int index_node2 = clone_node(index_node);

                    /// load field ///
                    *node = sNodeTree_create_load_array_element(*node, index_node, info);

                    /// go 
                    if(!assign_operator(node, info)) {
                        return FALSE;
                    }

                    *node = sNodeTree_create_store_array_element(node2, index_node2, *node, info);
                }
                else if(*info->p == '=' && *(info->p+1) != '=') {
                    info->p++;
                    skip_spaces_and_lf(info);

                    unsigned int right_node = 0;

                    if(!expression(&right_node, info)) {
                        return FALSE;
                    }

                    if(right_node == 0) {
                        parser_err_msg(info, "Require right value");
                        info->err_num++;

                        *node = 0;
                    }
                    else {
                        *node = sNodeTree_create_store_array_element(*node, index_node, right_node, info);
                    }
                }
                else {
                    *node = sNodeTree_create_load_array_element(*node, index_node, info);
                }
            }
        }
        /// get value from pointer ///
        else if(*info->p == '-' && *(info->p+1) == '>')
        {
            info->p+=2;
            skip_spaces_and_lf(info);

            sNodeType* node_type = NULL;

            if(!parse_type(&node_type, info)) {
                return FALSE;
            }

            if(node_type == NULL) {
                parser_err_msg(info, "require a type for the pointer value");
                info->err_num++;
                *node = 0;
                return TRUE;
            }

            if(*info->p == '=' && *(info->p + 1) != '=') {
                info->p++;
                skip_spaces_and_lf(info);

                unsigned int right_node = 0;

                if(!expression(&right_node, info)) {
                    return FALSE;
                }

                if(right_node == 0) {
                    parser_err_msg(info, "Require right value");
                    info->err_num++;

                    *node = 0;
                }
                else {
                    *node = sNodeTree_create_store_value_to_pointer(*node, node_type, right_node, info);
                }
            }
            else {
                *node = sNodeTree_create_load_value_from_pointer(*node, node_type, info);
            }
        }
        else if(*info->p == '+' && *(info->p+1) == '+') {
            info->p+=2;
            skip_spaces_and_lf(info);

            *node = sNodeTree_create_increment_operand(*node, info);
        }
        else if(*info->p == '-' && *(info->p+1) == '-') {
            info->p+=2;
            skip_spaces_and_lf(info);

            *node = sNodeTree_create_decrement_operand(*node, info);
        }
        else {
            break;
        }
    }

    return TRUE;
}

static BOOL parse_block_object(unsigned int* node, sParserInfo* info, BOOL lambda)
{
    sParserParam params[PARAMS_MAX];
    int num_params = 0;

    /// parse_params ///
    sVarTable* new_table = NULL;

    if(lambda) {
        if(!parse_params_and_entry_to_lvtable(params, &num_params, info, &new_table, NULL, 0)) {
            return FALSE;
        }
    }
    else {
        if(!parse_params_and_entry_to_lvtable(params, &num_params, info, &new_table, info->lv_table, 0)) {
            return FALSE;
        }
    }

    sNodeType* result_type = NULL;
    BOOL omit_result_type = FALSE;
    if(*info->p == ':') {
        info->p++;
        skip_spaces_and_lf(info);

        if(!parse_type(&result_type, info)) {
            return FALSE;
        }
    }
    else {
        result_type = create_node_type_with_class_name("Null");
        omit_result_type = TRUE;
    }

    expect_next_character_with_one_forward("{", info);

    sNodeBlock* node_block = NULL;
    if(!parse_block(ALLOC &node_block, info, new_table, TRUE)) {
        return FALSE;
    }

    *node = sNodeTree_create_block_object(params, num_params, result_type, MANAGED node_block, lambda, info, omit_result_type, FALSE, NULL);

    return TRUE;
}

parse_function ::=
{
    /// function name ///
    char fun_name[VAR_NAME_MAX];

    if(!parse_word(fun_name, VAR_NAME_MAX, info, TRUE, FALSE)) {
        return FALSE;
    }

    expect_next_character_with_one_forward("(", info);

    sNodeType* node_type = NULL;
    check_already_added_variable(info->lv_table, fun_name, info);
    add_variable_to_table(info->lv_table, fun_name, node_type);

    /// params ///
    sParserParam params[PARAMS_MAX];
    int num_params = 0;

    /// parse_params ///
    sVarTable* new_table = NULL;

    if(!parse_params_and_entry_to_lvtable(params, &num_params, info, &new_table, info->lv_table, 0)) {
        return FALSE;
    }

    sNodeType* result_type = NULL;
    if(*info->p == ':') {
        info->p++;
        skip_spaces_and_lf(info);

        if(!parse_type(&result_type, info)) {
            return FALSE;
        }
    }
    else {
        result_type = create_node_type_with_class_name("Null");
    }

    expect_next_character_with_one_forward("{", info);

    sNodeBlock* node_block = NULL;
    if(!parse_block(ALLOC &node_block, info, new_table, TRUE)) {
        return FALSE;
    }

    *node = sNodeTree_create_function(fun_name, params, num_params, result_type, MANAGED node_block, lambda, info);

    return TRUE;
}

parse_normal_block ::= parse_block

parse_array_value ::= ']' | expression (',' expression)* ']'
parse_carray_value ::= '}' | expression (',' expression)* '}'
parse_equalable_carray_value ::= '}' | expression (',' expression)* '}'
parse_sortable_carray_value ::= '}' | expression (',' expression)* '}'
parse_hash_value ::= '}' | expression ":" expression (',' expression ":" expression)* '}'
parse_list_value ::= '}' | expression (',' expression)* '}'
parse_equalable_list_value ::= '}' | expression (',' expression)* '}'
parse_sortable_list_value ::= '}' | expression (',' expression)* '}'
parse_tuple_value ::= '}' | expression (',' expression)* '}'
parse_iniherit ::= parse_method_params

static BOOL parse_string_expression(unsigned int* string_expressions, int* string_expression_offsets, int* num_string_expression, sBuf* value, sParserInfo* info)
{
    sBuf expression_str;
    sBuf_init(&expression_str);

    int nest = 0;

    while(*info->p) {
        if(*info->p == '{') {
            sBuf_append_char(&expression_str, *info->p);
            info->p++;

            nest++;
        }
        else if(*info->p == '}') {
            if(nest == 0) {
                info->p++;
                break;
            }
            else {
                sBuf_append_char(&expression_str, *info->p);
                info->p++;

                nest--;
            }
        }
        else {
            sBuf_append_char(&expression_str, *info->p);
            info->p++;
        }
    }

    sParserInfo info2;

    memset(&info2, 0, sizeof(sParserInfo));

    info2.p = expression_str.mBuf;
    info2.sname = "string expression";
    info2.sline = 1;
    info2.lv_table = info->lv_table;
    info2.parse_phase = info->parse_phase;
    info2.klass = info->klass;
    info2.generics_info = info->generics_info;
    info2.cinfo = info->cinfo;
    info2.included_source = info->included_source;
    info2.get_type_for_interpreter = info->get_type_for_interpreter;
    info2.exist_block_object_err = FALSE;

    unsigned int node = 0;
    if(!expression(&node, &info2)) {
        MFREE(expression_str.mBuf);
        return FALSE;
    }

    string_expressions[*num_string_expression] = node;
    string_expression_offsets[*num_string_expression] = value->mLen;

    (*num_string_expression)++;

    if(*num_string_expression >= STRING_EXPRESSION_MAX) {
        parser_err_msg(info, "overflow string expression number");
        MFREE(expression_str.mBuf);
        return FALSE;
    }

expression_node ::= "-" get_number_TRUE
                  | "+" get_number_FALSE
                  | "0x" get_hex_number
                  | "0" get_oct_number
                  | get_number_FALSE
                  | '"' {not '"' | "\\" .} '"'
                  | ("B"|"b") '"' {not '"' | '\\0' | '\\n' | '\\t' | '\\r'  | '\\a' | '\\\\' | parse_string_expression | .} '"'

    else if((*info->p == 'P' || *info->p == 'p') && *(info->p+1) == '"') {
        info->p+=2;

        sBuf value;
        sBuf_init(&value);

        unsigned int string_expressions[STRING_EXPRESSION_MAX];
        memset(string_expressions, 0, sizeof(unsigned int)*STRING_EXPRESSION_MAX);

        int string_expression_offsets[STRING_EXPRESSION_MAX];
        memset(string_expression_offsets, 0, sizeof(int)*STRING_EXPRESSION_MAX);

        int num_string_expression = 0;

        while(1) {
            if(*info->p == '"') {
                info->p++;
                break;
            }
            else if(*info->p == '\\') {
                info->p++;
                switch(*info->p) {
                    case '0':
                        sBuf_append_char(&value, '\0');
                        info->p++;
                        break;

                    case '{':
                        info->p++;

                        /// string expression ///
                        if(!parse_string_expression(string_expressions, string_expression_offsets, &num_string_expression, &value, info)) 
                        {
                            MFREE(value.mBuf);
                            return FALSE;
                        }
                        break;

                    case 'n':
                        sBuf_append_char(&value, '\n');
                        info->p++;
                        break;

                    case 't':
                        sBuf_append_char(&value, '\t');
                        info->p++;
                        break;

                    case 'r':
                        sBuf_append_char(&value, '\r');
                        info->p++;
                        break;

                    case 'a':
                        sBuf_append_char(&value, '\a');
                        info->p++;
                        break;

                    case '\\':
                        sBuf_append_char(&value, '\\');
                        info->p++;
                        break;

                    default:
                        sBuf_append_char(&value, *info->p);
                        info->p++;
                        break;
                }
            }
            else if(*info->p == '\0') {
                parser_err_msg(info, "close \" to make string buffer value");
                return FALSE;
            }
            else {
                if(*info->p == '\n') info->sline++;

                sBuf_append_char(&value, *info->p);
                info->p++;
            }
        }

        skip_spaces_and_lf(info);

        *node = sNodeTree_create_path_value(MANAGED value.mBuf, value.mLen, string_expressions, string_expression_offsets, num_string_expression, info);
    }
    | "'\\n'"
    | "'\\t'"
    | "'\\r'"
    | "'\\a'"
    | "'\\\\'"
    | "'\\0'"
    | "'\\" . "'"
    | "'" [0 - 127] "'"
    | "'" utf8 "'"
    | '[' parse_array_value
    | '{' parse_normal_block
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
    | "closure" '(' parse_block_object
    | "lambda" '(' parse_block_object
    | "def" parse_function
    | "inherit" parse_iniherit
    | "list" '{' parse_list_value
    | ("equalable_list" | "elist") '{' parse_equalable_list_value
    | ("sortable_list" | "slist") '{' parse_sortable_list_value
    | "tuple" '{' parse_tuple_value
    | "hash" '{' parse_hash_value
    | "array" '{' parse_carray_value
    | ("equalable_array" | "earray") '{' parse_equalable_carray_value
    | ("sortable_array" | "sarray" '{' parse_sortable_carray_value
    | parse_word_and_slash ':=' expression
    | parse_word_and_slash ':' parse_type '=' expression
    | parse_word_and_slash '=' expression
    | parse_word_and_slash assign_operator
    | parse_word_and_slash parse_type '.' parse_word parse_method_params
    | parse_word_and_slash parse_type '.' parse_word assign_operator
    | parse_word_and_slash parse_type '.' parse_word '==' expression
    | parse_word_and_slash parse_method_params
    | parse_word_and_slash parse_command_method_params { "||" parse_word parse_command_method_params | "&&" | ";" | "\n" }
    | parse_word_and_slash
    | "/" { "\\{" | "\{" parse_string_expression | not "/" }  "/" {"g" | "i" | "s" | "m" | "A" | "D" | "U" | "x" }
    | '(' expression ")"
    | '&' expression

expression_monadic_operator ::= ("++"|"--"|"~"|"!") expression_monadic_operator
                              | expression_node postposition_operator
expression_implements ::= expression_monadic_operator {"implements" parse_word}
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
