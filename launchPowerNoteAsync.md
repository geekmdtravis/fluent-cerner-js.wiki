Note: under consideration for breaking into two different functions which handle the `new` and `existing` cases implicitly.

# Function Signature
```typescript
const launchPowerNoteAsync = async (
  target: 'new' | 'existing',
  patientId: number,
  encounterId: number,
  targetId: string | number
): Promise<MPageEventReturn>
```

# Parameters
1. `target` - the type of PowerNote to target for launch.
    1. `new` - launch a new PowerNote.
    2. `existing` - launch an existing PowerNote. 
2. `patientId` - the patient identifier associated with the PowerNote to create or launch.
3. `encounterId` the encounter identifier associated with the PowerNote to create or launch.
4. `targetId` - the target type or identifier of the PowerNote to create or launch. The target id can be either a `string` or a `number` and depends on the `target`. 
    1. `new` - the value provided should be a string represented by the _CKI_ value. 
    2. `existing` - the value provided should be a number representing the event identifier of the note to be opened.

# Resolves
`Promise<MPageEventReturn>`

Properties of this resolved object include:

- `inPowerChart` - indicates whether or not the call to this function was made in the PowerChart context.
- `eventString` - the constructed event string that would be passed to the MPAGES_EVENT function, which can be used for inspection and debugging.

# Rejects
`Error` if there is a type mismatch between the `target` and the `targetId`. 

# Discern Native Implementation Details
`launchPowerNoteAsync` implements the `MPAGES_EVENT` Discern native function with the `POWERNOTE` directive. 

# PowerForm vs PowerNote vs Document
TODO: Information differentiating these two PowerChart objects will be provided here. 