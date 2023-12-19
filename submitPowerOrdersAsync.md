Submit orders, including Power Orders, for a given user and encounter. This method of order submission lacks the ability to directly associate orders with nomenclature identifiers, which can be used to associate an order with a diagnosis. We have a basic framework in place to handle this in the future, but no timeline in which we'll handle this implementation. Please see the note below on `submitOrdersAsync` vs `submitPowerOrdersAsync`.

# Function Signature
```typescript
const submitPowerOrdersAsync = async (
  patientId: number,
  encounterId: number,
  orders: Array<StandaloneOrder | PowerPlanOrder>,
  opts?: SubmissionOpts,
  moewFlags?: Array<PowerOrdersMOEWFlags>,
  targetTab?: 'orders tab' | 'medications tab'
): Promise<SubmitPowerOrdersReturn>
```
# Parameters
1. `patientId` - the patient identifier to associate with the orders placed.
2. `encounterId`- the encounter identifier to associate with the orders placed.
3. `orders` - an array of the orders to place, which can be either the `PowerPlanOrder` type or the `StandaloneOrder` type. 
4. `opts` - (optional) options influencing the behavior of the order submission process. 
5. `moewFlags` - (optional) an array of strings which will enable or disable features of the MOEW (if launched) with respect to
appearance and behavior.
6. `targetTab` - (optional) determines which list to target with launching the MOEW (if launched); defaults to the complete order list if not provided.

# Resolves
`Promise<SubmitPowerOrdersReturn>`

Properties of this resolved object include: 
- `inPowerChart` - indicates whether or not this function was called from within the PowerChart context.
- `status` - indicates the status of the submission attempt after function call.
- `ordersPlaced` - an array of orders that were successfully placed; each order object includes the properties `name` (order name), `oid` (order identification number), and `display` (display string) of the order.

# Rejects
1. Throws an `Error` if no orders are provided and the function is called.
2. Throws a `SyntaxError` if an order is provided but is not of neither the `StandaloneOrder` type nor the `PowerPlanOrder` type. 

# Function-Specific Types

## `PowerOrdersMOEWFlags`
```typescript
type PowerOrdersMOEWFlags =
  | 'add rx to filter'
  | 'allow only inpatient and outpatient orders'
  | 'allow power plan doc'
  | 'allow power plans'
  | 'allow regimen'
  | 'disable auto search'
  | 'disallow EOL'
  | 'documented meds only'
  | 'read only'
  | 'show demographics' 
  | 'show diag and probs'
  | 'show list details'
  | 'show med rec' 
  | 'show nav tree'
  | 'show order profile'
  | 'show orders search'
  | 'show refresh and print buttons'
  | 'show related res'
  | 'show scratchpad'
  | 'sign later';
```

## `StandaloneOrder`
```typescript
type StandaloneOrder = {
  synonymId: number;
  origination: 'inpatient order' | 'prescription order';
  sentenceId?: number;
};
```
### Properties
- `synonymId` - the synonym identifier for the order type
- `origination` - the origination of the order
    - `'inpatient order'`
    - `'prescription order'`
- `sentenceId` - (optional) the sentence identifier for which specific order sentence to associate with the order so the user doesn't have to provide on

## `PowerPlanOrder`
```typescript
type PowerPlanOrder = {
  pathwayCatalogId: number;
  personalizedPlanId?: number;
  diagnosisIds?: Array<number>;
};
```
- `pathwayCatalogId` - the pathway catalog identifier, an analog to a synonym id, for the PowerPlan to initiate.
- `personalizedPlanId` - the personalized plan identifier, an analog to a sentence id, for the personalized PowerPlan variant to initiate.
- `diagnosisIds` - the list of diagnoses that should be associated with the order; please note this is different from a nomenclature identifier in that a diagnosis identifier represents a diagnosis listed in the patients chart and nomenclature identifiers will not work here.

## `SubmissionOpts`
```typescript
type SubmissionOpts = {
  signSilently: boolean;
  interactionChecking: boolean;
};
```
### Properties
- `signSilently` - indicates whether or not the scratchpad should attempt to sign the orders silently as opposed to launching the MOEW. If this fails, the MOEW will launch; default to `false`.
- `interactionChecking` - indicates whether or not the scratchpad should attempt interaction checking; defaults to `true`. 

# `submitOrdersAsync` vs `submitPowerOrdersAsync`
Warning, there is quite a bit of overlap between `submitOrdersAsync` and `submitPowerOrdersAsync`, but unfortunately we've not yet come up with a simple solution for reducing this to one function. In short, the underlying COM object powering `submitPowerOrdersAsync` can do almost all things that the underlying Discern Native function `MPAGES_EVENT` with the `ORDERS` directive can do plus create Power Orders, however it does not support including nomenclature identifiers (a means of associating an order to a diagnosis or diagnoses) in the order. As such, we've chosen to keep both methods of submitting orders. Specifically, this method (`submitPowerOrdersAsync`) may be used preferentially when a developer wants to submit Power Orders with a silent sign flag.