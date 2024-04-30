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

# **WARNING: Using `fluent-cerner-js` in PowerChart Environment**

The `fluent-cerner-js` tool is designed to integrate with Discern Native 
functions within the PowerChart environment. However, due to the 
variability of environmental configurations and customization options 
available in PowerChart, usage of this tool may require experimentation 
with different argument combinations.

**Important Notes:**

1. **Unpredictable Behavior**: The behavior of `fluent-cerner-js` may vary
depending on your specific PowerChart configuration. This means that 
errors or unexpected results may occur when using the tool.
2. **PowerChart Crashes**: In some cases, using this tool may cause 
PowerChart to crash or become unstable. We recommend exercising caution 
and testing the tool in a controlled environment before deploying it in 
production.
3. **Error Handling**: The `fluent-cerner-js` tool does not guarantee 
error handling for all possible scenarios. As such, you may encounter 
errors that are difficult to diagnose or troubleshoot.

**Before Using:**

1. Read the documentation and usage guidelines carefully to understand how
to effectively use this tool.
2. Test the tool in a controlled environment before deploying it in 
production.
3. Be prepared to troubleshoot issues and adjust your PowerChart 
configuration as needed.

By using `fluent-cerner-js`, you acknowledge that you have read and 
understood these warnings and take full responsibility for any issues or 
consequences that may arise from its use.

