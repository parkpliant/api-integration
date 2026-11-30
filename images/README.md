# Images Post

This endpoint supports posting additional images to existing citations.  See below for the detail of both required and supported fields.

### Fields
| Field | Required | Type/Format |Max Len| Example(s) | Description|
|-------|----------|-------------|---------|---------|------------|
| `referenceId` | Yes | string |50| `6B547-F4684` | The internal reference identifier, unique to your source, that was supplied with the original Citations post. |
| `imageUrls` | No | string [] |255| *(below)* | An array of internet accessible URLs for images of the unpaid vehicle. |

### Example

```yaml
[{
    "referenceId": "6B547-F4684",
    "imageUrls": [ 
        "https://my.site.net/plate-images/img76985.jpg", 
        "https://blob.azure.com/my-company/unpaid/img84879.jpg"
    ]
}]

```

### About Images
Our system expects the image URLs to be internet accessible without authentication. If the URLs you submit are short-lived or use temporary access tokens, you can add `?storeImages=true` on the endpoint URL.  This will cause our service to immediately download the images and store them in our cloud storage.  We also accept [Data URLs](https://developer.mozilla.org/en-US/docs/web/http/basics_of_http/data_urls), for images under 500KB, containing the entire image file.

When our service downloads an image, its request sends the User-Agent `ParkPromptApi/1.0`.  Your image host must not block, challenge or rate-limit that agent, or the download fails.

### Retrying failed images
If an image can't be downloaded, on this endpoint or on [Citations](../citations), it is reported in the `errors` array as `Inaccessible Image URL '<url>'`, and the citation itself is unaffected.  To recover:

- Post only the failed URLs to this endpoint, with the citation's `referenceId`, using the same `?storeImages=true` setting.
- Resending is safe.  A failed image is not saved, so posting its URL again retries the download, and an image already on the citation is skipped.
- `count` in the response is the number of images newly added.  A `Citation not found` error means the `referenceId` doesn't match a citation you posted.
- If an image keeps failing, check that the URL is reachable from the public internet without authentication or expiry, or send the image as a Data URL instead.