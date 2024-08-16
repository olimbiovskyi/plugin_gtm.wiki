# plugin_gtm Wiki

## Overview

This plugin provides a flexible and extendable framework for handling Google Tag Manager (GTM) events within a Salesforce Commerce Cloud (SFCC) environment. Events are categorized into two main groups: **page load events** and **interaction events**.

## Covered Namespaces

The following namespaces can be utilized for events:

- `home`
- `content`
- `cart`
- `checkout`
- `storelocator`
- `account`
- `error`
- `pdp`
- `clp`
- `plp`
- `orderconfirmation`
- `search`
- `nosearchresult`

Namespaces can be extended with the `config/pageTypes.js` file.

## Event Groups

### Page Load Events

Events triggered once the page is fully loaded are managed in the `pageViewHandlers.js` file.

### Interaction Events

Events triggered based on customer interactions on the website (clicks, actions, etc.) are managed in the `interactionHandlers.js` file.

## Configuration

### Default Configuration

All events related to namespaces are defined in the `eventsConfig.js` file.

```javascript
module.exports = {
    global: {
        events: {
            pageViewEvents: [
                'viewGlobal',
                'viewPromotion'
            ],
            interactionEvents: [
                'addToCart',
                'removeFromCart',
                'selectItem',
                'selectPromotion',
            ]
        }
    },
    pages: {
        pdp: {
            pageViewEvents: [
                'viewItem'
            ],
            interactionEvents: []
        },
        // More page-specific configurations...
    }
};
```

## Extending the Plugin

### Extending the Configuration

To extend the configuration in a project, the `deepAssign` helper function from `util.js` should be used.

#### Example:

```javascript
// plugin_gtm - alias to the plugin_gtm cartridge
var util = require('plugin_gtm/analytics/gtm/util');
var base = require('plugin_gtm/analytics/gtm/eventsConfig');
var extendedConfig = util.deepAssign(base, {
    global: {
        events: {
            pageViewEvents: [
                'helloWorld'
            ]
        }
    }
});

module.exports = extendedConfig;
```

The `helloWorld` event will be added to the configuration along with all base events.

### Extending or Overriding Handlers

If there is a need to extend or override existing handlers from `interactionHandlers.js` or `pageViewHandlers.js`, the respective file should be created in the project and the following code should be used:

#### `interactionHandlers.js`:

```javascript
var base = require('plugin_gtm/analytics/gtm/interactionHandlers');
var interactionHandlers = Object.assign(base, {
    helloWorld() {
        // Custom handler code should be added here
    }
});

module.exports = interactionHandlers;
```

#### `pageViewHandlers.js`:

```javascript
var base = require('plugin_gtm/analytics/gtm/pageViewHandlers');
var pageViewHandlers = Object.assign(base, {
    helloWorld() {
        // Custom handler code should be added here
    }
});

module.exports = pageViewHandlers;
```

## Backend Models

### Main Models

The `gtm` folder contains three primary models:
- `customerData.js`
- `globalData.js`
- `productData.js`

### Extending Backend Models

To extend `customerData` in a project:

```javascript
var base = module.superModule;

function CustomerData(currentCustomer) {
    base.call(this, currentCustomer);
    this.newProperty = 'yourValue';
}

CustomerData.prototype = Object.create(base.prototype);

CustomerData.prototype.getCustomerEmail = function(email) {
    // Custom code should be added here
};

module.exports = CustomerData;
```

`globalData.js` and `productData.js` can be extended in a similar manner.