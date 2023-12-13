Launches a clinical note in PowerChart inheriting the preferences of the component and view described below. If any of the values is invalid, it will use the default values.

# Function Signature

```typescript
const launchClinicalNoteAsync = async (
  patientId: number,
  encounterId: number,
  eventIds: Array<number>,
  opts?: ClinicalNoteOpts
): Promise<MPageEventReturn> 
```

# Parameters

1. `patientId` - the patient identifier associated with the clinical note to launch.
2. `encounterId` - the encounter identifier associated with the clinical note to launch.
3. `eventIds` - an array of event id's associated with the clinical note to launch.
4. `opts` - (optional) 