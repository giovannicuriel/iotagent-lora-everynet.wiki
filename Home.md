Welcome to iotagent-lora-everynet wiki
======================================

This wiki is intended to explain all the tiny details of this iotagent - how it
is built, how its code works, what should be done, among other things.

```javascript
class CacheEntry {
  public id: string;
  public tenant: string;


  constructor(id: string, tenant: string) {
    this.id = id;
    this.tenant = tenant;
  }
};
```