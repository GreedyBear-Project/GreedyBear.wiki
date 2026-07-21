<!-- Generator: Widdershins v4.0.1 -->

<h1 id="greedybear-api">GreedyBear API v3.5.1</h1>

> Scroll down for code samples, example requests and responses. Select a language for code samples from the tabs above or the mobile navigation menu.

Threat intelligence feeds and IOC enrichment extracted from T-Pot or injected by other sources. Some feed endpoints are public; others like advanced filtering, ASN aggregation and share-token management require authentication via the `Token` header.

# Authentication

* API Key (tokenAuth)
    - Parameter Name: **Authorization**, in: header. Durin token auth. Use header `Authorization: Token <key>`.

<h1 id="greedybear-api-feeds">Feeds</h1>

Public and authenticated threat intelligence feeds.

## Public feed (path-parameter form)

<a id="opIdfeeds_._retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/feeds/{feed_type}/{attack_type}/{prioritize}.{format_} \
  -H 'Accept: application/json'

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/api/feeds/{feed_type}/{attack_type}/{prioritize}.{format_}', headers = headers)

print(r.json())

```

`GET /api/feeds/{feed_type}/{attack_type}/{prioritize}.{format_}`

Public threat feed addressed through the URL path.

<h3 id="public-feed-(path-parameter-form)-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|feed_type|path|string|true|none|
|attack_type|path|string|true|none|
|prioritize|path|string|true|none|
|format_|path|string|true|none|
|ioc_type|query|string|false|Restrict to IPs, domains, or both.|
|ordering|query|string|false|Override the preset ordering, e.g. `-attack_count`.|
|include_mass_scanners|query|boolean|false|Include IOCs flagged as mass scanners.|
|include_tor_exit_nodes|query|boolean|false|Include IOCs that are Tor exit nodes.|

#### Detailed descriptions

**ioc_type**: Restrict to IPs, domains, or both.

* `ip` - ip
* `domain` - domain
* `all` - all

#### Enumerated Values

|Parameter|Value|
|---|---|
|ioc_type|ip|
|ioc_type|domain|
|ioc_type|all|

> Example responses

> 200 Response

```json
{
  "license": "string",
  "iocs": [
    {
      "feed_type": [
        "string"
      ],
      "value": "string",
      "scanner": true,
      "payload_request": true,
      "first_seen": "2019-08-24",
      "last_seen": "2019-08-24",
      "attack_count": 1,
      "interaction_count": 1,
      "ip_reputation": "string",
      "asn": 1,
      "destination_port_count": 0,
      "login_attempts": 0,
      "recurrence_probability": 1,
      "expected_interactions": 0.1,
      "attacker_country": "string",
      "attacker_country_code": "st",
      "tags": [
        {
          "key": "string",
          "value": "string",
          "source": "string"
        }
      ]
    }
  ]
}
```

```
{"license":"string","iocs":[{"feed_type":["string"],"value":"string","scanner":true,"payload_request":true,"first_seen":"2019-08-24","last_seen":"2019-08-24","attack_count":1,"interaction_count":1,"ip_reputation":"string","asn":1,"destination_port_count":0,"login_attempts":0,"recurrence_probability":1,"expected_interactions":0.1,"attacker_country":"string","attacker_country_code":"st","tags":[{"key":"string","value":"string","source":"string"}]}]}
```

<h3 id="public-feed-(path-parameter-form)-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[SimpleFeedEnvelope](#schemasimplefeedenvelope)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Invalid feed parameters.|None|
|429|[Too Many Requests](https://tools.ietf.org/html/rfc6585#section-4)|Rate limit exceeded.|None|

<aside class="success">
This operation does not require authentication
</aside>

## Public paginated feed

<a id="opIdfeeds_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/feeds/ \
  -H 'Accept: application/json'

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/api/feeds/', headers = headers)

print(r.json())

```

`GET /api/feeds/`

Public query-parameter feed, always paginated and always JSON.

<h3 id="public-paginated-feed-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|feed_type|query|string|false|Honeypot name (e.g. `cowrie`), a comma-separated list, or `all`.|
|attack_type|query|string|false|Restrict to scanners, payload requests, or both.|
|ioc_type|query|string|false|Restrict to IPs, domains, or both.|
|ordering|query|string|false|Override the preset ordering, e.g. `-attack_count`.|
|format|query|string|false|Output representation.|
|prioritize|query|string|false|Preset selecting the age window, minimum days seen and default ordering.|
|include_mass_scanners|query|boolean|false|Include IOCs flagged as mass scanners.|
|include_tor_exit_nodes|query|boolean|false|Include IOCs that are Tor exit nodes.|
|page|query|integer|false|1-based page number. Only meaningful when the response is paginated.|

#### Detailed descriptions

**attack_type**: Restrict to scanners, payload requests, or both.

* `scanner` - scanner
* `payload_request` - payload_request
* `all` - all

**ioc_type**: Restrict to IPs, domains, or both.

* `ip` - ip
* `domain` - domain
* `all` - all

**format**: Output representation.

* `csv` - csv
* `json` - json
* `txt` - txt
* `stix21` - stix21
* `ndjson` - ndjson

**prioritize**: Preset selecting the age window, minimum days seen and default ordering.

* `recent` - recent
* `persistent` - persistent
* `likely_to_recur` - likely_to_recur
* `most_expected_hits` - most_expected_hits

#### Enumerated Values

|Parameter|Value|
|---|---|
|attack_type|scanner|
|attack_type|payload_request|
|attack_type|all|
|ioc_type|ip|
|ioc_type|domain|
|ioc_type|all|
|format|csv|
|format|json|
|format|txt|
|format|stix21|
|format|ndjson|
|prioritize|recent|
|prioritize|persistent|
|prioritize|likely_to_recur|
|prioritize|most_expected_hits|

