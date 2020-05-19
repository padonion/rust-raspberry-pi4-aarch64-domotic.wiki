## Installation and configuration of 'rust' on our development platform

In all my examples, I will use my laptop as development platform and send only the binaries to the Raspberry PI (I want my raspberry to be clean, not as a development platform).

I will use ```rust``` as development language. Why ? Because:

- it is fun to learn a new language
- ```rust``` has an interesting concept of memory management and is very secure
- ```rust``` has low level programming capability
- ```rust``` create a standalone compiled binary
- [finally I let you read all the other reasons there](https://www.rust-lang.org/).

To install it on your laptop following the installation instruction: [Install Rust](https://www.rust-lang.org/tools/install)

Now we need to add the cross-compilation for ```aarch64```. For linux (Ubuntu to be more precise) you have to install first the compiler tools with this command line (I let you figure out how to install aarch64 compiler on your OS):
```sh
sudo apt install gcc-aarch64-linux-gnu
```

Then you have to install ```rust``` target with the following command line:
```sh
rustup target add aarch64-unknown-linux-gnu
```

And finally you have to tell ```cargo``` what to use for the target in the file ```~/.cargo/config```:

```toml
[target.aarch64-unknown-linux-gnu]
linker = "aarch64-linux-gnu-gcc"
```

> if the file ```~/.cargo/config``` does not exist yet, create it.

This is it. Your development platform is ready.

Lets go for an example, create a ```hello-world``` wherever you want with the following line:

```
cargo new --bin hello-world
```

Move in this project's folder and compile it for aarch64:

```
cd hello-world
cargo build --target aarch64-unknown-linux-gnu
```

Lets verify that the binary is compiled as we want:
```bash
file target/aarch64-unknown-linux-gnu/debug/hello-world
```
output:
```
target/aarch64-unknown-linux-gnu/debug/hello-world: ELF 64-bit LSB shared object, ARM aarch64, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-aarch64.so.1, BuildID[sha1]=b67a7f69372f533a85b329095443f4dccb192a81, for GNU/Linux 3.7.0, with debug_info, not stripped
```

Now we have to send this file to our Raspberry with ssh copy:
```
scp target/aarch64-unknown-linux-gnu/debug/hello-world ubuntu@XXX.XXX.XXX.XXX:~
```

And inside a ```ssh``` session on our Raspberry we can execute it:
```bash
ubuntu@ubuntu:~$ ./hello-world 
Hello, world!
ubuntu@ubuntu:~$ 
```

It works!

## Debugging a binary on the Raspberry with our laptop and ```gdbserver```

To be able to practice remote debugging, we will disable our firewall.
> do not forget to re-enable it when you are done

```bash
ubuntu@ubuntu:~$ sudo ufw disable
```

First we need to install our ```gdbserver``` on our Raspberry:
```bash
ubuntu@ubuntu:~$ sudo apt install gdbserver
```

We can now start the debugging on the Raspberry with the following command:
```bash
ubuntu@ubuntu:~$ gdbserver :2345 ./hello-world 
Process ./hello-world created; pid = 2509
Listening on port 2345
```

Now on the laptop, we need to install ```gdb-multiarch``` because remember that we are cross compiling, and therefore the binary we are going to debug is not an Intel x64 format.

On the development machine (my laptop):
```bash
sudo apt install gdb-multiarch
```

We can now launch the debugger from our laptop:
```bash
gdb-multiarch target/aarch64-unknown-linux-gnu/debug/hello-world
```

We are now in the debugger command prompt:
```
GNU gdb (Ubuntu 9.1-0ubuntu1) 9.1
Copyright (C) 2020 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.
Type "show copying" and "show warranty" for details.
This GDB was configured as "x86_64-linux-gnu".
Type "show configuration" for configuration details.
For bug reporting instructions, please see:
<http://www.gnu.org/software/gdb/bugs/>.
Find the GDB manual and other documentation resources online at:
    <http://www.gnu.org/software/gdb/documentation/>.

For help, type "help".
Type "apropos word" to search for commands related to "word".
(gdb)
```

We add the source folder:
```
(gdb) directory src/
Source directories searched: /home/padonion/hello-world/src:$cdir:$cwd
(gdb) 
```

We then connect to the Raspberry to take the execution there in control:
```
(gdb) target remote 192.168.1.29:2345
Remote debugging using 192.168.1.29:2345
Reading /lib/ld-linux-aarch64.so.1 from remote target...
warning: File transfers from remote targets can be slow. Use "set sysroot" to access files locally instead.
Reading /lib/ld-linux-aarch64.so.1 from remote target...
Reading symbols from target:/lib/ld-linux-aarch64.so.1...
Reading /lib/ld-2.31.so from remote target...
Reading /lib/.debug/ld-2.31.so from remote target...
Reading /usr/lib/debug//lib/ld-2.31.so from remote target...
Reading /usr/lib/debug/lib//ld-2.31.so from remote target...
Reading target:/usr/lib/debug/lib//ld-2.31.so from remote target...
(No debugging symbols found in target:/lib/ld-linux-aarch64.so.1)
0x0000fffff7fcd0c0 in ?? () from target:/lib/ld-linux-aarch64.so.1
(gdb) 
```
And you will see the confirmation on the Raspberry:
```
ubuntu@ubuntu:~$ gdbserver :2345 ./hello-world 
Process ./hello-world created; pid = 2964
Listening on port 2345
Remote debugging from host 192.168.1.20, port 58414
```

**TODO**: add list source file. So far no success.

If I load an x64 binary, I can list the source:

```
hello-world$ gdb-multiarch target/debug/hello-world
GNU gdb (Ubuntu 9.1-0ubuntu1) 9.1
Copyright (C) 2020 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.
Type "show copying" and "show warranty" for details.
This GDB was configured as "x86_64-linux-gnu".
Type "show configuration" for configuration details.
For bug reporting instructions, please see:
<http://www.gnu.org/software/gdb/bugs/>.
Find the GDB manual and other documentation resources online at:
    <http://www.gnu.org/software/gdb/documentation/>.

For help, type "help".
Type "apropos word" to search for commands related to "word"...
Reading symbols from target/debug/hello-world...
warning: Missing auto-load script at offset 0 in section .debug_gdb_scripts
of file /home/padonion/hello-world/target/debug/hello-world.
Use `info auto-load python-scripts [REGEXP]' to list them.
(gdb) list
1	fn main() {
2	    println!("Hello, world!");
3	}
(gdb) 
```

But if I load an aarch64 binary, I get a Core Dump:
```
hello-world$ gdb-multiarch target/aarch64-unknown-linux-gnu/debug/hello-world
GNU gdb (Ubuntu 9.1-0ubuntu1) 9.1
Copyright (C) 2020 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.
Type "show copying" and "show warranty" for details.
This GDB was configured as "x86_64-linux-gnu".
Type "show configuration" for configuration details.
For bug reporting instructions, please see:
<http://www.gnu.org/software/gdb/bugs/>.
Find the GDB manual and other documentation resources online at:
    <http://www.gnu.org/software/gdb/documentation/>.

For help, type "help".
Type "apropos word" to search for commands related to "word"...
Reading symbols from target/aarch64-unknown-linux-gnu/debug/hello-world...
warning: Missing auto-load script at offset 0 in section .debug_gdb_scripts
of file /home/padonion/hello-world/target/aarch64-unknown-linux-gnu/debug/hello-world.
Use `info auto-load python-scripts [REGEXP]' to list them.
(gdb) list
Aborted (core dumped)
```
