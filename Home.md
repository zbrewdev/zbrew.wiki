Welcome to the zbrew wiki!

Repo Name   Acronynm     Description    
* zbrew-eqa    eqae20      z/OS Debugger 14.2.0
* zbrew-fek    fek311      z/OS Explorer 3.1.1
* zbrew-fek    fek320      z/OS Explorer 3.2.0
* zbrew-bgz    bgz106      DBB 1.0.6
* zbrew-igy    igy630      Cobol 6.3.0
* zbrew-zhw    zhw110      Hello World IVP

In order to install software you must have ordered it from ShopZ and downloaded the software to z/OS USS
By default zbrew will look for the software in /tmp/smpnts.XXXXXX (where XXXXXX is the software acronym above).
If you want to download the software to an alternate location (not /tmp) you can update ../zbrew/properties/zbrewprops.json and set ZBREW_TMP to the location of your choice. You can also export these settings as variables to override. (eg export ZBREW_TMP=/mytmp)

**The order file:**
After ordering software via ShopZ you will need to create an order file, which by default zbrew will look for in an order folder of your home directory (eg /u/ibmuser/order/eqae20order.json). You can obtain the information for the order file from the RFNJOBH job (HTTPS download job from the ShopZ order).
Here is a sample order file for eqaae20

{
  "software": [{
  "name":"EQAE20",
  "order":{
   "SMPE_DELIVERY":"SHOPZ",
   "SMPE_FTPHOST":"deliverycb-mul.dhe.ibm.com",
   "SMPE_FTPUSER":"P1234567B",
   "SMPE_FTPPW":"abcdefg12345zzz",
   "SMPE_FTPFILE":"2019112150571/PROD/GIMPAF.XML",
   "SMPE_FTPHASH":"6FE4FB4C0A17C0F719E991307BC62A4384F5BC71",
   "SMPE_FTPID":"STP54454"
                 }
 }]
}

**Pre-Requisite Checking:**
Some setup will also be required in order to satisfy pre-requisite checking.
../zbrew/properties/globalprops.json contains values that may need to be set depending on the z/OS release you are running. Values that must be set are CEE2x0_CSI (where x is 2, 3, or 4 .. relating to z/OS 2.2, 2.3, 2.4).
For ADCD systems this value can be set to MVS.GLOBAL.CSI. 
ASM160_CSI can also be set to MVS.GLOBAL.CSI

Other values in globalprops.json may need to be customized as well, the default values are set for ADCD based z/OS systems.


**Installation of Software:**

zbrew install eqae20  (for debug .. repo => zbrew-eqa) 
zbrew install fek320  (for z/OS Explorer 3.2.0 .. repo => zbrew-fek)
zbrew install fek311 (for z/OS Explorer 3.1.1 .. repo => zbrew-fek)
zbrew install bgz106 (for DBB .. repo => zbrew-bgz)
zbrew install zhw110 (for "hello world" sample/IVP .. repo => zbrew-zhw)

You must clone the appropriate Repo to perform any of the above.

 