> Example responses

> 200 Response

```json
{
  "count": 0,
  "total_pages": 0,
  "results": {
    "license": "string",
    "iocs": [
      {
        "feed_type": [
          "string"
        ],
        "value": "string",
        "scanner": true,
        "payload_request": true,
        "first_seen": "2019-08-24",
        "last_seen": "2019-08-24",
        "attack_count": 1,
        "interaction_count": 1,
        "ip_reputation": "string",
        "asn": 1,
        "destination_port_count": 0,
        "login_attempts": 0,
        "recurrence_probability": 1,
        "expected_interactions": 0.1,
        "attacker_country": "string",
        "attacker_country_code": "st",
        "tags": [
          {
            "key": "string",
            "value": "string",
            "source": "string"
          }
        ]
      }
    ]
  }
}
```

```
{"count":0,"total_pages":0,"results":{"license":"string","iocs":[{"feed_type":["string"],"value":"string","scanner":true,"payload_request":true,"first_seen":"2019-08-24","last_seen":"2019-08-24","attack_count":1,"interaction_count":1,"ip_reputation":"string","asn":1,"destination_port_count":0,"login_attempts":0,"recurrence_probability":1,"expected_interactions":0.1,"attacker_country":"string","attacker_country_code":"st","tags":[{"key":"string","value":"string","source":"string"}]}]}}
```

<h3 id="public-paginated-feed-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[PaginatedSimpleFeed](#schemapaginatedsimplefeed)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Invalid feed parameters.|None|
|429|[Too Many Requests](https://tools.ietf.org/html/rfc6585#section-4)|Rate limit exceeded.|None|

<aside class="success">
This operation does not require authentication
</aside>

## Authenticated advanced feed

<a id="opIdfeeds_advanced_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/feeds/advanced/ \
  -H 'Accept: application/json' \
  -H 'Authorization: API_KEY'

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'API_KEY'
}

r = requests.get('/api/feeds/advanced/', headers = headers)

print(r.json())

```

`GET /api/feeds/advanced/`

Authenticated feed with the full set of filtering, scoring and credential parameters and optional pagination.

<h3 id="authenticated-advanced-feed-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|feed_type|query|string|false|Honeypot name (e.g. `cowrie`), a comma-separated list, or `all`.|
|attack_type|query|string|false|Restrict to scanners, payload requests, or both.|
|ioc_type|query|string|false|Restrict to IPs, domains, or both.|
|ordering|query|string|false|IOC field to order by; prefix with `-` for descending (e.g. `-last_seen`).|
|format|query|string|false|Output representation.|
|max_age|query|integer|false|Maximum age in days since an IOC was last seen. Ignored when `start_date` or `end_date` is given.|
|min_days_seen|query|integer|false|Minimum distinct days an IOC has been seen.|
|feed_size|query|integer|false|Maximum number of IOCs to return.|
|include_reputation|query|array[string]|false|`;`-separated reputations to include.|
|exclude_reputation|query|array[string]|false|`;`-separated reputations to exclude.|
|verbose|query|boolean|false|Include extended per-IOC fields in JSON output.|
|paginate|query|boolean|false|Paginate the response (forces JSON output).|
|min_credential_count|query|integer|false|Only IOCs with at least this many associated credentials.|
|max_credential_count|query|integer|false|Only IOCs with at most this many associated credentials.|
|asn|query|integer|false|Filter by autonomous system number.|
|min_score|query|number(double)|false|Minimum recurrence probability between 0 and 1.|
|min_expected_interactions|query|number(double)|false|Minimum expected interactions.|
|port|query|integer|false|Filter by attacked destination port.|
|start_date|query|string(date)|false|Only IOCs last seen on or after this date (YYYY-MM-DD).|
|end_date|query|string(date)|false|Only IOCs last seen on or before this date (YYYY-MM-DD).|
|tag_key|query|string|false|Filter by tag key (case-insensitive exact match).|
|tag_value|query|string|false|Filter by tag value.|
|country_code|query|string|false|Filter by 2-letter attacker country code.|
|page|query|integer|false|1-based page number. Only meaningful when the response is paginated.|

#### Detailed descriptions

**attack_type**: Restrict to scanners, payload requests, or both.

* `scanner` - scanner
* `payload_request` - payload_request
* `all` - all

**ioc_type**: Restrict to IPs, domains, or both.

* `ip` - ip
* `domain` - domain
* `all` - all

**format**: Output representation.

* `csv` - csv
* `json` - json
* `txt` - txt
* `stix21` - stix21
* `ndjson` - ndjson

#### Enumerated Values

|Parameter|Value|
|---|---|
|attack_type|scanner|
|attack_type|payload_request|
|attack_type|all|
|ioc_type|ip|
|ioc_type|domain|
|ioc_type|all|
|format|csv|
|format|json|
|format|txt|
|format|stix21|
|format|ndjson|

> Example responses

> 200 Response

```json
{
  "license": "string",
  "iocs": [
    {
      "feed_type": [
        "string"
      ],
      "value": "string",
      "scanner": true,
      "payload_request": true,
      "first_seen": "2019-08-24",
      "last_seen": "2019-08-24",
      "attack_count": 1,
      "interaction_count": 1,
      "ip_reputation": "string",
      "asn": 1,
      "destination_port_count": 0,
      "login_attempts": 0,
      "recurrence_probability": 1,
      "expected_interactions": 0.1,
      "attacker_country": "string",
      "attacker_country_code": "st",
      "tags": [
        {
          "key": "string",
          "value": "string",
          "source": "string"
        }
      ],
      "credential_count": 0,
      "sensors": [
        {
          "address": "string",
          "label": "string"
        }
      ],
      "firehol_categories": [
        "string"
      ],
      "destination_ports": [
        1
      ],
      "days_seen": [
        "2019-08-24"
      ]
    }
  ]
}
```

```
{"license":"string","iocs":[{"feed_type":["string"],"value":"string","scanner":true,"payload_request":true,"first_seen":"2019-08-24","last_seen":"2019-08-24","attack_count":1,"interaction_count":1,"ip_reputation":"string","asn":1,"destination_port_count":0,"login_attempts":0,"recurrence_probability":1,"expected_interactions":0.1,"attacker_country":"string","attacker_country_code":"st","tags":[{"key":"string","value":"string","source":"string"}],"credential_count":0,"sensors":[{"address":"string","label":"string"}],"firehol_categories":["string"],"destination_ports":[1],"days_seen":["2019-08-24"]}]}
```

<h3 id="authenticated-advanced-feed-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[AdvancedFeedEnvelope](#schemaadvancedfeedenvelope)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Invalid feed parameters.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication credentials were not provided or are invalid.|None|
|429|[Too Many Requests](https://tools.ietf.org/html/rfc6585#section-4)|Rate limit exceeded.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
tokenAuth
</aside>

## Authenticated feed aggregated by ASN

<a id="opIdfeeds_asn_list"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/feeds/asn/ \
  -H 'Accept: application/json' \
  -H 'Authorization: API_KEY'

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'API_KEY'
}

r = requests.get('/api/feeds/asn/', headers = headers)

print(r.json())

```

