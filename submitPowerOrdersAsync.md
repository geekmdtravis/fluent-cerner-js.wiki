Submit orders, including Power Orders, for a given user and encounter. This method of order submission lacks the ability to directly associate orders with nomenclature identifiers, which can be used to associate an order with a diagnosis. We have a basic framework in place to handle this in the future, but no timeline in which we'll handle this implementation. Please see the note below on `submitOrdersAsync` vs `submitPowerOrdersAsync`.

# Function Signature
```typescript
const submitPowerOrdersAsync = async (
  patientId: number,
  encounterId: number,
  orders: Array<StandaloneOrder | PowerPlanOrder>,
  orderOpts?: PowerOrdersOrderOpts,
  moewFlags?: Array<PowerOrdersMOEWFlags>,
  targetTab?: 'orders tab' | 'medications tab'
): Promise<SubmitPowerOrdersReturn>
```
# Parameters
1. `patientId` - the patient identifier to associate with the orders placed.
2. `encounterId`- the encounter identifier to associate with the orders placed.
3. `orders` - an array of the orders to place, which can be either the `PowerPlanOrder` type or the `StandaloneOrder` type. 
4. `orderOpts` - (optional)
5. `moewFlags` - (optional)
6. `targetTab` - (optional)

# Resolves
`Promise<SubmitPowerOrdersReturn>`

Properties of this resolved object include: 
- `inPowerChart`
- `status`
- `ordersPlaced`


# `submitOrdersAsync` vs `submitPowerOrdersAsync`
Warning, there is quite a bit of overlap between `submitOrdersAsync` and `submitPowerOrdersAsync`, but unfortunately we've not yet come up with a simple solution for reducing this to one function. In short, the underlying COM object powering `submitPowerOrdersAsync` can do almost all things that the underlying Discern Native function `MPAGES_EVENT` with the `ORDERS` directive can do plus create Power Orders, however it does not support including nomenclature identifiers (a means of associating an order to a diagnosis or diagnoses) in the order. As such, we've chosen to keep both methods of submitting orders. Specifically, this method (`submitPowerOrdersAsync`) may be used preferentially when a developer wants to submit Power Orders with a silent sign flag.