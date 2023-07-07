
#### To test Security configurations for Morello Kernel, enable the configurations which are disabled in the default and vice verse.

## The Default Security Configurations:
```
# Security options
#
CONFIG_KEYS=y
# CONFIG_KEYS_REQUEST_CACHE is not set
# CONFIG_PERSISTENT_KEYRINGS is not set
# CONFIG_TRUSTED_KEYS is not set
# CONFIG_ENCRYPTED_KEYS is not set
# CONFIG_KEY_DH_OPERATIONS is not set
# CONFIG_SECURITY_DMESG_RESTRICT is not set
CONFIG_SECURITY=y
# CONFIG_SECURITYFS is not set
# CONFIG_SECURITY_NETWORK is not set
# CONFIG_SECURITY_PATH is not set
CONFIG_HAVE_HARDENED_USERCOPY_ALLOCATOR=y
# CONFIG_HARDENED_USERCOPY is not set
# CONFIG_FORTIFY_SOURCE is not set
# CONFIG_STATIC_USERMODEHELPER is not set
# CONFIG_SECURITY_SMACK is not set
# CONFIG_SECURITY_TOMOYO is not set
# CONFIG_SECURITY_APPARMOR is not set
# CONFIG_SECURITY_LOADPIN is not set
# CONFIG_SECURITY_YAMA is not set
# CONFIG_SECURITY_SAFESETID is not set
# CONFIG_SECURITY_LOCKDOWN_LSM is not set
# CONFIG_SECURITY_LANDLOCK is not set
CONFIG_INTEGRITY=y
# CONFIG_INTEGRITY_SIGNATURE is not set
CONFIG_INTEGRITY_AUDIT=y
# CONFIG_IMA is not set
# CONFIG_IMA_SECURE_AND_OR_TRUSTED_BOOT is not set
# CONFIG_EVM is not set
CONFIG_DEFAULT_SECURITY_DAC=y
CONFIG_LSM="landlock,lockdown,yama,loadpin,safesetid,integrity,bpf"
```
## The configurations that compiled without error:

