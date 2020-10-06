<div id="TOC">

*   [DEMO parameters](#demo-parameters)
*   [LIVE parameters](#live-parameters)

</div>

# LIVE

## LIVE Parameters
|  Parameter | Value  |
|---|---|
|  BASE URL | https://mid.sk.ee/mid-api |

Access to production contact sales@sk.ee

## Trusted CA certificates
|  Distinguished name | Serial Number |  Location  |
|---|---|---|
|  ESTEID-2015  | 45 48 09 0B 87 9C EF 21 56 72 AC D3 DE 6C 1B 5B  |  [ESTEID-2015](https://www.skidsolutions.eu/upload/files/ESTEID-SK_2015.pem.crt)|
|  EID-2016  | 3B 80 3A 6B 69 C1 2A 8C 57 C5 50 05 31 1B C4 DA  |  [EID-2016](https://www.skidsolutions.eu/upload/files/EID-SK_2016.pem.crt)|
|  RCSC IssuingCA 2017  | 57 73 F8 82 61 26 7C EB 00 00 00 00 00 02  |  [RCSC IssuingCA 2017](https://www.registrucentras.lt/bylos/dokumentai/rcsc/root_certificates.zip ) (Take only 'RCSC IssuingCA.cer' from package)|

# DEMO
## DEMO Parameters
|  Parameter | Value  |
|---|---|
|  BASE URL | https://tsp.demo.sk.ee/mid-api |
|  relyingPartyUUID | 00000000-0000-0000-0000-000000000000 |
|  relyingPartyName | DEMO |
|  API documentation | https://github.com/SK-EID/MID |

## Trusted CA Certificates
|  Distinguished name | Serial Number |  Location  |
|---|---|---|
|  TEST of ESTEID-SK 2015  | 10 36 FD 80 26 62 E0 F7 56 73 B2 28 35 52 1B B1  |  [TEST of ESTEID-SK 2015](https://www.sk.ee/upload/files/TEST_of_ESTEID-SK_2015.pem.crt)|
|  TEST of EID-SK 2016  | 52 40 8F E6 4F 2B E7 D4 57 C5 6C DF 6F 1F 86 B2  |  [TEST of EID-SK 2016](https://www.sk.ee/upload/files/TEST_of_EID-SK_2016.pem.crt)|

## Testing
You can use test number for automated testing, available [here](https://github.com/SK-EID/MID/wiki/Test-number-for-automated-testing-in-DEMO)

You can also use your real Mobile-ID in DEMO environment if You previously register the real Mobile-ID certificates in the TEST service database at https://demo.sk.ee/MIDCertsReg/
In this case You also need to add LIVE trusted certificates to trust store.

