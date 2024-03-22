In the PR https://github.com/magma/magma/pull/15380, Magma gained rate limiting on NMS.

After 100 request within 15 minutes for a given IP, a 429: too many request error code is returned by the endpoint for the offending IP, other endpoints still work as expected.

The default rate limit is set in /magma/nms/config/config.ts in RATE_LIMIT_CONFIG.

You can override the default values with these environment variables:

<code>RATE_LIMIT_WINDOW=900000
RATE_LIMIT_COUNT=100</code>

To understand the code in depth see https://github.com/magma/magma/pull/15380/files

