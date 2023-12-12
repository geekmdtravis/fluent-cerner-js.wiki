# `PowerChartReturn`
Because many developers will work in a local development environment where the DNC objects are not available as PowerChart is out of context, we wanted a simplified method for capturing errors thrown consequent to being out of PowerChart's context. And, because this is expected, rather than continuing to propagate those errors to the user we've decided to create a simple `boolean` property named `inPowerChart` that every function will return.   

```typescript
export type PowerChartReturn = {
  inPowerChart: boolean;
};
```

`PowerChartReturn` will be inherited or implemented by every function's return type. If a user calls a function outside of PowerChart, `inPowerChart` will return `false`, otherwise, it returns `true`. 

# `MPageEventReturn`
The Discern native function `MPAGE_EVENT` is used widely, and in each instance a somewhat cryptic _event string_ is required as an argument to the function call. This event string is returned to the user for inspection, often for testing purposes. 

```typescript
export type MPageEventReturn = PowerChartReturn & {
  eventString: string;
};
```

As you can see above, it inherits from `PowerChartReturn`. 

# `ApplinkReturn`
Similar to the `MPAGE_EVENT` Discern native function, the `APPLINK` Discern native function is widely used. Additionaly, the Discern engine will return a value (again, somewhat cryptic) that indicates whether or not the user's input was good. There are no additional details provided, however. This somewhat cryptic return value was transformed into a simple boolean property named `badInput`. 
```typescript
export type ApplinkReturn = MPageEventReturn & { badInput: boolean };
```

As you can see above, it inherits from `PowerChartReturn`. If the Discern engine determines the user input was bad, the `badInput` property will return `true`, otherwise it will return `false`. 