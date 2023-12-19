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
  opts?: OrderOpts;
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

## `OrderOpts`
```typescript
type OrderStrOpts = {
  nomenclatureIds?: Array<number>;
  orderSentenceId?: number;
  interactionCheck?: 'on sign' | 'default';
  origination?: 'satellite' | 'prescription' | 'normal';
};
```

### Properties
- `nomenclatureIds` - (optional) an array of identifiers which are internally associated with diagnoses in the Cerner databases. 
- `orderSentenceId` - (optional) an identifier which gives a specific order sentence to any given order so that the user does not need to select one from a list of available order sentences.
- `interactionCheck` - (optional) when to check for interactions in the orders.
    - `'on sign'`
    - `'default'`
- `origination` - the origination of the order
    - `'satellite'`
    - `'prescription'`
    - `'normal'`

## `SubmitOrderAsyncOpts`
```typescript
type SubmitOrderAsyncOpts = {
  targetTab?: 'orders' | 'power orders' | 'medications' | 'power medications';
  launchView?: 'search' | 'profile' | 'signature';
  signSilently?: boolean;
  dryRun?: boolean;
};
```

### Properties
- `targetTab` - (optional) the tab to target when the MOEW is launched (if it is launched)
    - `'orders'` - orders page with power orders disabled
    - `'power orders'` - orders page with power orders enabled.
    - `'medications'` - medications page with power orders disabled.
    - `'power medications' - medications page with power orders enabled.
- `launchView` - (optional) the view page to land on when the MOEW is launched (if it is launched)
    - `'search'` - launch with the search view open.
    - `'profile'` - launch with the profile view open.
    - `'signature'` - launch to the signature view. 

Be wary, we have observed inconsistent behavior when selecting `targetTab` options that include enabling power orders. Specifically, we've observed the inability to reliably submit a series of orders in sequence due to some unknown implementation failure on the PowerChart side. We cannot confirm this happens in all systems and with all PowerChart versions.  In general, you may wan to experiment with different `targetTab` and `launchView` settings as it appears some settings either might not work in combination (not documented by Cerner) or disabled without rendering informative errors in Powerchart. 

## `SubmitOrderAsyncReturn`
```typescript
type SubmitOrderAsyncReturn = MPageEventReturn & {
  status: SubmitOrdersAsyncStatus;
  response: MpagesEventOrdersReturnXML | null;
  ordersPlaced: Array<{ name: string; oid: number; display: string }> | null;
};
```

### Properties
- `patientId` - The patient identifier associated with the orders to be submit.
- `encounterId` - The encounter identifier associated with the encounters to be submit. Please see the warning below regarding multiple open encounters!
- `orders` - an array of `Order` objects which indicate the order action to take along with the identifier for that order action. 
- `opts` - (optional) options relate dot the order submission event. 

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


# Usage
```typescript
const orders: Order[] = [
  { action: 'new order', id: 32461245 },
  { action: 'new order', id: 12341243 },
];
const { ordersPlaced } = await submitOrdersAsync(91294, 123424, orders);
```

# `submitOrdersAsync` vs `submitPowerOrdersAsync`
Warning, there is quite a bit of overlap between `submitOrdersAsync` and `submitPowerOrdersAsync`, but unfortunately we've not yet come up with a simple solution for reducing this to one function. In short, the underlying COM object powering `submitPowerOrdersAsync` can do almost all things that the underlying Discern Native function `MPAGES_EVENT` with the `ORDERS` directive can do **plus** create _Power Orders_, however it does not support including _nomenclature identifiers_ (a means of associating an order to a diagnosis or diagnoses) in the order. It supports associating existing diagnosis identifiers for a patient's charted diagnoses being associated with a PowerOrder, but does not offer the same functionality for standalone orders. As such, we've chosen to keep both methods of submitting orders. Specifically, this method (`submitOrdersAsync`) may be used preferentially when a developer wants to submit an order with an associated nomenclature id. 

# Discern Native Implementation Details
`submitOrdersAsync` implements the `MPAGES_EVENT` Discern native function with the `ORDERS` directive. Internally we handle the creation of complex pipe and bracket delimited strings that are required for the proper execution of this function. 

# Multiple Open Encounter Warning
While we've not been able to identify any documentation from Cerner, we've noticed in our own testing that if there are multiple open encounters for a given patient and you're attempting to submit orders from the organizer level that using this method of order submission can lead to an error of unknown etiology where the orders will be directed to the wrong encounter despite properly identifying the destination encounter and passing it as an argument to the function. We have no discovered a fix, so our strategy is to disable ordering via this method from the organization level when multiple encounters are open. 