# Overview

```
Module Name:  Nexx360 Bid Adapter
Module Type:  Bidder Adapter
Maintainer: gabriel@nexx360.io
```

# Description

Connects to Nexx360 network for bids.

To use us as a bidder you must have an account and an active "tagId"  or "placement" on our Nexx360 platform.

# Test Parameters

## Web

### Display
```
var adUnits = [
   // Banner adUnit
   {
      code: 'banner-div',
      mediaTypes: {
        banner: {
          sizes: [[300, 250], [300,600]]
        }
      },
      bids: [{
         bidder: 'nexx360',
         params: {
            tagId: 'testnexx'
         }
       }]
   },
];
```

### Video Instream
```
    var videoAdUnit = {
        code: 'video1',
        mediaTypes: {
            video: {
                playerSize: [640, 480],
                context: 'instream'
            }
        },
        bids: [{
            bidder: 'nexx360',
            params: {
              tagId: 'testnexx'
            }
        }]
    };
```

# Configuration

## Disabling slot size measurement

By default the adapter looks up each ad unit's slot element (`params.divId`, or the ad unit code) and
measures it with `getBoundingClientRect`, sending its size and CSS max size in `imp.ext.dimensions`. This
forces a layout. Publishers can skip it per bidder; `divId` is still sent:

```javascript
pbjs.setBidderConfig({
  bidders: ['nexx360'], // or an alias, e.g. 'revenuemaker'
  config: {
    slotDimensionsEnabled: false
  }
});
```
