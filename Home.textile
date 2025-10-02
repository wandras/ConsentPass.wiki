# ConsentPass

**A singleton JavaScript class to manage consent-based execution of callbacks (tags) with OneTrust integration.**

---

## Overview

`ConsentPass` provides a unified way to execute or schedule JavaScript callbacks based on user consent preferences.  
It ensures operations are executed only if the required consent has been granted, or queued for execution once consent is received.  

The class is implemented as a **singleton** and attached to the `window.wa` namespace, preventing multiple instances and preserving its internal state (queues and static properties).  

---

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

---

## Installation

Include the script in your project or import via your module bundler:

```javascript
// Ensure namespace exists
window.wa = window.wa || {};
window.wa.consentPass = new wa.ConsentPass();


## Usage
Run a callback with a consent type

```javascript
wa.consentPass.runWithConsent('STRICTLY_NECESSARY', function(type) {
    console.log('Executing strictly necessary operations for consent type:', type);
});


- Executes immediately if consent is granted.
- Queues the callback if consent is not yet granted.

