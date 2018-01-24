<div id="TOC">

*   [DEMO parameters](#demo-parameters)
*   [Test numbers for automated testing](#test-numbers-for-automated-testing)

</div>

# DEMO
## DEMO Parameters
|  Parameter | Value  |
|---|---|
|  BASE | https://tsp.demo.sk.ee/mid-api |
|  Certificate initiation | BASE/certificate |
|  Certificate status | BASE/certificate/session/:sessionId |
|  Signature session initiation | BASE/signature |
|  Signature status | BASE/signature/session/:sessionId |
|  Authentication session initiation | BASE/authentication |
|  Authentication  status | BASE/authentication/session/:sessionId |

## Test numbers for automated testing
|  phoneNumber | nationalIdentityNumber | Expected result | 
|---|---|---|
| +37000000766 | 60001019906 | OK, async delay 7sec |
| +37000000366 | 60001019928 | NOT_MID_CLIENT (NOT_ACTIVE) |
| +37000000266 | 60001019939 | NOT_MID_CLIENT (REVOKED) |
| +37007110066 | 60001019947 | DELIVERY_ERROR |
| +37001100266 | 60001019950 | USER_CANCELLED |
| +37000000666 | 60001019961 | SIGNATURE_HASH_MISMATCH |
| +37001200266 | 60001019972 | SIM_ERROR |
| +37013100266 | 60001019983 | PHONE_ABSENT |