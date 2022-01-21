# Module

`load mint.operator`


This module provides functions to perform operator calls.


# Functions

* [add_operator](#add_operator)
* [and_operator](#and_operator)
* [band_operator](#band_operator)
* [bor_operator](#bor_operator)
* [call_member_operator](#call_member_operator)
* [call_operator](#call_operator)
* [compl_operator](#compl_operator)
* [copy_operator](#copy_operator)
* [div_operator](#div_operator)
* [eq_operator](#eq_operator)
* [exclusive_range_operator](#exclusive_range_operator)
* [ge_operator](#ge_operator)
* [gt_operator](#gt_operator)
* [hash_key_compare_operator](#hash_key_compare_operator)
* [in_operator](#in_operator)
* [inclusive_range_operator](#inclusive_range_operator)
* [is_operator](#is_operator)
* [le_operator](#le_operator)
* [lt_operator](#lt_operator)
* [membersof_operator](#membersof_operator)
* [mod_operator](#mod_operator)
* [move_operator](#move_operator)
* [mul_operator](#mul_operator)
* [ne_operator](#ne_operator)
* [neg_operator](#neg_operator)
* [not_operator](#not_operator)
* [or_operator](#or_operator)
* [pos_operator](#pos_operator)
* [post_dec_operator](#post_dec_operator)
* [post_inc_operator](#post_inc_operator)
* [pow_operator](#pow_operator)
* [pre_dec_operator](#pre_dec_operator)
* [pre_inc_operator](#pre_inc_operator)
* [shift_left_operator](#shift_left_operator)
* [shift_right_operator](#shift_right_operator)
* [sub_operator](#sub_operator)
* [subscript_move_operator](#subscript_move_operator)
* [subscript_operator](#subscript_operator)
* [typeof_operator](#typeof_operator)
* [xor_operator](#xor_operator)

# Descriptions

## add_operator

`def (left, right)`


Returns the result of the `+` operator applied to `left` and `right` .


## and_operator

`def (left, right)`


Returns the result of the `&&` operator applied to `left` and `right` .


## band_operator

`def (left, right)`


Returns the result of the `&` operator applied to `left` and `right` .


## bor_operator

`def (left, right)`


Returns the result of the `|` operator applied to `left` and `right` .


## call_member_operator

`def (object, member, ...)`


Returns the result of the `()` operator applied to `member` member of `object`
as a member call. The `member` parameter can either be a member name of a
member function of `object` . Extra arguments will be passed to the operator.


## call_operator

`def (func, ...)`


Returns the result of the `()` operator applied to `func` . Extra arguments
will be passed to the operator.


## compl_operator

`def (value)`


Returns the result of the `~` operator applied to `value` .


## copy_operator

`def (left, right)`


Returns the result of the `:=` operator applied to `left` and `right` .


## div_operator

`def (left, right)`


Returns the result of the `/` operator applied to `left` and `right` .


## eq_operator

`def (left, right)`


Returns the result of the `==` operator applied to `left` and `right` .


## exclusive_range_operator

`def (left, right)`


Returns the result of the `...` operator applied to `left` and `right` .


## ge_operator

`def (left, right)`


Returns the result of the `>=` operator applied to `left` and `right` .


## gt_operator

`def (left, right)`


Returns the result of the `>` operator applied to `left` and `right` .


## hash_key_compare_operator

`def (left, right)`


Returns the priority of the hash of `left` on the hash of `right` .


## in_operator

`def (range)`


Returns an iterator on the elements provided by the `in` operator applied to
`range` .


`def (range, value)`


Returns the result of the `in` operator applied to `range` to search for `value` .


## inclusive_range_operator

`def (left, right)`


Returns the result of the `..` operator applied to `left` and `right` .


## is_operator

`def (left, right)`


Returns the result of the `is` operator applied to `left` and `right` .


## le_operator

`def (left, right)`


Returns the result of the `<=` operator applied to `left` and `right` .


## lt_operator

`def (left, right)`


Returns the result of the `<` operator applied to `left` and `right` .


## membersof_operator

`def (value)`


Returns the result of the `membersof` operator applied to `value` .


## mod_operator

`def (left, right)`


Returns the result of the `%` operator applied to `left` and `right` .


## move_operator

`def (left, right)`


Returns the result of the `=` operator applied to `left` and `right` .


## mul_operator

`def (left, right)`


Returns the result of the `*` operator applied to `left` and `right` .


## ne_operator

`def (left, right)`


Returns the result of the `!=` operator applied to `left` and `right` .


## neg_operator

`def (value)`


Returns the result of the `-` operator applied to `value` .


## not_operator

`def (value)`


Returns the result of the `!` operator applied to `value` .


## or_operator

`def (left, right)`


Returns the result of the `||` operator applied to `left` and `right` .


## pos_operator

`def (value)`


Returns the result of the `+` operator applied to `value` .


## post_dec_operator

`def (value)`


Returns the result of the sufix `--` operator applied to `value` .


## post_inc_operator

`def (value)`


Returns the result of the sufix `++` operator applied to `value` .


## pow_operator

`def (left, right)`


Returns the result of the `**` operator applied to `left` and `right` .


## pre_dec_operator

`def (value)`


Returns the result of the prefix `--` operator applied to `value` .


## pre_inc_operator

`def (value)`


Returns the result of the prefix `++` operator applied to `value` .


## shift_left_operator

`def (left, right)`


Returns the result of the `<<` operator applied to `left` and `right` .


## shift_right_operator

`def (left, right)`


Returns the result of the `>>` operator applied to `left` and `right` .


## sub_operator

`def (left, right)`


Returns the result of the `-` operator applied to `left` and `right` .


## subscript_move_operator

`def (container, index, value)`


Returns the result of the `[]=` operator applied to `container` with the given
`index` to set the element to `value` .


## subscript_operator

`def (container, index)`


Returns the result of the `[]` operator applied to `container` with the given
`index` .


## typeof_operator

`def (value)`


Returns the result of the `typeof` operator applied to `value` .


## xor_operator

`def (left, right)`


Returns the result of the `^` operator applied to `left` and `right` .


