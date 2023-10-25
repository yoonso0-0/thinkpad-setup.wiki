
Using package manager : [link](https://www.intel.com/content/www/us/en/docs/vtune-profiler/installation-guide/2023-0/package-managers.html)
* Follow the instruction (e.g. for `apt`)
* Follow the post-installation steps


Error message
```
Warning:  the following driver(s) were not found loaded in the kernel:  sep5.

Warning:  no vtsspp driver was found loaded in the kernel.

Warning:  no socwatch driver was found loaded in the kernel.


Warning:  the following driver(s) were not found loaded in the kernel:  socperf3.


The PAX service is not loaded anymore.
PYTHON is set to python3
Detecting Secure Boot status...
Secure Boot is enabled
---------------------    Loading PAX driver    --------------------- 
Detecting Secure Boot status...
Secure Boot is enabled
Checking for PMU arbitration service (PAX) ... not detected.
Attempting to start PAX service ...
Executing: insmod ./pax/pax-x32_64-6.2.0-35-genericsmp.ko
insmod: ERROR: could not insert module ./pax/pax-x32_64-6.2.0-35-genericsmp.ko: Key was rejected by service

ERROR: pax driver failed to load!


The driver must be signed because MODULE_SIG_FORCE kernel config is set on the system.


ERROR: failed to start or connect to required PAX service

```

