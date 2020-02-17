Welcome to the zbrew wiki!
The zbrew repositories are divided into 3 groups:
* zbrew Core Tool Repository (zbrew repository)
* zbrew Continuous Integration and Continuous Deployment Repository (zbrew-cicd repository)
* zbrew Product Installation and Configuration Repositories

## Product Installation and Configuration Repositories

* zbrew-eqa    _eqae20_      z/OS Debugger 14.2.0
* zbrew-fek    _fek311_     z/OS Explorer 3.1.1
* zbrew-fek    _fek320_      z/OS Explorer 3.2.0
* zbrew-bgz    _bgz106_      DBB 1.0.6
* zbrew-igy    _igy630_      Cobol 6.3.0
* zbrew-zhw    _zhw110_     Hello World IVP

The _italicized_ text above refer to the software acronym. The word "acronym" is used throughout this document and refers to one of the above or other supported zbrew software products.

In order to install software you must have ordered it from ShopZ and downloaded the software to z/OS Unix System Services.
By default _zbrew_ will look for the software in **/tmp/smpnts.**_XXXXXX_ (where _XXXXXX_ is the software acronym above).
If you want to download the software to an alternate location (not /tmp) you can update _../zbrew/properties/zbrewprops.json_ and set ZBREW_TMP to the location of your choice. You can also export these settings as variables to override. (eg export ZBREW_TMP=/mytmp)

### The order file:
After ordering software via ShopZ you will need to create an order file, which by default zbrew will look for in an order folder of your home directory (eg /u/ibmuser/order/eqae20order.json). You can obtain the information for the order file from the RFNJOBH job (HTTPS download job from the ShopZ order).
Here is a sample order file for eqaae20

```{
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
```

### Requisite Checking
Some setup will also be required in order to satisfy requisite checking.
_../zbrew/properties/globalprops.json_ contains values that may need to be set depending on the z/OS release you are running. Values that must be set are _CEE2x0_CSI_ (where x is 2, 3, or 4 .. relating to z/OS 2.2, 2.3, 2.4).
For ADCD systems _CEE2x0_CSI_ can be set to _MVS.GLOBAL.CSI_
On ADCD systems _ASM160_CSI_ can also be set to _MVS.GLOBAL.CSI_

Other values in _globalprops.json_ may need to be customized as well. The default values are set for ADCD based z/OS systems.

###Installation of Software

* zbrew install eqae20  (for IBM Debug Tool: repo => zbrew-eqa) 
* zbrew install fek320  (for IBM z/OS Explorer 3.2.0: repo => zbrew-fek)
* zbrew install fek311 (for IBM z/OS Explorer 3.1.1: repo => zbrew-fek)
* zbrew install bgz106 (for IBM Dependency Based Build: repo => zbrew-bgz)
* zbrew install zhw110 (for "hello world" sample/IVP: repo => zbrew-zhw)

You must clone the appropriate Repository to install any of the above.

### The Install steps
* **zbrew install** runs through the following internal steps (in order as listed):
* **prodreq** - requisite checking
* **smpconfig** - create and prime the SMP/E Zones
* **receive** - perform an SMP/E Receive (either download from SHOPZ or use the local USS file)
* **smpcrdddef** - Create product specific DDDEF entries in the SMP/E Zones
* **proddsalloc** - Create product specific datasets (Sequential, PDS, PDSE or ZFS) and USS Filesystems
* **smpapplycheck** - Run SMP/E Apply Check
* **smpapply** - Run SMP/E Apply
* **smpacceptcheck** - Run SMP/E Accept Check
* **smpaccept** - Run SMP/E Accept

The Install is restartable using the _-r_ option at any of the above steps. For example, to restart the install of debug at the _smpconfig_ step (bypassing the _requisite_ check) you could run:
`zbrew -r smpconfig install eqae20`

Note that `zbrew install` will perform the above actions on BASE FUNCTIONS only. PTF's can be applied as well using a different function (see zbrew update function below).

### zbrew options
* **-c**: clean up any existing files before install (existing files deleted)  
* **-r**: restart (restart only works in conjunction with the "install" function and only with the above mentioned install steps)
* **-v**: verbose output

### Other zbrew fuctions
**zbrew uninstall acronym**: Uninstall software (all product and SMP/E datasets/filesystems are deleted)
**zbrew smpreceiveptf acronym**: Receive a PTF into the SMP/E Global zone from a z/OS dataset (seq or pds). 
* For example: 
* **zbrew smpreceiveptf eqae20 ibmuser.sequential.debug.ptf** 
* **zbrew smpreceiveptf eqae20 ibmuser.pds.debug.ptfs(ptf0001)**
* Note:when using a PDS only a single PTF can be received at a time, so multiple iterations may be required.
**zbrew update acronym**: Apply-check and Apply all received PTFs in the Global zone
**zbrew xxxxxx acronym:** (where xxxxxx is any of the _install steps_ listed above, however, note that only the single step is executed)
**zbrew accept acronym**: Accept-check and Accept all applied PTFs (not yet implemented)
**zbrew configure acronym**: Run post-apply steps to enable software functionality (in some cases this is an IVP only)



