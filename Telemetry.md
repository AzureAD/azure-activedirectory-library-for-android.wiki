ADAL provides a built-in callback mechanism to supply consuming applications with event data (telemetry) generated during requests. The event data is sanitized of Personally Identifiable Information (PII) and Organizationally Identifiable Information (OII) and is designed to give consumers of the library insight into the performance, reliability, and usage of ADAL.

The `Telemetry#registerDispatcher(IDispatcher, boolean)` method accepts two arguments:
- `IDispatcher dispatcher` : the dispatcher instance supplied by a client application to receive telemetry events
- `boolean aggregationRequired` : flag used to turn aggregation of events on/off

To capture telemetry data, add the following to your application subclass:
```java
// Get a reference to the Telemetry singleton
private static final Telemetry sTelemetry = Telemetry.getInstance();

// Flag to turn event aggregation on/off
private static final boolean sTelemetryAggregationIsRequired = true;
static {
    sTelemetry.registerDispatcher(new IDispatcher() {
        @Override
        public void dispatchEvent(Map<String, String> events) {
            // Events from ADAL will be sent to this callback
        }
    }, sTelemetryAggregationIsRequired);
}
```

##### Event Aggregation

Using the `aggregationRequired` flag, users of ADAL can toggle between two modes of event dispatch: aggregated and non-aggregated. If `aggregationRequired` is set to `true`, all events generated per-request are collapsed into a single event prior to dispatch. If false, events are not collapsed prior to dispatch, and users of the library are instead served distinct events representing the various phases of an authentication request.

>Please note: Telemetry data is verbose, and applications with large and active user bases generate proportionally large quantities of telemetry data. For this reason, it is advised that users of this library set `aggregationRequired == true`

##### Sample Events
Below you will find sample telemetry events - for readability, this data is a presented as JSON, although consumers of this library are free to collect data using other schemas.

###### Aggregated
```json
{
	"Microsoft.ADAL.correlation_id Value": "f50311ba-7b15-4a28-813b-2f4a77276826",
	"Microsoft.ADAL.is_frt": "",
	"Microsoft.ADAL.login_hint": "+soK2KCefj3mxyJKdO8Z8knXq5jDyp1vaFqgGXoXPlI=",
	"Microsoft.ADAL.is_rt": "",
	"Microsoft.ADAL.tenant_id": "Hh+oQ57BV4gKSp8urSNGyMHFUVZzXuhIJ9QPLQIzHvw=",
	"Microsoft.ADAL.device_id": "gGvkO0ZW1G8yp+ZujF6dle4W1Bkz+peSLEHUsJ7eUSk=",
	"Microsoft.ADAL.application_name": "com.microsoft.aad.adal.sample",
	"Microsoft.ADAL.application_version": "1.0",
	"Microsoft.ADAL.authority_type": "Microsoft.ADAL.aad",
	"Microsoft.ADAL.is_successful": "true",
	"Microsoft.ADAL.authority_validation_status": "Microsoft.ADAL.authority_validation_status_not_done",
	"Microsoft.ADAL.cache_event_count": "1",
	"Microsoft.ADAL.api_id": "104",
	"Microsoft.ADAL.idp": "live.com",
	"Microsoft.ADAL.client_id": "f1048c32-84e4-4833-b8a5-f0a475f1c27a",
	"Microsoft.ADAL.response_time": "128",
	"Microsoft.ADAL.request_id": "6e653e42-a86d-4147-a1ff-f1752fa47f57",
	"Microsoft.ADAL.is_mrrt": "",
	"Microsoft.ADAL.user_id": "+soC2CCefj3mxyJKdO8Z8knXq5jDyp1vaFqgGXoXPlI="
}
```
###### Non-aggregated