# Troubleshooting

## The scan finishes but shows no findings

**Possible causes**

- A filter is hiding the results.
- Quillgate does not have permission to read admin roles.

**Solution**

1. On the **Findings** page, select **Clear filters**.
2. If the list is still empty, go to **Settings > Connections**.
3. Check the status of your identity provider. If it says **Limited access**, select **Reconnect** and approve the read-only permissions.
4. Run the scan again.

If the connection status is **Connected** and no filters are on, the scan found nothing to review.

## A finding has low confidence

**Cause**

Important data, such as sign-in history, was not available during the scan.

**Solution**

1. Open the finding and read **Not checked** to see what was missing.
2. If your identity provider can share that data, update the connection in **Settings > Connections**, and then run the scan again.
3. If it cannot, confirm with the account owner before you decide.

## The API returns a 401 error

**Cause**

The API key is missing, expired, or typed incorrectly.

**Solution**

1. Check that the request includes the header `Authorization: Bearer <your API key>`.
2. In **Settings > API keys**, check that the key is active.
3. If the key has expired, create a new one and update your request.

## The API returns a 429 error

**Cause**

Your API key sent too many requests in a short time.

**Solution**

1. Wait one minute, and then send the request again.
2. If the error returns, wait longer before each new attempt.
3. To send fewer requests, set the `limit` parameter to `100`, so that each request returns more findings.
4. If several tools use the same API key, run them at different times.
5. If you are getting findings page by page, remember that each page counts as a request. Add a short wait between pages.
