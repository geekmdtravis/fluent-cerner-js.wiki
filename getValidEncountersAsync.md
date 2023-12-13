Get a list of valid encounter ID's for a given patient. This is an enhancement over what's offered by the Discern native library in two ways: (1) we receive an array of numbers instead of a comma-separated string, and (2) it reduces the code required to safely achieve this to a single line, a reduction of about 20 fold. 

# Function Signature

```typescript
getValidEncountersAsync(
  personId: number
): Promise<PowerChartReturn & { encounterIds: Array<number> }>
```

# Parameters

1. `personId` - the identifier for the person (patient) for whom to query for valid encounters.

# Resolves

1. `encounterIds` - an array of encounter identifiers. If no valid encounters are found, this array will be empty.
2. `inPowerChart` - a boolean indicating whether or not the call to this function was made in the _PowerChart_ context. 

# Discern Native Implementation Details

`getValidEncountersAsync` implements the Discern native function `DiscernObjectFactory` and returns the COM object identified by the argument `PVCONTXTMPAGE`.  The method called is `GetValidEncounters`. 