```
#CONFIG_KEYS is not set						
CONFIG_KEYS_REQUEST_CACHE=y  						
CONFIG_PERSISTENT_KEYRINGS=y   					
CONFIG_TRUSTED_KEYS=y  						
CONFIG_ENCRYPTED_KEYS=y 						
CONFIG_KEY_DH_OPERATIONS=y 						
CONFIG_KEY_NOTIFICATIONS=y  						
CONFIG_SECURITY_DMESG_RESTRICT=y  					
CONFIG_SECURITY_PERF_EVENTS_RESTRICT=y				
# CONFIG_SECURITY is not set						
CONFIG_SECURITYFS=y							
CONFIG_SECURITY_NETWORK=y						
CONFIG_SECURITY_PATH=y							
CONFIG_HARDENED_USERCOPY=y 						
CONFIG_FORTIFY_SOURCE=y						
CONFIG_STATIC_USERMODEHELPER=y					
#CONFIG_SECURITY_SELINUX is not set					
CONFIG_SECURITY_SELINUX_BOOTPARAM=y					
CONFIG_SECURITY_SELINUX_DISABLE=y					
#CONFIG_SECURITY_SELINUX_DEVELOP is not set				
#CONFIG_SECURITY_SELINUX_AVC_STATS is not set				
#CONFIG_SECURITY_SELINUX_CHECKREQPROT_VALUE is not set		
#CONFIG_SECURITY_SELINUX_SIDTAB_HASH_BITS is not set			
#CONFIG_SECURITY_SELINUX_SID2STR_CACHE_SIZE is not set		
CONFIG_SECURITY_SMACK=y						
CONFIG_SECURITY_SMACK_BRINGUP=y 					
CONFIG_SECURITY_SMACK_NETFILTER=y					
CONFIG_SECURITY_SMACK_APPEND_SIGNALS=y				
CONFIG_SECURITY_TOMOYO=y						
CONFIG_SECURITY_APPARMOR=y						
CONFIG_SECURITY_APPARMOR_DEBUG_ASSERTS=y				
CONFIG_SECURITY_APPARMOR_DEBUG_MESSAGES=y				
CONFIG_SECURITY_LOADPIN=y						
CONFIG_SECURITY_YAMA=y							
CONFIG_SECURITY_SAFESETID=y						
CONFIG_SECURITY_LANDLOCK=y						
# CONFIG_INTEGRITY is not set						
CONFIG_INTEGRITY_SIGNATURE=y 							
CONFIG_INTEGRITY_ASYMMETRIC_KEYS=y					
CONFIG_IMA=y
CONFIG_IMA_APPRAISE=y
CONFIG_IMA_ARCH_POLICY=y                                 [ depends on: ( CONFIG_KEXEC_SIG && CONFIG_IMA ) || CONFIG_IMA_APPRAISE ]
CONFIG_IMA_APPRAISE_BUILD_POLICY=y                       [ depends on: CONFIG_IMA_APPRAISE && CONFIG_INTEGRITY_ASYMMETRIC_KEYS [ depends on CONFIG_INTEGRITY_SIGNATURE=y] ]
# CONFIG_IMA_APPRAISE_BOOTPARAM is not set	         [ depends on: CONFIG_IMA_APPRAISE ]						
CONFIG_IMA_MEASURE_PCR_IDX=y						
CONFIG_SECURITY_LOCKDOWN_LSM_EARLY=y					
# CONFIG_IMA_SIG_TEMPLATE is not set					
# CONFIG_IMA_DEFAULT_HASH_SHA1  is not set				
CONFIG_IMA_DEFAULT_HASH_SHA256=y					
CONFIG_EVM=y 								
# CONFIG_EVM_ATTR_FSUUID is not set					
CONFIG_EVM_ADD_XATTRS=y						
# CONFIG_DEFAULT_SECURITY_SELINUX is not set				
# CONFIG_DEFAULT_SECURITY_DAC is not set				
CONFIG_DEFAULT_SECURITY_APPARMOR=y					
CONFIG_IMA_WRITE_POLICY=y						
CONFIG_IMA_READ_POLICY=y						
CONFIG_IMA_APPRAISE=y														
CONFIG_IMA_DISABLE_HTABLE=y						
CONFIG_SECURITY_INFINIBAND=y		                 [ depends on: CONFIG_SECURITY && CONFIG_INFINIBAND ]
CONFIG_INTEGRITY_PLATFORM_KEYRING=y                      [ depends on: ( CONFIG_INTEGRITY_ASYMMETRIC_KEYS ) && ( CONFIG_SYSTEM_BLACKLIST_KEYRING ) ]
# CONFIG_INTEGRITY_AUDIT is not set                      [ depends on: CONFIG_AUDIT ]
CONFIG_TEE=y								
CONFIG_OPTEE=y	
```

## The configurations that are not compiled and with error:

**`CONFIG_SECURITY_LOCKDOWN_LSM=y`**
```
/home/morello/workspace/linux/scripts/sign-file.c:25:10: fatal error: 'openssl/opensslv.h' file not found
#include <openssl/opensslv.h>
         ^~~~~~~~~~~~~~~~~~~~
1 error generated.
make[2]: *** [/home/morello/workspace/linux/scripts/Makefile.host:111: scripts/sign-file] Error 1
make[1]: *** [/home/morello/workspace/linux/Makefile:1261: scripts] Error 2
make[1]: Leaving directory '/home/morello/workspace/linux-out'
make: *** [Makefile:231: __sub-make] Error 2
```

**`CONFIG_SECURITY_LOCKDOWN_LSM=y`**, **`depends on: CONFIG_SECURITY`**.
```
/home/morello/workspace/linux/scripts/sign-file.c:25:10: fatal error: 'openssl/opensslv.h' file not found
#include <openssl/opensslv.h>
         ^~~~~~~~~~~~~~~~~~~~
1 error generated.
make[2]: *** [/home/morello/workspace/linux/scripts/Makefile.host:111: scripts/sign-file] Error 1
make[1]: *** [/home/morello/workspace/linux/Makefile:1261: scripts] Error 2
make[1]: Leaving directory '/home/morello/workspace/linux-out'
make: *** [Makefile:231: __sub-make] Error 2
```

