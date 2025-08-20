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

The `st,stm32-sai` driver is implemented in [`zephyr/drivers/i2s/i2s_stm32_sai.c`](https://github.com/zephyrproject-rtos/zephyr/blob/1cb0b6a7ffa5f76daa873ec4345e8fe35380c5b3/drivers/i2s/i2s_stm32_sai.c). TThe driver also implements `HAL_SAI_RxCpltCallback` and `HAL_SAI_TxCpltCallback`, which are required by ST's SAI HAL API (refer to UM1725 Section 59.2 from ST, linked in the wiki homepage).

Required by Zephyr (downstream/OS):
- `I2S_STM32_SAI_INIT`
- `i2s_stm32_sai_configure`
- `i2s_stm32_sai_trigger`
- `i2s_stm32_sai_write`
- `i2s_stm32_sai_read`

Required by ST HAL (upstream/hardware):
- `HAL_SAI_RxCpltCallback`
- `HAL_SAI_TxCpltCallback`

Let's walk through the driver.

The driver is compatible with any devicetree node `st,stm32-sai`.
``` c
#define DT_DRV_COMPAT st_stm32_sai
```

The toplevel entrypoint to Zephyr applications is the of the API, which is defined below. Each of `i2s_stm32_sai_configure`, etc. is a function defined in the the driver file. We will come back to these functions later.
``` c
static DEVICE_API(i2s, i2s_stm32_driver_api) = {
	.configure = i2s_stm32_sai_configure,
	.trigger = i2s_stm32_sai_trigger,
	.write = i2s_stm32_sai_write,
	.read = i2s_stm32_sai_read,
};
```

Before we can call any of these functions from a Zephyr application, the driver needs to be initialized. In this file the driver tells Zephyr to run a macro called `I2S_STM32_SAI_INIT` on every compatible devicetree node that is enabled (`status = "okay"`).
``` c
DT_INST_FOREACH_STATUS_OKAY(I2S_STM32_SAI_INIT)
```

The macro `I2S_STM32_SAI_INIT` initializes the main structures that will be used by the driver. It looks like this:
``` c
#define I2S_STM32_SAI_INIT(index)                                                                  \
                                                                                                   \
	PINCTRL_DT_INST_DEFINE(index);                                                             \
                                                                                                   \
	static const struct stm32_pclken clk_##index[] = STM32_DT_INST_CLOCKS(index);              \
                                                                                                   \
	struct i2s_stm32_sai_data sai_data_##index = {                                             \
		.hsai =                                                                            \
			{                                                                          \
				.Instance = (SAI_Block_TypeDef *)DT_INST_REG_ADDR(index),          \
				.Init.OutputDrive = SAI_OUTPUTDRIVE_DISABLE,                       \
				.Init.FIFOThreshold = SAI_FIFOTHRESHOLD_FULL,                      \
				.Init.SynchroExt = SAI_SYNCEXT_DISABLE,                            \
				.Init.CompandingMode = SAI_NOCOMPANDING,                           \
				.Init.TriState = SAI_OUTPUT_NOTRELEASED,                           \
			},                                                                         \
		COND_CODE_1(DT_INST_DMAS_HAS_NAME(index, tx),                                     \
			(SAI_DMA_CHANNEL_INIT(index, tx, MEMORY, PERIPHERAL)),                  \
		(SAI_DMA_CHANNEL_INIT(index, rx, PERIPHERAL, MEMORY)))};                     \
                                                                                                   \
	struct i2s_stm32_sai_cfg sai_config_##index = {                                            \
		.pincfg = PINCTRL_DT_INST_DEV_CONFIG_GET(index),                                   \
		.pclken = clk_##index,                                                             \
		.pclk_len = DT_INST_NUM_CLOCKS(index),                                             \
		.pcfg = PINCTRL_DT_INST_DEV_CONFIG_GET(index),                                     \
		.mclk_enable = DT_INST_PROP(index, mclk_enable),                                   \
		.mclk_div = (enum mclk_divider)DT_ENUM_IDX(DT_DRV_INST(index), mclk_divider),      \
		.synchronous = DT_INST_PROP(index, synchronous),                                   \
	};                                                                                         \
                                                                                                   \
	DEVICE_DT_INST_DEFINE(index, &i2s_stm32_sai_initialize, NULL, &sai_data_##index,           \
			      &sai_config_##index, POST_KERNEL, CONFIG_I2S_INIT_PRIORITY,          \
			      &i2s_stm32_driver_api);                                              \
                                                                                                   \
	K_MSGQ_DEFINE(queue_##index, sizeof(struct queue_item), CONFIG_I2S_STM32_SAI_BLOCK_COUNT,  \
		      4);
```

Let's zoom in on the last part:
``` c
#define I2S_STM32_SAI_INIT(index)                                                                  \
	[...]                                                                                      \
	DEVICE_DT_INST_DEFINE(index, &i2s_stm32_sai_initialize, NULL, &sai_data_##index,           \
			      &sai_config_##index, POST_KERNEL, CONFIG_I2S_INIT_PRIORITY,          \
			      &i2s_stm32_driver_api);
```
This defines the Zephyr [device](https://docs.zephyrproject.org/latest/doxygen/html/device_8h.html) instance. 

``` c
#define SAI_DMA_CHANNEL_INIT(index, dir, src_dev, dest_dev)                                        \
	.stream = {                                                                                \
		.dma_dev = DEVICE_DT_GET(STM32_DMA_CTLR(index, dir)),                              \
		.dma_channel = DT_INST_DMAS_CELL_BY_NAME(index, dir, channel),                     \
		.reg = (DMA_TypeDef *)DT_REG_ADDR(                                                 \
			DT_PHANDLE_BY_NAME(DT_DRV_INST(index), dmas, dir)),                        \
		.dma_cfg =                                                                         \
			{                                                                          \
				.dma_slot = STM32_DMA_SLOT(index, dir, slot),                      \
				.channel_direction = src_dev##_TO_##dest_dev,                      \
				.dma_callback = dma_callback,                                      \
			},                                                                         \
		.stream_start = stream_start,                                                      \
		.queue_drop = queue_drop,                                                          \
	}
```