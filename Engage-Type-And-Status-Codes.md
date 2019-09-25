## API Result Codes
|Value|Name|Comments|
|-|-|-|
|0|ENGAGE_RESULT_OK||
|-1|ENGAGE_RESULT_INVALID_PARAMETERS|One or more provided parameters are missing or invalid.|
|-2|ENGAGE_RESULT_NOT_INITIALIZED|The Engine has not yet been initialized.|
|-3|ENGAGE_RESULT_ALREADY_INITIALIZED|The Engine has already been initialized.|
|-4|ENGAGE_RESULT_GENERAL_FAILURE|A non-specific error occurred.|

## Licensing Status Codes
|Value|Name|Comments|
|-|-|-|
|0|OK||
|-1|ERR_NULL_ENTITLEMENT_KEY|No entitlement key was provided.|
|-2|ERR_NULL_LICENSE_KEY|No license key was provided.|
|-3|ERR_INVALID_LICENSE_KEY_LEN|No license key was provided or it is invalid.|
|-4|ERR_LICENSE_KEY_VERIFICATION_FAILURE|The license key could not be verified.|
|-5|ERR_ACTIVATION_CODE_VERIFICATION_FAILURE|The activation code could not be verified.|
|-6|ERR_INVALID_EXPIRATION_DATE|The expiration date in the license key and/or activation code is invalid.|
|-7|ERR_GENERAL_FAILURE|A non-specific error occurred.|
|-8|ERR_NOT_INITIALIZED|The licensing subsystem has not yet been initialized.|
|-9|ERR_REQUIRES_ACTIVATION|The license provided requires activation.|

## BLOB JSON Payload Types
|Payload Type|Description|
|-|-|
|0|Undefined|
|1|Application-Defined UTF8 Text|
|2|JSON UTF8 Text|
|3|Application-Defined Binary|
|4|Engage Binary Human Biometrics|

## Human Biometrics Data Series Types
|Type|Value|Range|JSON Object Name|Detail|
|-|-|-|-|-|
|Heart Rate|1|0-255|heartRate|Beats per minute|
|Skin Temperature|2|0-255|skinTemp|Celcius|
|Core Temperature|3|0-255|coreTemp|Celcius|
|Hydration Percentage|4|0-100|hydration|Percentage|
|Blood Oxygenation Percentage|5|0-100|bloodOxygenation|Percentage|
|Fatigue Level|6|0-10|fatigueLevel|0 = low fatigue, 10 = maximum fatigue|
|Task Effectiveness Level|7|0-10|taskEffectiveness|0 = minimal effectiveness, 10 = maximum effectiveness|