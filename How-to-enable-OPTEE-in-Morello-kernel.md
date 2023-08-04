1. Follow these steps to run kernel using [Morello-SDK](https://git.morello-project.org/morello/morello-sdk/-/blob/morello/docs/docs/LINUX-KERNEL.md) container and stop before this step `make mrproper && make morello_transitional_pcuabi_defconfig && make`

2. Enable `CONFIG_TEE` and `CONFIG_OPTEE` in `linux/arch/arm64/configs/morello_transitional_pcuabi_defconfig` file.

```
CONFIG_TEE=y							
CONFIG_OPTEE=y

```

NOTES: 

CONFIG_TEE: depends on: [CONFIG_HAVE_ARM_SMCCC](https://cateee.net/lkddb/web-lkddb/HAVE_ARM_SMCCC.html) || [CONFIG_COMPILE_TEST](https://cateee.net/lkddb/web-lkddb/COMPILE_TEST.html) || [CONFIG_CPU_SUP_AMD](https://cateee.net/lkddb/web-lkddb/CPU_SUP_AMD.html)

CONFIG_OPTEE: depends on: ( [CONFIG_HAVE_ARM_SMCCC](https://cateee.net/lkddb/web-lkddb/HAVE_ARM_SMCCC.html) ) && ( [CONFIG_MMU](https://cateee.net/lkddb/web-lkddb/MMU.html) )

3. Compile Morello kernel ` make mrproper && make morello_transitional_pcuabi_defconfig && make `.

4. Start setting up optee using [this steps](https://optee.readthedocs.io/en/latest/building/gits/build.html#get-and-build-the-solution),

In particular:
```
mkdir -p <optee-project>
cd <optee-project>
repo init -u https://github.com/OP-TEE/manifest.git -m fvp.xml
repo sync -j4 --no-clone-bundle

```

5. Then install the [morello FVP ](https://linux.morello-project.org/docs/intro/):

```
mkdir -p <optee-project>/morello
cd <optee-project>/morello
wget -O FVP_Morello_0.11_34.tgz https://developer.arm.com/-/media/Arm%20Developer%20Community/Downloads/OSS/FVP/Morello%20Platform/FVP_Morello_0.11_34.tgz?rev=5f34837ae6c14ede8493dfc24c9af397&hash=862883120C5638E0B3C5ACA6FDDC5558021E1886

tar -xzvf FVP_Morello_0.11_34.tgz
./FVP_Morello.sh --force --destination ./FVP_Morello

```
Please answer with one of: 'yes' or 'no/quit'
Do you agree to the above terms and conditions? yes

6. Then clone the relevant firmware for the board in <optee-project>:

```
cd <optee-project>
git clone https://git.morello-project.org/morello/fvp-firmware.git

``

