Open a tab at the organizer level in PowerChart. Note: This function is a wrapper for `openApplicationAsync` which simplifies the process of opening an organizer tab by pre-populating the application mode and target. 

# Function Signature
```typescript
async function openOrganizerTabAsync(
  tab: string
): Promise<ApplinkReturn>
```
# Parameters
1. `tab` - the name of the organizer level tab to open. If there is no match, no navigation will occur.

# Resolves
`Promise<ApplinkReturn>`
Properties of this resolved object include:
- `inPowerChart` - indicates whether or not the function was called in the PowerChart context.
- `eventString` - the constructed string of arguments passed to the underlying Discern native function. 
- `badInput` - indicates whether or not the underlying Discern native function believes it made a successful function call.


# Discern Native Implementation Details
`openOrganizerTabAsync` implements the `APPLINK` Discern native function. 
