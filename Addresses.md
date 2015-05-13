## Schema and formats

[schema.org PostalAddress](https://schema.org/PostalAddress)

```
"address": {
    "@type": "PostalAddress",
    "addressLocality": "Seattle",
    "addressRegion": "WA",
    "postalCode": "98052",
    "streetAddress": "20341 Whitworth Institute 405 N. Whitworth"
  },
```

[AddressBase CSV formats](http://www.nlpg.org.uk/nlpg/link.htm?nwid=27)

```
UPRN:  i nt
OS_ADDRESS_TOID:  char
RM_UDPRN:  i nt
ORGANISATION_NAME:  char
DEPARTMENT_NAME:  char
PO_BOX_NUMBER:  char
BUILDING_NAME:  char
SUB_BUILDING_NAME:  char
BUILDING_NUMBER:  i nt
DEPENDENT _T HOROUGHFARE_NAME:  char
T HOROUGHFARE_NAME:  char
POST_TOWN:  char
DOUBLE_DEPENDENT_LOCALITY:  char
DEPENDENT_LOCALITY:  char
POSTCODE:  char
POSTCODE_TYPE:  POSTCODE_TYPE_CODE
X_COORDINATE:  float
Y_COORDINATE:  float
RPC:  RPC_CODE
CHANGE_TYPE:  CHANGE_TYPE_CODE
START_DATE:  Date
LAST_UPDATE_DATE:  Date
ENT RY_DAT E:  Date
CLASS:  char
PROCESS_DATE:  Dat
```

[OpenAddresses UK](https://alpha.openaddressesuk.org/developers/docs#publishingapis)

```
{"address":{
    "url":"http://alpha.openaddressesuk.org/addresses/ODK23N",
    "sao":null,
    "pao":"ST JAMES'S HOUSE BPE SOLICITORS",
    "street":{
        "name":{"en":["ST JAMES' SQUARE"],"cy":[]},
        "url":"http://alpha.openaddressesuk.org/streets/77NwRC"
    },
    "locality":{
        "name":{"en":[null],"cy":[]},
        "url":null
    },
    "town":{
        "name":{"en":["CHELTENHAM"],"cy":[]},
        "url":"http://alpha.openaddressesuk.org/towns/pHQiLb"
    },
    "postcode":{
        "name":"GL50 3PR",
        "url":"http://alpha.openaddressesuk.org/postcodes/KmY4vG"
    },
    "provenance":{
        (...)
    }
}}
```

