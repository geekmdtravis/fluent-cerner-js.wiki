# Introduction
The `fluent-cerner-js` library is a simplified set of utility functions which wraps the Cerner Discern _native functions_ and _COM objects_ (DNC) in the context of an MPage served inside of PowerChart. 

This wiki will provider users with documentation to support the API. 

Of note, this library does **not** support the entire set of DNC. As of now, it supports the highest value and most commonly used actions. 

# Functionality Overview

The following groups of functionality are provided as first class citizens of the `fluent-cerner-js` library. 

- AJAX Requests to CCL endpoints
    - `makeCclRequestAsync`
- Appointment Management
    - `manageAppointmentAsync`
- Application Targeting
    - `openApplicationAsync`
    - `openOrganizerTabAsync`
    - `openPatientTabAsync`
    - `openWebsiteByUrlAsync`
- Document Management
    - `addAdendumToDocumentAsync`
    - `createNewDocumentAsync`
    - `launchClinicalNoteAsync`
    - `launchPowerFormAsync`
    - `launchPowerNoteAsync`
- Encounter Management
    - `getValidEncountersAsync`
- Patient Discharge
    - `launchPatientDischargeAsync`
- Patient Education
    - `launchPatientEducationAsync`
- Placing Orders
    - `submitOrdersAsync`
    - `submitPowerOrdersAsync`

In this wiki, each function will have it's own page. The library has been designed in such a way that, generally speaking, type locality is enforced. So, you can find information about types relevant to a function in the wiki page for that function. There are a few high-level types, however, and they will be explained in their own page entitled _Global Types_. 