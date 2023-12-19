Submit orders, but not _Power Orders_, for a given user and encounter. This method of order submission can associate an order with one or more nomenclature identifiers, which are used to identify diagnoses. This method of order creation and submission can only enable searchable power orders in the MOEW if you chose to launch the MOEW  and not sign orders silently, but there is not a means to place power orders silently. Please see the note below on `submitOrdersAsync` vs `submitPowerOrdersAsync`. 

# Function Signature
```typescript
const submitOrdersAsync = async (
  patientId: number,
  encounterId: number,
  orders: Array<Order>,
  opts?: SubmitOrderAsyncOpts
): Promise<SubmitOrderAsyncReturn>
```
# Parameters
1. `patientId` - The patient identifier associated with the orders to be submit.
2. `encounterId` - The encounter identifier associated with the encounters to be submit. Please see the warning below regarding multiple open encounters!
3. `orders` - an array of `Order` objects which indicate the order action to take along with the identifier for that order action. 
4. `opts` - (optional) options relate dot the order submission event. 

# Resolves
`Promise<SubmitOrderAsyncReturn>`

Properties of this resolved object include:
- `inPowerChart` - indicates whether or not the function was called within the PowerChart context.
- `eventString` - the string internally constructed by this function and sent to the PowerChart servers via the MPAGES_EVENT function. Useful for debugging.
- `status`- the status of the order submission after function call. 
    - `'success'`
    - `'cancelled'`
    - `'failed'`
    - `'invalid data returned'`
    - `'xml parse error'`
    - `'dry run'`
- `response` - the raw, parsed XML object returned by the call to the underlying `MPAGES_EVENT` Discern native function with the `ORDERS` directive. Useful for debugging.
- `ordersPlaced` - a list of orders placed; returns with an array of objects with the properties `name` (name of the order), `oid` (the order identifier), and `display` (the display line). 

# Function-Specific Types

## `Order`
```typescript
export type Order = {
  id: number;
  action: OrderAction;
  opts?: OrderStrOpts;
};
```

## `OrderAction`
```typescript
type OrderAction =
  | 'activate existing'
  | 'cancel-discontinue'
  | 'cancel-reorder'
  | 'clear actions'
  | 'convert inpatient'
  | 'convert prescription'
  | 'modify'
  | 'new order'
  | 'renew'
  | 'renew prescription'
  | 'copy existing'
  | 'resume'
  | 'suspend';
```

## `OrderStrOpts`
```typescript
type OrderStrOpts = {
  nomenclatureIds?: Array<number>;
  orderSentenceId?: number;
  interactionCheck?: 'on sign' | 'default';
  origination?: 'satellite' | 'prescription' | 'normal';
};
```

## `SubmitOrderAsyncOpts`
```typescript
type SubmitOrderAsyncOpts = {
  targetTab?: 'orders' | 'power orders' | 'medications' | 'power medications';
  launchView?: 'search' | 'profile' | 'signature';
  signSilently?: boolean;
  dryRun?: boolean;
};
```

## `SubmitOrderAsyncReturn`
```typescript
type SubmitOrderAsyncReturn = MPageEventReturn & {
  status: SubmitOrdersAsyncStatus;
  response: MpagesEventOrdersReturnXML | null;
  ordersPlaced: Array<{ name: string; oid: number; display: string }> | null;
};
```

## `SubmitOrderAsyncStatus`
```typescript
type SubmitOrdersAsyncStatus =
  | 'success'
  | 'cancelled'
  | 'failed'
  | 'invalid data returned'
  | 'xml parse error'
  | 'dry run';
```

## `MpagesEventOrderReturnXML`
```typescript
type MpagesEventOrdersReturnXML = {
  Orders: {
    OrderVersion: number;
    Order: Array<MpagesEventReturnOrderXML>;
  };
};
```
Note: the `MpagesEventReturnOrderXML` will not be described here as it's only likely to be utilized for debugging and future development. This also largely applies to `MpagesEventOrderReturnXML` itself. 

# `submitOrdersAsync` vs `submitPowerOrdersAsync`
Warning, there is quite a bit of overlap between `submitOrdersAsync` and `submitPowerOrdersAsync`, but unfortunately we've not yet come up with a simple solution for reducing this to one function. In short, the underlying COM object powering `submitPowerOrdersAsync` can do almost all things that the underlying Discern Native function `MPAGES_EVENT` with the `ORDERS` directive can do **plus** create _Power Orders_, however it does not support including _nomenclature identifiers_ (a means of associating an order to a diagnosis or diagnoses) in the order. As such, we've chosen to keep both methods of submitting orders. Specifically, this method (`submitOrdersAsync`) may be used preferentially when a developer wants to submit an order with an associated nomenclature id. 

# Multiple Open Encounter Warning
While we've not been able to identify any documentation from Cerner, we've noticed in our own testing that if there are multiple open encounters for a given patient and you're attempting to submit orders from the organizer level that using this method of order submission can lead to an error of unknown etiology where the orders will be directed to the wrong encounter despite properly identifying the destination encounter and passing it as an argument to the function. We have no discovered a fix, so our strategy is to disable ordering via this method from the organization level when multiple encounters are open. 