**`CONFIG_INTEGRITY_TRUSTED_KEYRING=y`**, **`depends on:( CONFIG_SYSTEM_TRUSTED_KEYRING ) && ( CONFIG_INTEGRITY_ASYMMETRIC_KEYS ) && ( CONFIG_INTEGRITY_SIGNATURE ).`**

```
/home/morello/workspace/linux/certs/extract-cert.c:21:10: fatal error: 'openssl/bio.h' file not found
#include <openssl/bio.h>
         ^~~~~~~~~~~~~~~
1 error generated.
make[3]: *** [/home/morello/workspace/linux/scripts/Makefile.host:111: certs/extract-cert] Error 1
make[2]: *** [/home/morello/workspace/linux/scripts/Makefile.build:500: certs] Error 2
make[1]: *** [/home/morello/workspace/linux/Makefile:1999: .] Error 2
make[1]: Leaving directory '/home/morello/workspace/linux-out'
make: *** [Makefile:231: __sub-make] Error 2
```
**`CONFIG_IMA_APPRAISE_MODSIG=y`** , **`depends on: ( CONFIG_IMA_APPRAISE ) && ( CONFIG_INTEGRITY_ASYMMETRIC_KEYS )`**

```
/home/morello/workspace/linux/scripts/sign-file.c:25:10: fatal error: 'openssl/opensslv.h' file not found
#include <openssl/opensslv.h>
         ^~~~~~~~~~~~~~~~~~~~
1 error generated.
make[2]: *** [/home/morello/workspace/linux/scripts/Makefile.host:111: scripts/sign-file] Error 1
make[1]: *** [/home/morello/workspace/linux/Makefile:1261: scripts] Error 2
make[1]: Leaving directory '/home/morello/workspace/linux-out'
make: *** [Makefile:231: __sub-make] Error 2

```


## The Configurations which are their status not changed:

```
# CONFIG_HAVE_HARDENED_USERCOPY_ALLOCATOR is not set			
CONFIG_SECURITY_NETWORK_XFRM=y					[ depends on: CONFIG_XFRM && CONFIG_SECURITY_NETWORK ]
CONFIG_IMA_ARCH_POLICY=y                                        [ depends on: ONFIG_KEXEC_SIG && CONFIG_IMA) || CONFIG_IMA_APPRAISE) ]
CONFIG_IMA_SECURE_AND_OR_TRUSTED_BOOT=y                         [ depends on: CONFIG_IMA_ARCH_POLICY ]
CONFIG_LOCK_DOWN_IN_SECURE_BOOT=y					
CONFIG_LOCK_DOWN_KERNEL_FORCE_NONE=y					
CONFIG_LOCK_DOWN_KERNEL_FORCE_INTEGRITY=y				
CONFIG_LOCK_DOWN_KERNEL_FORCE_CONFIDENTIALITY=y			
CONFIG_IMA_SECURE_AND_OR_TRUSTED_BOOT=y	
# CONFIG_IMA_MEASURE_ASYMMETRIC_KEYS is not set			
# CONFIG_IMA_NG_TEMPLATE is not set		
			
# CONFIG_IMA_DEFAULT_HASH is not set                            
[ depends on: ( CONFIG_IMA ) && ( CONFIG_IMA_DEFAULT_HASH_SHA1 ) && ( CONFIG_IMA_DEFAULT_HASH_SHA256 ) && ( CONFIG_IMA_DEFAULT_HASH_SHA512 ) && ( CONFIG_IMA_DEFAULT_HASH_WP512 ) && ( CONFIG_IMA_DEFAULT_HASH_SM3 ) ]
			
# CONFIG_LSM is not set						
[ depends on: 
( CONFIG_DEFAULT_SECURITY_SMACK ) && 
( CONFIG_DEFAULT_SECURITY_APPARMOR ) && 
( CONFIG_DEFAULT_SECURITY_TOMOYO ) && 
( CONFIG_DEFAULT_SECURITY_DAC ) ]

```