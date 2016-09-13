Background
===

Most of the I2C slave devices are accessed through BMC (Baseboard Management Controller) with IPMI master write-read command in physical server. In virtual BMC system, there should be able to emulate an I2C device, and should provide the ability to read/write the I2C devices. 

How to add MC
===

1. mc_add &lt; address &gt; &lt; ... &gt; ...
2. mc_enable &lt; address &gt;

How to add I2C slave device and data
===

mc_add_i2c_data &lt; mc address &gt; &lt; bridged mc address &gt; &lt; i2c slave addr &gt; &lt; offset or command code &gt; &lt; data length &gt; data ...

**Note:** mc address is the BMC address, bridged mc address is the target MC handling the request, MC will receive the request from users, and then forward the request to the bridged mc. 

__Example__:

mc_add_i2c_data 0x20 0x68 0xb0 0x9c 0x05 data 'C 'H 'I 'N 'A