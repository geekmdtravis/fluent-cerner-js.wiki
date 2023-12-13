Create a new document for a given patient and encounter using the DYNDOC Discern COM object. 

# Function Signature

```typescript
createNewDocumentAsync(
  method: 'by workflow' | 'by reference template',
  patientId: number,
  encounterId: number,
  id: number,
  noteTypeCd?: number
): Promise<PowerChartReturn & { success: boolean }>
```

# Parameters

1. `method` - The new document creation method. There are two methods of document creation: 
    1. `by workflow`
    2. `by reference template`. 
2. `patientId` - The patient identifier associated with the new document to be created.
3. `encounterId` - The encounter identifier associated with the new document to be created.
4. `id` - The identifier to use to create the document; this can be one of two values.
    1. When `by workflow` is given as the method, the `id` parameter should receive an argument that is a workflow identifier.
    2. When `by reference template` is given as the method, the `id` parameter should receive an argument that is a reference template identifier. 
5. `noteTypeCd` - **optional parameter** allowing the user to specify the note type code to use for document creation. If not given, will use the system default.

# Resolves

`Promise<PowerChartReturn & { success: boolean }>`

Properties of this resolved object include:

- `success` - indicates the success of the addend action
- `inPowerChart` - indicates whether or not the call to this function was made in the PowerChart context.

# Rejects

While a TypeScript implementation will get the benefit of type safety to inform the compiler that only two creation methods are allowed (`by workflow` and `by reference template`), an `Error` will be thrown when an unsupported method is provided.

# Discern Native Implementation Details

`createNewDocumentAsync` implements the `DiscernObjectFactory` native function and the `DYNDOC` COM object. 

- `by workflow` invokes `OpenDynDocByWorkFlowId` method.
- `by reference template` invokes the `OpenNewDocumentByReferenceTemplateId` method. 