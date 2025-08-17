### Using Zephyr's I2S subsystem in an application

Zephyr provides a high-level [API](https://docs.zephyrproject.org/latest/doxygen/html/group__i2s__interface.html) for I2S audio communication. The [Zephyr I2S doc page](https://docs.zephyrproject.org/latest/hardware/peripherals/audio/i2s.html) has some links to example applications. To use Zephyr's I2S subsystem, you need to do the following:
1. Define a [slab](https://docs.zephyrproject.org/latest/kernel/memory_management/slabs.html) of dynamic memory to be allocated for the transmitted data. Each block in the slab should correspond to a window of audio samples to be transmitted.
2. Call `i2s_configure(dev_i2s, I2S_DIR_TX, &i2s_cfg)` to configure the I2S stream in transmit mode.
3. Allocate the memory slab and fill each block with the samples to be transmitted.
4. Call `i2s_write(dev_i2s, tx_block[0], BLOCK_SIZE)` to write the first block to the i2s buffer. This function takes ownership of the memory block and will release it when all data are transmitted.
5. Call `i2s_trigger(dev_i2s, I2S_DIR_TX, I2S_TRIGGER_START)` to start transmission.
6. Call `i2s_write` on the remaining blocks in the memory slab.
7. When all the blocks have been transmitted, call `i2s_trigger(dev_i2s, I2S_DIR_TX, I2S_TRIGGER_DRAIN)` to drain the I2S transmit queue.

### Writing a driver that implements Zephyr's I2S API

todo