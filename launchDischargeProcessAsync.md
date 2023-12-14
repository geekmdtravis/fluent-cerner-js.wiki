# Function Signature
```typescript
function launchDischargeProcessAsync(): Promise<PowerChartReturn>
```

# Parameters
None.

# Resolves
`Promise<PowerChartReturn>`
- `inPowerChart` - indicates the success of the `launchDischargeProcessAsync`. 

# Discern Native Implementation Details
`launchPatientDischargeAsync` implements the `DiscernObjectFactory` native function the `DISCHARGEPROCESS` COM object. 