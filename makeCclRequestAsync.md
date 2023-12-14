# Function Signature
```typescript
async function makeCclRequestAsync<T>(
  prg: string,
  params: Array<CclCallParam | string | number> = [],
  excludeMine?: boolean
): Promise<CclRequestResponse<T>>
```

# Parameters
1. `prg` - the PRG name (often called a URL by Cerner) of the CCL endpoint to target for an AJAX request.
2. `params` - an array of input parameters provided to the underlying `XMLCclRequest`. By default, includes `MINE` as the first parameter as that's generally required to retrieve a JSON response.
3. `excludeMine` - (optional) set this to `true` if you would like to exclude the `MINE` parameter as the first parameter provided to the underlying `XMLCclRequest`.

# Resolves

`PromiseCclRequestResponse<T>`

Properties of this resolved object include:
1. `inPowerChart` -  indicates whether or not the call to this function was made in the PowerChart context.
2. `code` - the raw status code returned by the underlying `XMLCclRequest`.
3. `XmlCclResult` - a text-based representation of the _status_ of the underlying `XMLCclRequest`.
4. `XmlCclReadyState ` - a text-based representation of the _readyState_ of the underlying `XMLCclRequest`. 
5. `details` - the _statusText_ of the underlying `XMLCclRequest`.
6. `data` - the parsed JSON from the response text; should be of type `T`, defined by the user.
7. `__request` - the full, unmodified, `request` object of the underlying `XMLCclRequest`.

# Function-Specific Types

## `CclCallParam`
The type of a call parameter can be estimated via it's implicit type, and the `makeCclRequestAsync` function can accept a simple array fo the form `["param1", 132, "param3"]`. However, there are instances where a user may want to explicitly declare the type of a value and the `CclCallParam` allows for this. 
```typescript
type CclCallParam = {
  type: 'string' | 'number';
  param: string | number;
};
```
### Properties
- `type` - the type of the input parameter, which will be either a `string` or a `number`. This determines whether or not a value integrated into an `XMLCclRequest`'s request string will be flanked by a quote or not. 
- `param` - the parameter itself, given as either a `string` or a `number`. 

## `XmlCclReadyState`
```typescript
type XmlCclReadyState =
  | 'uninitialized'
  | 'loading'
  | 'loaded'
  | 'interactive'
  | 'completed';
```
## `XmlCclResult`
```typescript
type XmlCclResult =
  | 'success'
  | 'method not allowed'
  | 'invalid state'
  | 'non-fatal error'
  | 'memory error'
  | 'internal server exception';
```
## `CclRequestResponse<T>`
```typescript
type CclRequestResponse<T> = PowerChartReturn & {
  code?: number;
  result?: XmlCclResult;
  status?: XmlCclReadyState;
  details?: string;
  data?: T;
  __request?: XMLCclRequest;
};
```
### Properties
1. `code` - the raw status code returned by the underlying `XMLCclRequest`.
2. `XmlCclResult` - a text-based representation of the _status_ of the underlying `XMLCclRequest`.
3. `XmlCclReadyState ` - a text-based representation of the _readyState_ of the underlying `XMLCclRequest`. 
4. `details` - the _statusText_ of the underlying `XMLCclRequest`.
5. `data` - the parsed JSON from the response text; should be of type `T`, defined by the user.
6. `__request` - the full, unmodified, `request` object of the underlying `XMLCclRequest`.

# Discern Native Implementation Details
`makeCclRequestAsync<T>` implements the `XmlCclRequest` Discern native function wit the `GET` HTTP method.