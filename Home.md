# ConsentPass

**A singleton JavaScript class to manage consent-based execution of callbacks (tags) with OneTrust integration.**

---

## Overview

`ConsentPass` provides a unified way to execute or schedule JavaScript callbacks based on user consent preferences.  
It ensures operations are executed only if the required consent has been granted, or queued for execution once consent is received.  

The class is implemented as a **singleton** and attached to the `window.wa` namespace, preventing multiple instances and preserving its internal state (queues and static properties).  

## Features

- Singleton pattern: ensures a single instance is used across the application.
- Consent management for four types:
  - `STRICTLY_NECESSARY`
  - `PERFORMANCE`
  - `FUNCTIONAL`
  - `TARGETING`
- Automatic queueing of callbacks until consent is granted.
- Integration with OneTrust cookies (`OptanonConsent`) to read current user consents.
- Dynamic updating of consent state and execution of queued callbacks when consents change.
- Utility methods to query consent values, types, and codes.
- Optional connection to a dataLayer for analytics or tag management purposes.
- Styled console logs for debugging.

## Installation

Include the script in your project or import via your module bundler:

```javascript
// Ensure namespace exists
window.wa = window.wa || {};
window.wa.consentPass = new wa.ConsentPass();
```

## Usage

### Run a callback with a consent type

```javascript
wa.consentPass.runWithConsent('STRICTLY_NECESSARY', function(type) {
    console.log('Executing strictly necessary operations for consent type:', type);
});
```

### Check consent values

```javascript
let consents = wa.consentPass.getConsents();
console.log(consents); 
// Example output: { STRICTLY_NECESSARY: true, PERFORMANCE: false, FUNCTIONAL: false, TARGETING: false }
```

### Query individual consent

```javascript
let functionalConsent = wa.consentPass.getConsent('FUNCTIONAL');
console.log(functionalConsent); // true / false / undefined

let targetingConsent = wa.consentPass.getConsentByCode('C0004');
console.log(targetingConsent); // true / false / undefined
```

### Get consent codes and types

```javascript
let types = wa.consentPass.getConsentTypes();
// ['STRICTLY_NECESSARY', 'PERFORMANCE', 'FUNCTIONAL', 'TARGETING']

let codes = wa.consentPass.getConsentCodes();
// ['C0001', 'C0002', 'C0003', 'C0004']
```

### DataLayer integration

```javascript
wa.consentPass.setDataLayer(window.utag_data); // optional, default is window.utag_data
```

After setting a dataLayer, consent states are exposed as properties:

```javascript
console.log(window.utag_data.consent_strictly_necessary); // true / false
console.log(window.utag_data.consent_functional); // true / false
```

## Internal Mechanics

- **Queues:** Each consent type maintains a queue of callbacks to run when consent is granted.
- **Consent mapping:** Reverse map (`code → type`) created for efficient lookup.
- **OneTrust integration:** Reads consent state from `OptanonConsent` cookie using `fetchConsents` and `parseCookieConsents`.
- **Event listener:** Hooks into `window.OptanonWrapper` to detect consent changes and execute queued callbacks.

## Example Scenario

```javascript
wa.consentPass.runWithConsent('TARGETING', () => {
    // fire advertising tag only after targeting consent is accepted
    console.log('Targeting consent granted, firing ad tag...');
});
```

- If consent is not yet granted, the callback is queued.  
- When the user accepts, `OptanonWrapper` triggers execution automatically.
