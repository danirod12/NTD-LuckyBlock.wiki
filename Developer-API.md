## Content
* Check build version

## Getting started

I change the API sometimes. Last big update was at **2.1.0 version**, _build 35_
So i suggest you to check plugin build before make your plugin that use my API
You can get build number from main class `me.DenBeKKer.ntdLuckyBlock.LBMain`, import it

Example:
``` if(LBMain.getBuild() < 35) {
       getLogger().log(Level.SEVERE, "You must use plugin version 2.1.0 (build 35) or higher");
    }
```
