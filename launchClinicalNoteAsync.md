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
4. `opts` - (optional) optional configuration parameters. 

# Resolves
`Promise<MPageEventReturn>`

Properties of this resolved object include:
- `inPowerChart` - indicates whether or not the call to this function was made in the PowerChart context.
- `eventString` - the constructed event string that would be passed to the `MPAGES_EVENT` function, which can be used for inspection and debugging. 

# Function-Specific Types

## `ViewOption`

These represent the acceptable values for a given `ViewOption`, an array of which can be provided to the `opts?: ClinicalNoteOpts` which itself is provided as an optional argument to `launchClinicalNoteAsync`. 

```typescript
type ViewOption =
  | 'menu'
  | 'buttons'
  | 'toolbar'
  | 'calculator'
  | 'view-only';
```


## `InheritanceProps`

These values can be used to specify values from which the clinical note viewer's display can be inherited. 

```typescript
type InheretanceProps = {
  viewName: string;
  viewSeq: number;
  compName: string;
  compSeq: number;
};
```

### Properties
- `viewName` - The view name for the view-level preference of the tab to model the preferences after.
- `viewSeq` - he view sequence for the view-level preference of the tab to model the preferences after. An invalid `viewSeq` loads the clinical note with the default preferences.
- `compName` - The component name for the component-level preference of the tab to model the preferences after. An invalid compName loads the clinical note with the default preferences.
- `compSeq` - 	The component sequence for the component-level preference of the tab to model the preferences after. An invalid compSeq loads the clinical note with the default preferences.

## `ClinicalNoteOpts`

When the developer has preferences about how the launched window should render, these settings are provided as an argument to the `opts?: ClinicalNoteOpts` property of `launchClinicalNoteAsync`. Without this optional object provided, defaults will be used. 

```typescript
export type ClinicalNoteOpts = {
  windowTitle?: string;
  viewOptionFlags?: Array<ViewOption>;
  inheritanceProps?: InheretanceProps;
};
```

### Properties
- `windowTitle` - (optional) the title for the rendered window.
- `viewOptionFlags` - (optional) an array of view options to included on the rendered window. 
- `inheritanceProps` - (optional) an object which allows you to inherit properties

# Discern Native Implementation Details
`launchClinicalNoteAsync` implements the `MPAGES_EVENT` Discern native function with the `CLINICALNOTE` directive. 