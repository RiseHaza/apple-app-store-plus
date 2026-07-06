[Apple App Store Plus](https://apify.com/canadesk/apple-app-store-plus?fpr=data)

🛑 Breaking change from V3.0: Application ID, Developer ID and Keywords are now ARRAY parameters! maxPages parameter renamed to maxReviews.

# Features

IDs are numerical values, do not include the "id" part.

- **Get Reviews**

This process only works with Application IDs. The "Compact" mode returns an array (cost-saving), see section "Examples".

Two different methods are used based on the "Maximum" Input:

1. 500+: The User URL and App Version are currently not available in the review.
2. 500 or less: All fields are populated (when available). **⭐ RECOMMENDED**

Supports Bulk.
- **Search by AppId**

Enable the Metadata Input option to retrieve the following: Subtitle, Preview Video and Events.

Supports Bulk.
- **Search by DeveloperId**

Supports Bulk.
- **Get Privacy Data**

Supports Bulk.
- **List Collection**

Limited to the Maximum results input (up to 200).
- **Search by Keyword**

Limited to the Maximum results input (up to 200).

Supports Bulk.

## Examples

**Get Reviews** returns:

```
{
    "id": string,
    "userName": string,
    "userUrl": string,
    "version": string,
    "score": integer,
    "title": string,
    "text": string,
    "url": string,
    "updated": string,   // Date
    "appId": string
}
```

**Get Reviews (Compact)** returns:

```
{
	"appId": object,  // Contains all reviews
    "appId2": object,
    ...
}
```

## How it works

1. Select a process to run (e.g., Search by AppId).
2. Fill out the relevant parameters (e.g., AppId).
3. Run it! 🎉

## Support

You MUST use a high-quality proxy (custom, residential) to fetch a large number of reviews. Increase memory as well.

While Bulk mode is available for process "Get Reviews", setting unrealistic maximums will likely fail.

For bugs or feature requests, open a new issue. Please share your Run URL and Input!

Cheers!