`GET /api/feeds/asn/`

Authenticated feed that aggregates the filtered IOCs into per-ASN metric rows. Accepts the same filters as the advanced feed, but `ordering` is restricted to the aggregate fields.

<h3 id="authenticated-feed-aggregated-by-asn-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|feed_type|query|string|false|Honeypot name (e.g. `cowrie`), a comma-separated list, or `all`.|
|attack_type|query|string|false|Restrict to scanners, payload requests, or both.|
|ioc_type|query|string|false|Restrict to IPs, domains, or both.|
|ordering|query|string|false|Aggregate field to order by (e.g. `-ioc_count`, `-total_attack_count`).|
|max_age|query|integer|false|Maximum age in days since an IOC was last seen. Ignored when `start_date` or `end_date` is given.|
|min_days_seen|query|integer|false|Minimum distinct days an IOC has been seen.|
|include_reputation|query|array[string]|false|`;`-separated reputations to include.|
|exclude_reputation|query|array[string]|false|`;`-separated reputations to exclude.|
|min_credential_count|query|integer|false|Only IOCs with at least this many associated credentials.|
|max_credential_count|query|integer|false|Only IOCs with at most this many associated credentials.|
|asn|query|integer|false|Only display results of this autonomous system number.|
|min_score|query|number(double)|false|Minimum recurrence probability between 0 and 1.|
|min_expected_interactions|query|number(double)|false|Minimum expected interactions.|
|port|query|integer|false|Filter by attacked destination port.|
|start_date|query|string(date)|false|Only IOCs last seen on or after this date (YYYY-MM-DD).|
|end_date|query|string(date)|false|Only IOCs last seen on or before this date (YYYY-MM-DD).|
|tag_key|query|string|false|Filter by tag key (case-insensitive exact match).|
|tag_value|query|string|false|Filter by tag value.|
|country_code|query|string|false|Filter by 2-letter attacker country code.|

#### Detailed descriptions

**attack_type**: Restrict to scanners, payload requests, or both.

* `scanner` - scanner
* `payload_request` - payload_request
* `all` - all

**ioc_type**: Restrict to IPs, domains, or both.

* `ip` - ip
* `domain` - domain
* `all` - all

#### Enumerated Values

|Parameter|Value|
|---|---|
|attack_type|scanner|
|attack_type|payload_request|
|attack_type|all|
|ioc_type|ip|
|ioc_type|domain|
|ioc_type|all|

> Example responses

> 200 Response

```json
[
  {
    "asn": 1,
    "as_name": "string",
    "ioc_count": 0,
    "total_attack_count": 0,
    "total_interaction_count": 0,
    "total_login_attempts": 0,
    "expected_ioc_count": 0.1,
    "expected_interactions": 0.1,
    "first_seen": "2019-08-24T14:15:22Z",
    "last_seen": "2019-08-24T14:15:22Z",
    "honeypots": [
      "string"
    ]
  }
]
```

```
[{"asn":1,"as_name":"string","ioc_count":0,"total_attack_count":0,"total_interaction_count":0,"total_login_attempts":0,"expected_ioc_count":0.1,"expected_interactions":0.1,"first_seen":"2019-08-24T14:15:22Z","last_seen":"2019-08-24T14:15:22Z","honeypots":["string"]}]
```

