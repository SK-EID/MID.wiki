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
|  Distinguished name | Serial Number |  Download | Comment |
|---|---|---|---|
|  ESTEID-2015  | 4548090B879CEF215672ACD3DE6C1B5B  |  [ESTEID-2015](https://www.skidsolutions.eu/upload/files/ESTEID-SK_2015.pem.crt)| Mobile-ID service in Estonia|
|  EID-2016  | 3B803A6B69C12A8C57C55005311BC4DA  |  [EID-2016](https://www.skidsolutions.eu/upload/files/EID-SK_2016.pem.crt)| Mobile-ID service in Estonia |
|  RCSC IssuingCA  | 5773F88261267CEB000000000002  |  [RCSC IssuingCA 2017](https://www.registrucentras.lt/bylos/dokumentai/rcsc/root_certificates.zip ) (Take only 'RCSC IssuingCA.cer' from package)| Mobile-ID service in Lithuania |

# DEMO
## DEMO Parameters
|  Parameter | Value  |
|---|---|
|  BASE URL | https://tsp.demo.sk.ee/mid-api |
|  relyingPartyUUID | 00000000-0000-0000-0000-000000000000 |
|  relyingPartyName | DEMO |
|  API documentation | https://github.com/SK-EID/MID |

## Trusted CA Certificates
|  Distinguished name | Serial Number |  Download | Comment |
|---|---|---|---|
|  TEST of ESTEID-SK 2015  | 1036FD802662E0F75673B22835521BB1  |  [TEST of ESTEID-SK 2015](https://www.sk.ee/upload/files/TEST_of_ESTEID-SK_2015.pem.crt)| Mobile-ID service in Estonia |
|  TEST of EID-SK 2016  | 52408FE64F2BE7D457C56CDF6F1F86B2  |  [TEST of EID-SK 2016](https://www.sk.ee/upload/files/TEST_of_EID-SK_2016.pem.crt)| Mobile-ID service in Estonia |

## Testing
You can use test number for automated testing, available [here](https://github.com/SK-EID/MID/wiki/Test-number-for-automated-testing-in-DEMO)

You can also use your real Mobile-ID in DEMO environment if You previously register the real Mobile-ID certificates in the TEST service database at https://demo.sk.ee/MIDCertsReg/
In this case You also need to add LIVE trusted certificates to trust store.

