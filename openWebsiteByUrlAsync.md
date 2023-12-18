Open a website by URL from within PowerChart. Note: This function is a wrapper for `openApplicationAsync` which simplifies the process of opening an website from within the PowerChart context. 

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
