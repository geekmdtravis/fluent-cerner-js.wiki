# Function Signature

```typescript
async function manageAppointmentAsync(
  action: AppointmentAction,
  eventId: number
): Promise<AppointmentReturn>
```

# Parameters

1. `action` - the appointment action to take on the appointment (associated with an event identifier). 
    1. `check in` - check in to an appointment.
    2. `check out` - check out of an appointment.
    3. `cancel` - cancel an appointment.
    4. `no show` - mark an appointment as a no-show.
    5. `view appt dialog` - launch the appointment dialog view. 
    6. `view appt history` - launch the appointment history. view 
2. `eventId` - the event identifier associated with the appointment. 

# Resolves
`Promise<AppointmentReturn>`

Properties of the resolved object include:
- `inPowerChart` - indicates whether or not the call to this function was made in the PowerChart context.
- `success` - indicates whether or not the appointment management window was launched successfully.

# Rejects
While a TypeScript implementation will get the benefit of type safety to inform the compiler that only six `action`'s (described below) are allowed, if an invalid action is supplied, an `Error` is thrown (rejected). 


# Function-Specific Types

## `AppointmentAction`

```typescript
type AppointmentAction =
  | 'check in'
  | 'check out'
  | 'cancel'
  | 'no show'
  | 'view appt dialog'
  | 'view appt history';
```

## `AppointmentReturn`

```typescript
type AppointmentReturn = PowerChartReturn & {
  success: boolean;
};
```

### Properties
- `inPowerChart` - indicates whether or not the call to this function was made in the PowerChart context.
- `success` - indicates whether or not the appointment management window was launched successfully.

# Discern Native Implementation Details
`manageAppointmentAsync` implements the `DiscernObjectFactory` native function returning the `PEXSCHEDULINGACTIONS` COM object. The actions map to COM object methods as follows:

- `'check in'` &rarr; `CheckInAppointment`
- `'check out'` &rarr; `CheckOutAppointment`
- `'cancel'` &rarr; `CancelAppointment`
- `'no show'` &rarr; `NoShowAppointment`
- `'view appt dialog'` &rarr; `ShowView`
- `'view appt history'` &rarr; `ShowHistoryView`