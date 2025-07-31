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
|  ESTEID-SK 2015  | 4548090B879CEF215672ACD3DE6C1B5B  |  [ESTEID-SK 2015](https://www.skidsolutions.eu/upload/files/ESTEID-SK_2015.pem.crt)| Mobile-ID service in Estonia|
|  EID-SK 2016  | 3B803A6B69C12A8C57C55005311BC4DA  |  [EID-SK 2016](https://www.skidsolutions.eu/upload/files/EID-SK_2016.pem.crt)| Mobile-ID service in Estonia (issued during 02.07.2022-12.08.2024) and in Lithuania |
|  SK ID Solutions EID-Q 2021E  | 79CB98F10B484AAA615AEEE0235060E3  |  [SK ID Solutions EID-Q 2021E](https://c.sk.ee/EID_Q_2021E.pem.crt)| Mobile-ID service in Estonia (starting from 12.08.2024) and in Lithuania |
|  ~~RCSC IssuingCA~~  | ~~5773F88261267CEB000000000002~~  |  ~~[RCSC IssuingCA 2017](https://www.registrucentras.lt/bylos/dokumentai/rcsc/root_certificates.zip ) (Take only 'RCSC IssuingCA.cer' from package)~~| ~~Mobile-ID service in Lithuania~~ |
|  ~~RCSC IssuingCA-2~~  | ~~2554746f8a1d3379000000000006~~  |  ~~http://csp2.rcsc.lt/aia/RCSC_IssuingCA2.crt (Please copy! This is a direct download link)~~| ~~Mobile-ID service in Lithuania~~ |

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
|  TEST of ESTEID-SK 2015  | 1036FD802662E0F75673B22835521BB1  |  [TEST of ESTEID-SK 2015](https://www.sk.ee/upload/files/TEST_of_ESTEID-SK_2015.pem.crt)| Mobile-ID service for testing in Estonia |
|  TEST of EID-SK 2016  | 52408FE64F2BE7D457C56CDF6F1F86B2  |  [TEST of EID-SK 2016](https://www.sk.ee/upload/files/TEST_of_EID-SK_2016.pem.crt)| Mobile-ID service for testing in Estonia and in Lithuania |
|  TEST of SK ID Solutions EID-Q 2021E  | 53E15D1A7E00C86160F6BA24E44EB3EC  |  [TEST of SK ID Solutions EID-Q 2021E](https://www.skidsolutions.eu/upload/files/TEST_EID-Q_2021E.pem.crt)| Mobile-ID service for testing in Estonia and in Lithuania |
|  tsp.demo.sk.ee  | 02AB877CA4D62DF107368B21F39CD7B6  |  [tsp.demo.sk.ee](https://c.sk.ee/tsp_demo_sk_ee_2025.pem.cer)| TLS certificate |

## Testing
You can use test number for automated testing, available [here](https://github.com/SK-EID/MID/wiki/Test-number-for-automated-testing-in-DEMO)
