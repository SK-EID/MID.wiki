Here you can find credentials for automated testing (authentication or digital signing) in demo environment.

Use these personal codes and phone numbers to get different responses from the service, depending on the usage situation.

* Certificates related to EE test-numbers are issued by TEST of ESTEID-SK 2015, TEST of EID-SK 2016 or TEST of SK ID Solutions EID-Q 2021E certification authority (CA) and LT test-numbers are issued by TEST of EID-SK 2016 or TEST of SK ID Solutions EID-Q 2021E.
## Personal data structure overview that is located on the certificate´s Subject field
* Certificate Data for **EE test-numbers** (serial number is different for each number) issued by "****TEST of ESTEID-SK 2015****"<br>
SERIALNUMBER = PNOEE-60001019906<br>
G = MARY ÄNN<br>
SN = O’CONNEŽ-ŠUSLIK TESTNUMBER<br>
CN = O’CONNEŽ-ŠUSLIK TESTNUMBER,MARY ÄNN,60001019906<br>
* Certificate Data for **EE test-numbers** issued by "****TEST of EID-SK 2016****" or "****TEST of SK ID Solutions EID-Q 2021E****"<br>
SERIALNUMBER = PNOEE-51307149560<br>
G = MARY ÄNN<br>
SN = O’CONNEŽ-ŠUSLIK TESTNUMBER<br>
CN = MARY ÄNN,O’CONNEŽ-ŠUSLIK TESTNUMBER<br>
* ****NB!**** EE Mobile-IDs issued between 12.08.2024-13.11.2024 have the following CN field structure:<br>
CN = O’CONNEŽ-ŠUSLIK TESTNUMBER,MARY ÄNN,60001019906<br>
* Certificate Data for **LT test-numbers** (serial number is different for each number) issued by "****TEST of EID-SK 2016****" or "****TEST of SK ID Solutions EID-Q 2021E****"<br>
SERIALNUMBER = PNOLT-60001019906<br>
G = MARY ÄNN<br>
SN = O’CONNEŽ-ŠUSLIK TESTNUMBER<br>
CN = MARY ÄNN,O’CONNEŽ-ŠUSLIK TESTNUMBER<br>
* ****NB!**** LT Mobile-IDs issued between 01.10.2024-13.11.2024 have the following CN field structure:<br>
CN = O’CONNEŽ-ŠUSLIK TESTNUMBER,MARY ÄNN,60001019906<br>

## Test numbers for automated testing
|  Phone No | Person's ID | C | Description | Expected result | 
|---|---|---|---|---|
| +37269930366<br />+37069930366 | 51307149560<br>60706225732 | EE<br>LT | Mobile-ID has been issued under the certificate chain: "TEST of SK ID Solutions EID-Q 2021E" | OK, when trusting the "TEST of SK ID Solutions EID-Q 2021E" is configured. |
| +37268000769<br />+37258000769 | 60001017869 | EE | Mobile-ID has been issued under the certificate chain: "TEST of EID-SK 2016" | OK, when trusting the "TEST of EID-SK 2016" is configured. |
| +37200000766<br>+37060000666 | 60001019906<br>50001018865 | EE<br>LT | 2 certificate pairs. ECC prime 256v1 and 2K RSA.  Always ECC prime 256v1 certificate is selected for authentication and signing. | OK, async delay 7sec |
| +37200000566|60001018800 | EE | Certificates with new profile (serialNumber contains PNOEE prefix). <br>Removed O and OU fields from subject. <br>New Mobile-ID certificate profile will be active from 05.06.2019 | OK, async delay 5sec |
| +37200000266<br>+37060000266| 60001019939<br>50001018832 | EE<br>LT |  Mobile-ID user has no active certificates | NOT_MID_CLIENT |
| +37207110066<br>+37067110066| 60001019947<br>50001018843 | EE<br>LT |  Sending authentication request to phone failed | DELIVERY_ERROR |
| +37201100266<br>+37061100266| 60001019950<br>50001018854 | EE<br>LT |  User cancelled authentication | USER_CANCELLED |
| +37200000666<br>+37060000766| 60001019961<br>50001018800 | EE<br>LT |  Created signature is not valid | SIGNATURE_HASH_MISMATCH |
| +37201200266<br>+37061200266| 60001019972<br>50001018876 | EE<br>LT |  SIM application error | SIM_ERROR |
| +37213100266<br>+37063100266| 60001019983<br>50001018887 | EE<br>LT |  Phone is not in coverage area | PHONE_ABSENT |
| +37266000266<br>+37066000266| 50001018908<br>50001018908| EE<br>LT |  User does not react  | TIMEOUT |
| +37200001566 | 39901019992 | EE | 1 pair of RSA certificates. | OK, async delay 15sec |
| |||**Some additional numbers for positive flow**|
| ~~+37259100366<br>+37059100366~~ | ~~60001017716<br>60001017716~~ | EE<br>LT | MID user is over 20 years old. | OK, async delay 3sec |
| ~~+37259200366<br>+37059200366~~ | ~~60001017727<br>60001017727~~ | EE<br>LT | MID user is over 20 years old. | OK, async delay 3sec |
| ~~+37259300366<br>+37059300366~~ | ~~60001017738<br>60001017738~~ | EE<br>LT | MID user is over 20 years old. | OK, async delay 3sec |
| ~~+37259400366~~ | ~~60001017749~~ | EE | MID user is over 20 years old. | OK, async delay 3sec |
| ~~+37259500366~~ | ~~60001017754~~ | EE | MID user is over 20 years old. | OK, async delay 3sec |
| ~~+37259600366~~ | ~~60001017760~~ | EE | MID user is over 20 years old. | OK, async delay 3sec |
| ~~+37259700366~~ | ~~60001017771~~ | EE | MID user is over 20 years old. | OK, async delay 3sec |
| ~~+37259800366~~ | ~~60001017782~~ | EE | MID user is over 20 years old. | OK, async delay 3sec |
| ~~+37259900366~~ | ~~60001017793~~ | EE | MID user is over 20 years old. | OK, async delay 3sec |
| ~~+37259000366~~ | ~~60001017705~~ | EE | MID user is over 20 years old. | OK, async delay 3sec |
| +37268100366<br>+37068100366 | 51501017710<br>51501017710| EE<br>LT | MID user is under 18 years old. | OK, async delay 3sec |
| +37268200366<br>+37068200366 | 51501017721<br>51501017721| EE<br>LT | MID user is under 18 years old. | OK, async delay 3sec |
| +37268300366<br>+37068300366 | 51501017732<br>51501017732| EE<br>LT | MID user is under 18 years old. | OK, async delay 3sec |
| +37268400366 | 51501017743 | EE | MID user is under 18 years old. | OK, async delay 3sec |
| +37268500366 | 51501017754 | EE | MID user is under 18 years old. | OK, async delay 3sec |
