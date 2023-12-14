# Function Signature
```typescript
async function launchPatientEducationAsync(
  patientId: number,
  encounterId: number,
  targetTab: 'instruction' | 'follow-up'
): Promise<PowerChartReturn>
```

# Parameters
1. `patientId` - The patient identifier associated with the patient education document to be generated through the patient education launcher window.
2. `encounterId` - The encounter identifier associated with the patient education document to be generated through the patient education launcher window.
3. `targetTab` - The tab to target in the patient education launcher window when it is opened.
    1. `instruction` - Target the instruction window.
    2. `follow-up` - Target the follow-up window. 

# Discern Native Implementation Details
`launchPatientEducationAsync` implements the `DiscernObjectFactory` native function and the `PATIENTEDUCATION` COM object. 