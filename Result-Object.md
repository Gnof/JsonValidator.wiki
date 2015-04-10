When JsonValidator.validate() is run, calling JsonValidator.getLastValidationDetail() returns a Result Object that is a JsonArray of key / value pairs.
The key is the Json Validation Object used, and the value is the detailed results of the validation.

The detailed result looks something like this:


    {{(validation used)}= 
        {
            validation-result: (true | false),
            validation-details: {has-attribute: (true | false), match-value:(true | false) ...}
        }
    ...
    }

**_Attributes:_**

**validation-result**: is the overall pass / fail of the validation 

**validation-details**: validation result object specific to the validation passed in. The [[validation result object|Validation-Result-Object]] has details on it's own page