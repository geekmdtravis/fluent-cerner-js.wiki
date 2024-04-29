Open an application by solution name, application object, file, url, or executable in the PowerChart context.

# Function Signature
```typescript
async function openApplicationAsync(
  mode: OpenApplicationMode,
  target: string,
  args?: Array<OpenApplicationArgument>
): Promise<ApplinkReturn> 
```

# Parameters

1. `mode` - The mode of opening an application. The underlying Discern native tooling must be informed of the application type in order to properly execute an application. 
    1. `by solution name` - Open an application by the name of the solution. The arguments array must contain a key-value property if this method is indicated.
    2. `by application object` - Open an application by the name of the application object. The arguments array must contain a key-value property if this method is indicated.
    3. `by file` - Open an application by the name of the file.
    4. `by url` - Open an we website in your **local** browser. This requires that your Citrix instance be setup to handle server-to-client redirection.
    5. `by executable` - Open an application by the name of the executable.
2. `target` - The target of the application to open; can be a solution name, application object name, file name, URL, or executable name but the target must match the mode.
3. `args` - An array of arguments to pass to the application; the arguments will be a key-value pairing object with an `argument` property and a `value` property of type `OpenApplicationArgument`

# Resolves
`Promise<ApplinkReturn>`
Properties of this resolved object include:
- `inPowerChart` - indicates whether or not the function was called in the PowerChart context.
- `eventString` - the constructed string of arguments passed to the underlying Discern native function. 
- `badInput` - indicates whether or not the underlying Discern native function believes it made a successful function call.

# Rejects
1. When the method is either `by solution name` or `by application object` the arguments must array must contain a key-value paired `OpenApplicationArgument` object or an `Error` will be thrown (rejected). 
2. When the method is not supported (invalid) an `Error` will be thrown (rejected). 

# Function-Specific Types

## `OpenApplicationMode`
```typescript
type OpenApplicationMode =
  | 'by solution name'
  | 'by application object'
  | 'by file'
  | 'by url'
  | 'by executable';
```

## `OpenApplicationArgument`
```typescript
type OpenApplicationArgument = {
  argument: string;
  value: string | number;
};
```

### Properties
- `argument` - The `argument` is the _key_ of the key-value pair to be passed to the function.
- `value` - The `value` is the _value_ of the key-value pair to be passed to the function. 

### Usage
Below is the implementation of the wrapper function `openPatientTabAsync`.
```typescript
async function openPatientTabAsync(
  patientId: number,
  encounterId: number,
  tab: string
): Promise<ApplinkReturn> {
  const args: Array<OpenApplicationArgument> = [
    {
      argument: 'PERSONID',
      value: patientId,
    },
    {
      argument: 'ENCNTRID',
      value: encounterId,
    },
    {
      argument: 'FIRSTTAB',
      value: tab,
    },
  ];

  return await openApplicationAsync('by executable', '$APP_APPNAME$', args);
}
```

# Discern Native Implementation Details
`openApplicationAsync` implements the `APPLINK` Discern native function. 