<h3 id="authenticated-feed-aggregated-by-asn-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Invalid feed parameters.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication credentials were not provided or are invalid.|None|
|429|[Too Many Requests](https://tools.ietf.org/html/rfc6585#section-4)|Rate limit exceeded.|None|

<h3 id="authenticated-feed-aggregated-by-asn-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[ASNFeed](#schemaasnfeed)]|false|none|[Response for the AS endpoint with aggregated IOC data.]|
|» asn|integer|true|none|none|
|» as_name|string|true|none|none|
|» ioc_count|integer|true|none|none|
|» total_attack_count|integer|true|none|none|
|» total_interaction_count|integer|true|none|none|
|» total_login_attempts|integer|true|none|none|
|» expected_ioc_count|number(double)|true|none|none|
|» expected_interactions|number(double)|true|none|none|
|» first_seen|string(date-time)|true|none|none|
|» last_seen|string(date-time)|true|none|none|
|» honeypots|[string]|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
tokenAuth
</aside>

## Public trending feed

<a id="opIdfeeds_trending_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/feeds/trending/ \
  -H 'Accept: application/json'

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/api/feeds/trending/', headers = headers)

print(r.json())

```

`GET /api/feeds/trending/`

Public endpoint that compares two consecutive completed windows of attacker activity and returns the top-ranked trending attackers.

<h3 id="public-trending-feed-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|feed_type|query|string|false|Honeypot name list or `all`.|
|window_minutes|query|integer|false|Completed comparison window size in minutes.|
|limit|query|integer|false|Maximum number of attackers to return.|

> Example responses

> 200 Response

```json
{
  "window_minutes": 60,
  "feed_type": [
    "string"
  ],
  "current_window": {
    "start": "2019-08-24T14:15:22Z",
    "end": "2019-08-24T14:15:22Z"
  },
  "previous_window": {
    "start": "2019-08-24T14:15:22Z",
    "end": "2019-08-24T14:15:22Z"
  },
  "count": 0,
  "data_source": "string",
  "attackers": [
    {
      "attacker_ip": "string",
      "current_interactions": 0,
      "previous_interactions": 0,
      "interaction_delta": 0,
      "growth_score": 0.1,
      "current_rank": 1,
      "previous_rank": 1,
      "rank_delta": 0
    }
  ]
}
```

<h3 id="public-trending-feed-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[TrendingFeedResponse](#schematrendingfeedresponse)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Invalid feed parameters.|None|
|429|[Too Many Requests](https://tools.ietf.org/html/rfc6585#section-4)|Rate limit exceeded.|None|

<aside class="success">
This operation does not require authentication
</aside>

<h1 id="greedybear-api-feed-sharing">Feed Sharing</h1>

Create, consume, list and revoke shareable feed links.

## Create a shareable feed link

<a id="opIdfeeds_share_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/feeds/share \
  -H 'Accept: application/json' \
  -H 'Authorization: API_KEY'

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'API_KEY'
}

r = requests.get('/api/feeds/share', headers = headers)

print(r.json())

```

`GET /api/feeds/share`

Encode the supplied advanced-feed query parameters into a signed share token and return its public consume/revoke URLs. The optional `reason` is stored for auditing only.

<h3 id="create-a-shareable-feed-link-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|feed_type|query|string|false|Honeypot name (e.g. `cowrie`), a comma-separated list, or `all`.|
|attack_type|query|string|false|Restrict to scanners, payload requests, or both.|
|ioc_type|query|string|false|Restrict to IPs, domains, or both.|
|ordering|query|string|false|IOC field to order by; prefix with `-` for descending (e.g. `-last_seen`).|
|format|query|string|false|Output representation.|
|max_age|query|integer|false|Maximum age in days since an IOC was last seen. Ignored when `start_date` or `end_date` is given.|
|min_days_seen|query|integer|false|Minimum distinct days an IOC has been seen.|
|feed_size|query|integer|false|Maximum number of IOCs to return.|
|include_reputation|query|array[string]|false|`;`-separated reputations to include.|
|exclude_reputation|query|array[string]|false|`;`-separated reputations to exclude.|
|verbose|query|boolean|false|Include extended per-IOC fields in JSON output.|
|paginate|query|boolean|false|Paginate the response (forces JSON output).|
|min_credential_count|query|integer|false|Only IOCs with at least this many associated credentials.|
|max_credential_count|query|integer|false|Only IOCs with at most this many associated credentials.|
|asn|query|integer|false|Filter by autonomous system number.|
|min_score|query|number(double)|false|Minimum recurrence probability between 0 and 1.|
|min_expected_interactions|query|number(double)|false|Minimum expected interactions.|
|port|query|integer|false|Filter by attacked destination port.|
|start_date|query|string(date)|false|Only IOCs last seen on or after this date (YYYY-MM-DD).|
|end_date|query|string(date)|false|Only IOCs last seen on or before this date (YYYY-MM-DD).|
|tag_key|query|string|false|Filter by tag key (case-insensitive exact match).|
|tag_value|query|string|false|Filter by tag value.|
|country_code|query|string|false|Filter by 2-letter attacker country code.|
|reason|query|string|false|Optional free-text note stored for auditing (truncated to 256 chars).|

#### Detailed descriptions

**attack_type**: Restrict to scanners, payload requests, or both.

* `scanner` - scanner
* `payload_request` - payload_request
* `all` - all

**ioc_type**: Restrict to IPs, domains, or both.

* `ip` - ip
* `domain` - domain
* `all` - all

**format**: Output representation.

* `csv` - csv
* `json` - json
* `txt` - txt
* `stix21` - stix21
* `ndjson` - ndjson

#### Enumerated Values

|Parameter|Value|
|---|---|
|attack_type|scanner|
|attack_type|payload_request|
|attack_type|all|
|ioc_type|ip|
|ioc_type|domain|
|ioc_type|all|
|format|csv|
|format|json|
|format|txt|
|format|stix21|
|format|ndjson|

> Example responses

> 200 Response

```json
{
  "url": "http://example.com",
  "revoke_url": "http://example.com"
}
```

<h3 id="create-a-shareable-feed-link-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[ShareTokenResponse](#schemasharetokenresponse)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Invalid feed parameters.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication credentials were not provided or are invalid.|None|
|429|[Too Many Requests](https://tools.ietf.org/html/rfc6585#section-4)|Rate limit exceeded.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
tokenAuth
</aside>

## Consume a shared feed token

<a id="opIdfeeds_consume_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/feeds/consume/{token} \
  -H 'Accept: application/json'

```

```python
import requests
headers = {
  'Accept': 'application/json'
}

r = requests.get('/api/feeds/consume/{token}', headers = headers)

print(r.json())

```

`GET /api/feeds/consume/{token}`

Public, rate-limited endpoint that replays the advanced-feed request encoded in a signed share token (`token` path param), so no query string is needed.

<h3 id="consume-a-shared-feed-token-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|token|path|string|true|none|
|feed_type|query|string|false|Honeypot name (e.g. `cowrie`), a comma-separated list, or `all`.|
|attack_type|query|string|false|Restrict to scanners, payload requests, or both.|
|ioc_type|query|string|false|Restrict to IPs, domains, or both.|
|ordering|query|string|false|IOC field to order by; prefix with `-` for descending (e.g. `-last_seen`).|
|format|query|string|false|Output representation.|
|max_age|query|integer|false|Maximum age in days since an IOC was last seen. Ignored when `start_date` or `end_date` is given.|
|min_days_seen|query|integer|false|Minimum distinct days an IOC has been seen.|
|feed_size|query|integer|false|Maximum number of IOCs to return.|
|include_reputation|query|array[string]|false|`;`-separated reputations to include.|
|exclude_reputation|query|array[string]|false|`;`-separated reputations to exclude.|
|verbose|query|boolean|false|Include extended per-IOC fields in JSON output.|
|paginate|query|boolean|false|Paginate the response (forces JSON output).|
|min_credential_count|query|integer|false|Only IOCs with at least this many associated credentials.|
|max_credential_count|query|integer|false|Only IOCs with at most this many associated credentials.|
|asn|query|integer|false|Filter by autonomous system number.|
|min_score|query|number(double)|false|Minimum recurrence probability between 0 and 1.|
|min_expected_interactions|query|number(double)|false|Minimum expected interactions.|
|port|query|integer|false|Filter by attacked destination port.|
|start_date|query|string(date)|false|Only IOCs last seen on or after this date (YYYY-MM-DD).|
|end_date|query|string(date)|false|Only IOCs last seen on or before this date (YYYY-MM-DD).|
|tag_key|query|string|false|Filter by tag key (case-insensitive exact match).|
|tag_value|query|string|false|Filter by tag value.|
|country_code|query|string|false|Filter by 2-letter attacker country code.|
|page|query|integer|false|1-based page number. Only meaningful when the response is paginated.|

#### Detailed descriptions

**attack_type**: Restrict to scanners, payload requests, or both.

* `scanner` - scanner
* `payload_request` - payload_request
* `all` - all

**ioc_type**: Restrict to IPs, domains, or both.

* `ip` - ip
* `domain` - domain
* `all` - all

**format**: Output representation.

* `csv` - csv
* `json` - json
* `txt` - txt
* `stix21` - stix21
* `ndjson` - ndjson

#### Enumerated Values

|Parameter|Value|
|---|---|
|attack_type|scanner|
|attack_type|payload_request|
|attack_type|all|
|ioc_type|ip|
|ioc_type|domain|
|ioc_type|all|
|format|csv|
|format|json|
|format|txt|
|format|stix21|
|format|ndjson|

> Example responses

> 200 Response

```json
{
  "license": "string",
  "iocs": [
    {
      "feed_type": [
        "string"
      ],
      "value": "string",
      "scanner": true,
      "payload_request": true,
      "first_seen": "2019-08-24",
      "last_seen": "2019-08-24",
      "attack_count": 1,
      "interaction_count": 1,
      "ip_reputation": "string",
      "asn": 1,
      "destination_port_count": 0,
      "login_attempts": 0,
      "recurrence_probability": 1,
      "expected_interactions": 0.1,
      "attacker_country": "string",
      "attacker_country_code": "st",
      "tags": [
        {
          "key": "string",
          "value": "string",
          "source": "string"
        }
      ],
      "credential_count": 0,
      "sensors": [
        {
          "address": "string",
          "label": "string"
        }
      ],
      "firehol_categories": [
        "string"
      ],
      "destination_ports": [
        1
      ],
      "days_seen": [
        "2019-08-24"
      ]
    }
  ]
}
```

```
{"license":"string","iocs":[{"feed_type":["string"],"value":"string","scanner":true,"payload_request":true,"first_seen":"2019-08-24","last_seen":"2019-08-24","attack_count":1,"interaction_count":1,"ip_reputation":"string","asn":1,"destination_port_count":0,"login_attempts":0,"recurrence_probability":1,"expected_interactions":0.1,"attacker_country":"string","attacker_country_code":"st","tags":[{"key":"string","value":"string","source":"string"}],"credential_count":0,"sensors":[{"address":"string","label":"string"}],"firehol_categories":["string"],"destination_ports":[1],"days_seen":["2019-08-24"]}]}
```

<h3 id="consume-a-shared-feed-token-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|[AdvancedFeedEnvelope](#schemaadvancedfeedenvelope)|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Token is missing/revoked/badly signed, or its decoded feed parameters are invalid.|None|
|429|[Too Many Requests](https://tools.ietf.org/html/rfc6585#section-4)|Rate limit exceeded.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
None
</aside>

## Revoke a shared feed token

<a id="opIdfeeds_revoke_retrieve"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/feeds/revoke/{token} \
  -H 'Authorization: API_KEY'

```

```python
import requests
headers = {
  'Authorization': 'API_KEY'
}

r = requests.get('/api/feeds/revoke/{token}', headers = headers)

print(r.json())

```

`GET /api/feeds/revoke/{token}`

Revoke a previously shared token (`token` path param). Only the creator or a staff user may revoke it.

<h3 id="revoke-a-shared-feed-token-parameters">Parameters</h3>

|Name|In|Type|Required|Description|
|---|---|---|---|---|
|token|path|string|true|none|

<h3 id="revoke-a-shared-feed-token-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|Confirmation that the token was revoked.|None|
|400|[Bad Request](https://tools.ietf.org/html/rfc7231#section-6.5.1)|Token is missing or has an invalid signature.|None|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication credentials were not provided or are invalid.|None|
|403|[Forbidden](https://tools.ietf.org/html/rfc7231#section-6.5.3)|The caller is not the token's creator.|None|
|429|[Too Many Requests](https://tools.ietf.org/html/rfc6585#section-4)|Rate limit exceeded.|None|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
tokenAuth
</aside>

## List the caller's share tokens

<a id="opIdfeeds_tokens_list"></a>

> Code samples

```shell
# You can also use wget
curl -X GET /api/feeds/tokens/ \
  -H 'Accept: application/json' \
  -H 'Authorization: API_KEY'

```

```python
import requests
headers = {
  'Accept': 'application/json',
  'Authorization': 'API_KEY'
}

r = requests.get('/api/feeds/tokens/', headers = headers)

print(r.json())

```

`GET /api/feeds/tokens/`

Return the share tokens created by the authenticated user, most recent first.

> Example responses

> 200 Response

```json
[
  {
    "hash_prefix": "string",
    "reason": "string",
    "created_at": "2019-08-24T14:15:22Z",
    "revoked": true,
    "revoked_at": "2019-08-24T14:15:22Z"
  }
]
```

<h3 id="list-the-caller's-share-tokens-responses">Responses</h3>

|Status|Meaning|Description|Schema|
|---|---|---|---|
|200|[OK](https://tools.ietf.org/html/rfc7231#section-6.3.1)|none|Inline|
|401|[Unauthorized](https://tools.ietf.org/html/rfc7235#section-3.1)|Authentication credentials were not provided or are invalid.|None|
|429|[Too Many Requests](https://tools.ietf.org/html/rfc6585#section-4)|Rate limit exceeded.|None|

<h3 id="list-the-caller's-share-tokens-responseschema">Response Schema</h3>

Status Code **200**

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|*anonymous*|[[ShareTokenListItem](#schemasharetokenlistitem)]|false|none|[One row of the caller's share-token list (metadata only, no token value).]|
|» hash_prefix|string|true|read-only|First 12 characters of the token hash.|
|» reason|string|true|none|none|
|» created_at|string(date-time)|true|none|none|
|» revoked|boolean|true|none|none|
|» revoked_at|string(date-time)¦null|true|none|none|

<aside class="warning">
To perform this operation, you must be authenticated by means of one of the following methods:
tokenAuth
</aside>

# Schemas

<h2 id="tocS_ASNFeed">ASNFeed</h2>
<!-- backwards compatibility -->
<a id="schemaasnfeed"></a>
<a id="schema_ASNFeed"></a>
<a id="tocSasnfeed"></a>
<a id="tocsasnfeed"></a>

```json
{
  "asn": 1,
  "as_name": "string",
  "ioc_count": 0,
  "total_attack_count": 0,
  "total_interaction_count": 0,
  "total_login_attempts": 0,
  "expected_ioc_count": 0.1,
  "expected_interactions": 0.1,
  "first_seen": "2019-08-24T14:15:22Z",
  "last_seen": "2019-08-24T14:15:22Z",
  "honeypots": [
    "string"
  ]
}

```

Response for the AS endpoint with aggregated IOC data.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|asn|integer|true|none|none|
|as_name|string|true|none|none|
|ioc_count|integer|true|none|none|
|total_attack_count|integer|true|none|none|
|total_interaction_count|integer|true|none|none|
|total_login_attempts|integer|true|none|none|
|expected_ioc_count|number(double)|true|none|none|
|expected_interactions|number(double)|true|none|none|
|first_seen|string(date-time)|true|none|none|
|last_seen|string(date-time)|true|none|none|
|honeypots|[string]|true|none|none|

<h2 id="tocS_AdvancedFeedEnvelope">AdvancedFeedEnvelope</h2>
<!-- backwards compatibility -->
<a id="schemaadvancedfeedenvelope"></a>
<a id="schema_AdvancedFeedEnvelope"></a>
<a id="tocSadvancedfeedenvelope"></a>
<a id="tocsadvancedfeedenvelope"></a>

```json
{
  "license": "string",
  "iocs": [
    {
      "feed_type": [
        "string"
      ],
      "value": "string",
      "scanner": true,
      "payload_request": true,
      "first_seen": "2019-08-24",
      "last_seen": "2019-08-24",
      "attack_count": 1,
      "interaction_count": 1,
      "ip_reputation": "string",
      "asn": 1,
      "destination_port_count": 0,
      "login_attempts": 0,
      "recurrence_probability": 1,
      "expected_interactions": 0.1,
      "attacker_country": "string",
      "attacker_country_code": "st",
      "tags": [
        {
          "key": "string",
          "value": "string",
          "source": "string"
        }
      ],
      "credential_count": 0,
      "sensors": [
        {
          "address": "string",
          "label": "string"
        }
      ],
      "firehol_categories": [
        "string"
      ],
      "destination_ports": [
        1
      ],
      "days_seen": [
        "2019-08-24"
      ]
    }
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|license|string|false|none|Feed license text, present when configured.|
|iocs|[[AdvancedFeedResponse](#schemaadvancedfeedresponse)]|true|none|none|

<h2 id="tocS_AdvancedFeedResponse">AdvancedFeedResponse</h2>
<!-- backwards compatibility -->
<a id="schemaadvancedfeedresponse"></a>
<a id="schema_AdvancedFeedResponse"></a>
<a id="tocSadvancedfeedresponse"></a>
<a id="tocsadvancedfeedresponse"></a>

```json
{
  "feed_type": [
    "string"
  ],
  "value": "string",
  "scanner": true,
  "payload_request": true,
  "first_seen": "2019-08-24",
  "last_seen": "2019-08-24",
  "attack_count": 1,
  "interaction_count": 1,
  "ip_reputation": "string",
  "asn": 1,
  "destination_port_count": 0,
  "login_attempts": 0,
  "recurrence_probability": 1,
  "expected_interactions": 0.1,
  "attacker_country": "string",
  "attacker_country_code": "st",
  "tags": [
    {
      "key": "string",
      "value": "string",
      "source": "string"
    }
  ],
  "credential_count": 0,
  "sensors": [
    {
      "address": "string",
      "label": "string"
    }
  ],
  "firehol_categories": [
    "string"
  ],
  "destination_ports": [
    1
  ],
  "days_seen": [
    "2019-08-24"
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|feed_type|[string]|true|none|none|
|value|string|true|none|none|
|scanner|boolean|true|none|none|
|payload_request|boolean|true|none|none|
|first_seen|string(date)|true|none|none|
|last_seen|string(date)|true|none|none|
|attack_count|integer|true|none|none|
|interaction_count|integer|true|none|none|
|ip_reputation|string|true|none|none|
|asn|integer¦null|true|none|none|
|destination_port_count|integer|true|none|none|
|login_attempts|integer|true|none|none|
|recurrence_probability|number(double)|true|none|none|
|expected_interactions|number(double)|true|none|none|
|attacker_country|string¦null|true|none|none|
|attacker_country_code|string¦null|true|none|none|
|tags|[[Tag](#schematag)]|false|none|none|
|credential_count|integer|true|none|none|
|sensors|[[Sensor](#schemasensor)]|false|none|none|
|firehol_categories|[string]|false|none|none|
|destination_ports|[integer]|false|none|none|
|days_seen|[string]|false|none|none|

<h2 id="tocS_PaginatedSimpleFeed">PaginatedSimpleFeed</h2>
<!-- backwards compatibility -->
<a id="schemapaginatedsimplefeed"></a>
<a id="schema_PaginatedSimpleFeed"></a>
<a id="tocSpaginatedsimplefeed"></a>
<a id="tocspaginatedsimplefeed"></a>

```json
{
  "count": 0,
  "total_pages": 0,
  "results": {
    "license": "string",
    "iocs": [
      {
        "feed_type": [
          "string"
        ],
        "value": "string",
        "scanner": true,
        "payload_request": true,
        "first_seen": "2019-08-24",
        "last_seen": "2019-08-24",
        "attack_count": 1,
        "interaction_count": 1,
        "ip_reputation": "string",
        "asn": 1,
        "destination_port_count": 0,
        "login_attempts": 0,
        "recurrence_probability": 1,
        "expected_interactions": 0.1,
        "attacker_country": "string",
        "attacker_country_code": "st",
        "tags": [
          {
            "key": "string",
            "value": "string",
            "source": "string"
          }
        ]
      }
    ]
  }
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|count|integer|true|none|Total number of IOCs across all pages.|
|total_pages|integer|true|none|Total number of pages.|
|results|[SimpleFeedEnvelope](#schemasimplefeedenvelope)|true|none|none|

<h2 id="tocS_Sensor">Sensor</h2>
<!-- backwards compatibility -->
<a id="schemasensor"></a>
<a id="schema_Sensor"></a>
<a id="tocSsensor"></a>
<a id="tocssensor"></a>

```json
{
  "address": "string",
  "label": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|address|string|true|none|none|
|label|string|false|none|Optional human-readable label to identify this sensor (e.g. 'home-pi', 'cloud-aws-eu').|

<h2 id="tocS_ShareTokenListItem">ShareTokenListItem</h2>
<!-- backwards compatibility -->
<a id="schemasharetokenlistitem"></a>
<a id="schema_ShareTokenListItem"></a>
<a id="tocSsharetokenlistitem"></a>
<a id="tocssharetokenlistitem"></a>

```json
{
  "hash_prefix": "string",
  "reason": "string",
  "created_at": "2019-08-24T14:15:22Z",
  "revoked": true,
  "revoked_at": "2019-08-24T14:15:22Z"
}

```

One row of the caller's share-token list (metadata only, no token value).

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|hash_prefix|string|true|read-only|First 12 characters of the token hash.|
|reason|string|true|none|none|
|created_at|string(date-time)|true|none|none|
|revoked|boolean|true|none|none|
|revoked_at|string(date-time)¦null|true|none|none|

<h2 id="tocS_ShareTokenResponse">ShareTokenResponse</h2>
<!-- backwards compatibility -->
<a id="schemasharetokenresponse"></a>
<a id="schema_ShareTokenResponse"></a>
<a id="tocSsharetokenresponse"></a>
<a id="tocssharetokenresponse"></a>

```json
{
  "url": "http://example.com",
  "revoke_url": "http://example.com"
}

```

Response for the share endpoint: the public consume and revoke URLs.

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|url|string(uri)|true|none|Public URL that consumes the shared feed.|
|revoke_url|string(uri)|true|none|URL that revokes the share token.|

<h2 id="tocS_SimpleFeedEnvelope">SimpleFeedEnvelope</h2>
<!-- backwards compatibility -->
<a id="schemasimplefeedenvelope"></a>
<a id="schema_SimpleFeedEnvelope"></a>
<a id="tocSsimplefeedenvelope"></a>
<a id="tocssimplefeedenvelope"></a>

```json
{
  "license": "string",
  "iocs": [
    {
      "feed_type": [
        "string"
      ],
      "value": "string",
      "scanner": true,
      "payload_request": true,
      "first_seen": "2019-08-24",
      "last_seen": "2019-08-24",
      "attack_count": 1,
      "interaction_count": 1,
      "ip_reputation": "string",
      "asn": 1,
      "destination_port_count": 0,
      "login_attempts": 0,
      "recurrence_probability": 1,
      "expected_interactions": 0.1,
      "attacker_country": "string",
      "attacker_country_code": "st",
      "tags": [
        {
          "key": "string",
          "value": "string",
          "source": "string"
        }
      ]
    }
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|license|string|false|none|Feed license text, present when configured.|
|iocs|[[SimpleFeedResponse](#schemasimplefeedresponse)]|true|none|none|

<h2 id="tocS_SimpleFeedResponse">SimpleFeedResponse</h2>
<!-- backwards compatibility -->
<a id="schemasimplefeedresponse"></a>
<a id="schema_SimpleFeedResponse"></a>
<a id="tocSsimplefeedresponse"></a>
<a id="tocssimplefeedresponse"></a>

```json
{
  "feed_type": [
    "string"
  ],
  "value": "string",
  "scanner": true,
  "payload_request": true,
  "first_seen": "2019-08-24",
  "last_seen": "2019-08-24",
  "attack_count": 1,
  "interaction_count": 1,
  "ip_reputation": "string",
  "asn": 1,
  "destination_port_count": 0,
  "login_attempts": 0,
  "recurrence_probability": 1,
  "expected_interactions": 0.1,
  "attacker_country": "string",
  "attacker_country_code": "st",
  "tags": [
    {
      "key": "string",
      "value": "string",
      "source": "string"
    }
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|feed_type|[string]|true|none|none|
|value|string|true|none|none|
|scanner|boolean|true|none|none|
|payload_request|boolean|true|none|none|
|first_seen|string(date)|true|none|none|
|last_seen|string(date)|true|none|none|
|attack_count|integer|true|none|none|
|interaction_count|integer|true|none|none|
|ip_reputation|string|true|none|none|
|asn|integer¦null|true|none|none|
|destination_port_count|integer|true|none|none|
|login_attempts|integer|true|none|none|
|recurrence_probability|number(double)|true|none|none|
|expected_interactions|number(double)|true|none|none|
|attacker_country|string¦null|true|none|none|
|attacker_country_code|string¦null|true|none|none|
|tags|[[Tag](#schematag)]|false|none|none|

<h2 id="tocS_Tag">Tag</h2>
<!-- backwards compatibility -->
<a id="schematag"></a>
<a id="schema_Tag"></a>
<a id="tocStag"></a>
<a id="tocstag"></a>

```json
{
  "key": "string",
  "value": "string",
  "source": "string"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|key|string|true|none|none|
|value|string|true|none|none|
|source|string|true|none|none|

<h2 id="tocS_TrendingAttacker">TrendingAttacker</h2>
<!-- backwards compatibility -->
<a id="schematrendingattacker"></a>
<a id="schema_TrendingAttacker"></a>
<a id="tocStrendingattacker"></a>
<a id="tocstrendingattacker"></a>

```json
{
  "attacker_ip": "string",
  "current_interactions": 0,
  "previous_interactions": 0,
  "interaction_delta": 0,
  "growth_score": 0.1,
  "current_rank": 1,
  "previous_rank": 1,
  "rank_delta": 0
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|attacker_ip|string|true|none|none|
|current_interactions|integer|true|none|none|
|previous_interactions|integer|true|none|none|
|interaction_delta|integer|true|none|none|
|growth_score|number(double)|true|none|none|
|current_rank|integer¦null|true|none|none|
|previous_rank|integer¦null|true|none|none|
|rank_delta|integer¦null|true|none|none|

<h2 id="tocS_TrendingFeedResponse">TrendingFeedResponse</h2>
<!-- backwards compatibility -->
<a id="schematrendingfeedresponse"></a>
<a id="schema_TrendingFeedResponse"></a>
<a id="tocStrendingfeedresponse"></a>
<a id="tocstrendingfeedresponse"></a>

```json
{
  "window_minutes": 60,
  "feed_type": [
    "string"
  ],
  "current_window": {
    "start": "2019-08-24T14:15:22Z",
    "end": "2019-08-24T14:15:22Z"
  },
  "previous_window": {
    "start": "2019-08-24T14:15:22Z",
    "end": "2019-08-24T14:15:22Z"
  },
  "count": 0,
  "data_source": "string",
  "attackers": [
    {
      "attacker_ip": "string",
      "current_interactions": 0,
      "previous_interactions": 0,
      "interaction_delta": 0,
      "growth_score": 0.1,
      "current_rank": 1,
      "previous_rank": 1,
      "rank_delta": 0
    }
  ]
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|window_minutes|integer|true|none|none|
|feed_type|[string]|true|none|none|
|current_window|[TrendingWindow](#schematrendingwindow)|true|none|none|
|previous_window|[TrendingWindow](#schematrendingwindow)|true|none|none|
|count|integer|true|none|none|
|data_source|string|true|none|none|
|attackers|[[TrendingAttacker](#schematrendingattacker)]|true|none|none|

<h2 id="tocS_TrendingWindow">TrendingWindow</h2>
<!-- backwards compatibility -->
<a id="schematrendingwindow"></a>
<a id="schema_TrendingWindow"></a>
<a id="tocStrendingwindow"></a>
<a id="tocstrendingwindow"></a>

```json
{
  "start": "2019-08-24T14:15:22Z",
  "end": "2019-08-24T14:15:22Z"
}

```

### Properties

|Name|Type|Required|Restrictions|Description|
|---|---|---|---|---|
|start|string(date-time)|true|none|none|
|end|string(date-time)|true|none|none|

