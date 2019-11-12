# Introduction

# Example
### 1. Analyze the binary structure of our victim

To use static injector, we first have to analyze the target binary and it's dependency structure.
The idea is to inject chickenhook into one of it's dependencies. By doing this, we don't have to modify the binary itself.

To check the dependencies we use the ldd command:

```
ldd -v /usr/share/skypeforlinux/skypeforlinux
```
In the output we search for dependencies and sub dependencies so that we can inject between of them.
Output:

```
                linux-vdso.so.1 (0x00007ffdd63eb000)
        libnode.so => /usr/share/skypeforlinux/libnode.so (0x00007fdb5527b000)
        [...]
                libc.so.6 (GLIBC_2.3) => /lib/x86_64-linux-gnu/libc.so.6
        /usr/lib/x86_64-linux-gnu/libkrb5.so.3 :
                libresolv.so.2 (GLIBC_2.2.5) => /lib/x86_64-linux-gnu/libresolv.so.2
                libresolv.so.2 (GLIBC_2.9) => /lib/x86_64-linux-gnu/libresolv.so.2
                libk5crypto.so.3 (k5crypto_3_MIT) => /usr/lib/x86_64-linux-gnu/libk5crypto.so.3
                libkrb5support.so.0 (krb5support_0_MIT) => /usr/lib/x86_64-linux-gnu/libkrb5support.so.0
                libkeyutils.so.1 (KEYUTILS_1.0) => /lib/x86_64-linux-gnu/libkeyutils.so.1
                libkeyutils.so.1 (KEYUTILS_1.5) => /lib/x86_64-linux-gnu/libkeyutils.so.1
                libkeyutils.so.1 (KEYUTILS_0.3) => /lib/x86_64-linux-gnu/libkeyutils.so.1
                libc.so.6 (GLIBC_2.14) => /lib/x86_64-linux-gnu/libc.so.6
                libc.so.6 (GLIBC_2.8) => /lib/x86_64-linux-gnu/libc.so.6
                libc.so.6 (GLIBC_2.16) => /lib/x86_64-linux-gnu/libc.so.6
                libc.so.6 (GLIBC_2.4) => /lib/x86_64-linux-gnu/libc.so.6
                libc.so.6 (GLIBC_2.3.4) => /lib/x86_64-linux-gnu/libc.so.6
                libc.so.6 (GLIBC_2.2.5) => /lib/x86_64-linux-gnu/libc.so.6
                libc.so.6 (GLIBC_2.3) => /lib/x86_64-linux-gnu/libc.so.6
        /usr/lib/x86_64-linux-gnu/libk5crypto.so.3:
                libkrb5support.so.0 (krb5support_0_MIT) => /usr/lib/x86_64-linux-gnu/libkrb5support.so.0
                [...]

```

Let's have a look at libkrb5.so.3 and it's dependency libkrb5support.so.0 .

Our plan is to use Static injector to inject our library between those.

So the relationship before:

```
libkrb5.so.3 => libkrb5support.so.0
```

And here what we're going to reach:

```
libkrb5.so.3 => libaaaaaaaaaaaaa.so => libkrb5support.so.0
```

### 2. Retrieve information about the library we wan't to "replace"

```
readelf -a /usr/lib/x86_64-linux-gnu/libkrb5support.so.0
```

In the output we can see that there are only about 90 symbol exported

```
   143: 0000000000005e70    57 FUNC    GLOBAL DEFAULT   13 k5_json_retain@@krb5support_0_MIT
   144: 0000000000003c00     5 FUNC    GLOBAL DEFAULT   13 krb5int_free_plugin_dir_d@@krb5support_0_MIT
   145: 00000000000065d0   116 FUNC    GLOBAL DEFAULT   13 k5_json_string_unbase64@@krb5support_0_MIT
```

We need to define this symbols in our binary because libkrb5.so.3 expects this symbols. If the dependency to replace has too much symbols you better search for an alternative.


### 3. Replace dependency and generate symbol cpp file
Now we're going to use static injector to change the dependencies and generate the cpp file. 
You can read how to build static injector in the README file.

#### 1. Create a working space in static injector:
```
cd linuxTest/
cp -R exampleAttack skypeAttack
cd ../build/linuxTest
make
cd skypeAttack
```
#### 2. Copy the target library (libkrb5.so.3) into your working space:

```
 cp /usr/lib/x86_64-linux-gnu/libkrb5.so.3 .
```
#### 3. Run static injector:

```

```