Open a tab at the chart (patient) level in PowerChart. Note: This function is a wrapper for `openApplicationAsync` which simplifies the process of opening a patient-level tab by pre-populating the application mode and target. 

# Function Signature
```typescript
async function openPatientTabAsync(patientId: number, encounterId: number, tab: string): Promise<ApplinkReturn>
```
# Parameters
1. `patientId` - the pid for the patient whose chart is to be opened.
2. `encounterId` - the id of the encounter to be targeted.
3. `tab` - the name of the patient level tab to open. If there is no match, no navigation will occur.

# Resolves
`Promise<ApplinkReturn>`
Properties of this resolved object include:
- `inPowerChart` - indicates whether or not the function was called in the PowerChart context.
- `eventString` - the constructed string of arguments passed to the underlying Discern native function. 
- `badInput` - indicates whether or not the underlying Discern native function believes it made a successful function call.


# Discern Native Implementation Details
`openPatientTabAsync` implements the `APPLINK` Discern native function. 
