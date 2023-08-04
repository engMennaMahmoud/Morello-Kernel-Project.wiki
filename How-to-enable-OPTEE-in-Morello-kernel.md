1. Follow these steps to run kernel using [Morello-SDK](https://git.morello-project.org/morello/morello-sdk/-/blob/morello/docs/docs/LINUX-KERNEL.md) container and stop before this step `make mrproper && make morello_transitional_pcuabi_defconfig && make`

2. Enable `CONFIG_TEE` and `CONFIG_OPTEE` in `morello_transitional_pcuabi_defconfig` file using this `vim 
