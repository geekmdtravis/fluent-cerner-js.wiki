# Function Signature
```typescript
const launchPowerFormAsync = async (
  target: 'modify form' | 'new form' | 'new form search' | 'view form',
  patientId: number,
  encounterId: number,
  targetId?: number
): Promise<MPageEventReturn> 
```

# Parameters
1. `target` - which PowerForm action to target upon window launch.
    1. `modify form` - modify a form.
    2. `new form` - create a new form.
    3. `new form search` - launch the new form search window and create a new form through that route. 
    4. `view form` - launch a form in read-only (view-only) mode.
2. `patientId` - The patient identifier to associate with the PowerForm that will be viewed, modified, or created.
3. `encounterId` - The encounter identifier to associate with the PowerForm that will be viewed, modified, or created.
4. `targetId` - The identifier provided here will depend on the `target`. When the `target` is `modify form`, `new form`, or `view form` the target ID is **required**. When the `target` is `new form search` the field is need needed.
    1. `target === 'new form search'` - this parameter is **not utilized** for `new form search`.
    2. `target === 'new form'` - the form identifier, which can be pulled from _DCP_FORMS_REF_ID_. 
    3. `target === 'view form'` - view is an action for an existing form, and as such this is an activity identifier pulled from _DCP_FORMS_ACTIVITY_ID_. 
    4. `target === 'modify form'` - modify is an action for an existing form, and as such this is an activity identifier pulled from _DCP_FORMS_ACTIVITY_ID_. 

# Resolves
`Promise<MPageEventReturn>`
Properties of this resolved object include:
- `inPowerChart` - indicates whether or not the call to this function was made in the PowerChart context.
- `eventString` - the constructed event string that would be passed to the `MPAGES_EVENT` function, which can be used for inspection and debugging. 

# Discern Native Implementation Details
`launchPowerFormAsync` implements the `MPAGES_EVENT` Discern native function with the `POWERFORM` directive. 

**This may be different for your implementation of PowerChart, but as far as we know you can find the `targetId` as follows:**
|target|cerner table|column|
|-----|--------------|------|
|`modify form`| dcp_forms_activity| dcp_forms_activity_id|
|`view form`|dcp_forms_activity| dcp_forms_activity_id |
|`new form`| dcp_forms_ref| dcp_forms_ref_id|

# PowerForm vs PowerNote vs Document
TODO: Information differentiating these two PowerChart objects will be provided here. 