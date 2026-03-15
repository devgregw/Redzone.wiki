The Redzone API service and website are built with NextJS and hosted through Firebase App Hosting.

# Fetching SPC Data

When a request is made to the Redzone service for a particular outlook, the current time is checked against the known set of [outlook issuance times](https://github.com/devgregw/Redzone/wiki/SPC-Outlook-Issuances). A first attempt will be made to fetch the corresponding SPC data file for the most recent issuance time (e.g. if issuances occur at 1200Z and 1600Z and the current time is 1730Z, then 1600Z is used). If the fetch was successful, the service processes the data and responds to the original incoming request. SPC issuances can occasionally be late, so if the first fetch failed, the API will attempt to fetch the issuance before (1200Z in the above example). The `fallback: true` property will be included in the response in this case. If this also fails, the API will return a failure code and stop.

To prevent unnecessary traffic to the NWS, the Redzone service stores processed API responses in Firebase Realtime Database. If data already exists for an incoming request, the API will return it instead of fetching again from the NWS. In this case, the `cached: true` property will be included in the response. Additionally, the API includes the `Cache-Control: public, s-maxage=60, stale-while-revalidate=120` header in successful responses to briefly persist recent data on the CDN and client.

A Firebase Cloud Function is configured to clear stale Realtime Database data (>= 12 hours old) every day at 0000Z.

# Firebase App Check

To avoid unwanted API abuse, Redzone client apps integrate Firebase App Check. App Check generates attestation tokens included with API requests, which the service will verify before responding.