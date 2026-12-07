Qaryati uses the OpenStreetMap Foundation's Nominatim service for place suggestions in an authenticated contribution workflow. The provider can suggest a location. Publication still follows the source-backed review workflow. [Geocoding ADR](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/blob/894b0efce325740a957c778ee6ef62059a8a41ee/docs/adr/0008-geocoding-provider-and-resilience.md) · [Domain Workflows](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/wiki/Domain-Workflows)

| Control | Recorded behavior |
| --- | --- |
| Timeout | Four seconds per request |
| Pacing | One request per second, serialized per application process |
| Cache | Successful, non-empty results cached in-process for 24 hours |
| Failure handling | No automatic retries and no caching of failures or empty results |
| Provider identification | Identifying User-Agent and provider attribution guidance |

The recorded provider smoke returned an empty result. Tests with a controlled provider response verify how successful results are mapped. Per-process limits require additional coordination if the service is replicated. Keep benchmarks isolated from the public provider. [Provider smoke record](https://github.com/ahmaddaghlas55/Qaryati-AdvSWE/blob/894b0efce325740a957c778ee6ef62059a8a41ee/docs/nominatim-smoke.md) · [Nominatim usage policy](https://operations.osmfoundation.org/policies/nominatim/).
