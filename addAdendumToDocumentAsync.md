Add an addendum to an existing document for a given patient and encounter using the DYNDOC Discern COM object. Of note, Cerner PowerChart refers the "addendum" action with the "modify" terminology.

# Function Signature
```typescript
addAddendumToDocumentAsync(
  patientId: number,
  encounterId: number,
  eventId: number
): Promise<PowerChartReturn & { success: boolean }>
```

# Parameters

1. `patientId` - the patient identifier associated with the document.
2. `encounterId` - the encounter identifier associated with the document.
3. `eventId` - each document is associated with an event identifier, and this event identifier is what's used target a document to addend.

# Resolves

`Promise<PowerChartReturn & { success: boolean }>`

Properties of this resolved object include:

1. `success` - indicates the success of the addend action
2. `inPowerChart` - indicates whether or not the call to this function was made in the _PowerChart_ context.

# Discern Native Implementation Details
`addAdendumToDocumentAsync` leverages the `DiscernObjectFactory` Discern native function to access the `DYNDOC` Discern COM object.  The method called is `ModifyExistingDocumentByEventId`. 