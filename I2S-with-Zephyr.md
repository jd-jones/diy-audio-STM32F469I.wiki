### Using Zephyr's I2S subsystem in an application

Zephyr provides a high-level [API](https://docs.zephyrproject.org/latest/doxygen/html/group__i2s__interface.html) for I2S audio communication. The [Zephyr I2S doc page](https://docs.zephyrproject.org/latest/hardware/peripherals/audio/i2s.html) has some links to example applications. To use Zephyr's I2S subsystem, you need to do the following:
1. Define a [slab](https://docs.zephyrproject.org/latest/kernel/memory_management/slabs.html) of dynamic memory to be allocated for the transmitted data. Each block in the slab should correspond to a window of audio samples to be transmitted.
2. Call `i2s_configure(dev_i2s, I2S_DIR_TX, &i2s_cfg)` to configure the I2S stream in transmit mode.
3. Allocate the memory slab and fill each block with the samples to be transmitted.
4. Call `i2s_write(dev_i2s, tx_block[0], BLOCK_SIZE)` to write the first block to the i2s buffer. This function takes ownership of the memory block and will release it when all data are transmitted.
5. Call `i2s_trigger(dev_i2s, I2S_DIR_TX, I2S_TRIGGER_START)` to start transmission.
6. Call `i2s_write` on the remaining blocks in the memory slab.
7. When all the blocks have been transmitted, call `i2s_trigger(dev_i2s, I2S_DIR_TX, I2S_TRIGGER_DRAIN)` to drain the I2S transmit queue.

### Integrating the stm32f469i development board with Zephyr's I2S API

The stm32f469i's onboard MCU has multiple I2S modules and one SAI (serial audio interface) module. The SAI module is more general than the I2S because it is also compatible with the AC'97 and S/PDIF audio standards. On the stm32f469i, the audio codec's input is connected to the output of the SAI module (TODO: which actual pins are connected?).

Zephyr has an I2S driver that is compatible with F4 devices (`st,stm32-i2s`). It also has an SAI driver (`st,stm32-sai`), but this is only compatible with H7 devices.

#### STM32 SAI driver overview

The `st,stm32-sai` driver is implemented in [`zephyr/drivers/i2s/i2s_stm32_sai.c`](https://github.com/zephyrproject-rtos/zephyr/blob/1cb0b6a7ffa5f76daa873ec4345e8fe35380c5b3/drivers/i2s/i2s_stm32_sai.c). The toplevel entrypoints to Zephyr are the definition of the API and the device initialization function. The driver also implements `HAL_SAI_RxCpltCallback` and `HAL_SAI_TxCpltCallback`, which are required by ST's SAI HAL API (refer to UM1725 Section 59.2 from ST, linked in the wiki homepage).

Required by Zephyr (downstream/OS):
- `I2S_STM32_SAI_INIT`
- `i2s_stm32_sai_configure`
- `i2s_stm32_sai_trigger`
- `i2s_stm32_sai_write`
- `i2s_stm32_sai_read`

Required by ST HAL (upstream/hardware):
- `HAL_SAI_RxCpltCallback`
- `HAL_SAI_TxCpltCallback`

