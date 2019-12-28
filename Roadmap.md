
* yamextavo_str_ref - [0.1] String reference validator, contains 'min' and 'max' constraints and also 'regexp' constraint
* yamextavo_int_ref - [0.1] Integer reference validator, contains 'min' (<=) and 'max' (>=) constraints
* yamextavo_num_ref - [0.1] Number reference validator, contains 'min' (<=) and 'max' (>=) constraints

* yamextavo_any_ref - [0.2] Checks if any of passed references validators 'str_ref' or 'num_ref' returns true. If yes then the behaviour is the same as the 'any' validator.

    [0.3] Validation should be done based on validators which were defined only for the first reference validator which conditions were satisfied.
    
    [0.4] All reference validators 'yamextavo_ref_req', 'yamextavo_str_ref', 'yamextavo_num_ref', 'yamextavo_any_ref', 'yamextavo_all_ref' etc. should have property 'any_ref_priority'.
        The property would define priority amongst the reference validators which are defined for "any_ref" validator.
        By default, the value should be '0'.
        If the property value is higher then the priority also higher, in case if at least two the references validators should be applied then the validator with higher priority should be chosen.
        In case when priorities are the same then validator should be chosen based on the order.
    
* yamextavo_all_ref - [0.2] Checks if all of passed references validators 'str_ref' or 'num_ref' returns true. If yes then the behaviour is the same as the 'any' validator.

    [0.3] Validation should be done based on all validators which were defined for all reference validators.