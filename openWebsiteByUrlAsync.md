Attempts to open a website in your **local** web browser. This requires that your Citrix instance be setup to handle server-to-client redirection. This is quite useful as a means of accesing websites that may not be accessible from within the Citrix environment, e.g. those in your local network/intranet.

# Function Signature
```typescript
async function openWebsiteByUrlAsync(
  url: string
): Promise<ApplinkReturn>
```
# Parameters
1. `url` - the URL of the website to open.

# Resolves
`Promise<ApplinkReturn>`
Properties of this resolved object include:
- `inPowerChart` - indicates whether or not the function was called in the PowerChart context.
- `eventString` - the constructed string of arguments passed to the underlying Discern native function. 
- `badInput` - indicates whether or not the underlying Discern native function believes it made a successful function call.

# Rejects
If the `url` property does no include the prefix _http://_ or _https://_ to indicate the protocol in the URL, an `Error` will be thrown (rejected). 

# Discern Native Implementation Details
`openOrganizerTabAsync` implements the `APPLINK` Discern native function. 
