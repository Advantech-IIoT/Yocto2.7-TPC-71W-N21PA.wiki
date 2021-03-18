## Introduction
* Hardware: Advantech TPC71WN21PA
* CPU: i.MX6Q / RAM: DDR3 2GB
* Manifest base: imx-4.19.35-1.1.0.xml
* [Yocto image builder source on Github](https://github.com/Advantech-IIoT/Yocto2.7-TPC-71W-N21PA/tree/project/tpc71wn21pa-warrior)


***
## Build Image
### Prerequisite
* Host Setup
  * Recommand Ubuntu 18.04 or later.
  * The minimum hard disk space required is about 50 GB.
  * Install the essential Yocto Project host packages.
  * For more detail information , refer to the chapter 3 in [IMX_YOCTO_PROJECT_USERS_GUIDE](https://www.nxp.com/docs/en/user-guide/IMX_YOCTO_PROJECT_USERS_GUIDE.pdf).

<pre><code class="language-bash=">$ sudo apt-get install gawk wget git-core diffstat \
    unzip texinfo gcc-multilib build-essential chrpath \
    socat cpio python python3 python3-pip python3-pexpect \
    xz-utils debianutils iputils-ping python3-git \
    python3-jinja2 libegl1-mesa libsdl1.2-dev pylint3 xterm
</code></pre>

### Step 1. Clone image builder from Github
<pre><code class="language-bash=">$ git clone https://github.com/advantechralph/yocto-local.git -b tpc71wn21pa-warrior
$ cd tpc71wn21pa-warrior
$ git checkout meta/tpc71wn21pa-warrior
$ git checkout project/tpc71wn21pa-warrior
</code></pre>

### Step 2. Prepare Yocto building enviroment
`$ make yocto`

### Step 3. Build QT5 image
`$ make imageqt5`

## Write Image into SD card
Insert the SD card into the build code Ubuntu Host.
`$ make writesdcard`

Then, follow the prompt to write the image into sdcard.
## Build toolchain
`$ make toolchain`

For the toolchian self-installation script, please refer to the sdk in Path information as below.

## Path information

<pre><code class="language-bash=">$ make info
# fsl-image-qt5   : qt5 image
# ...
# sdk             : sdk file
# ...
</code></pre>

## Install SDK toolchain
<p>After use <code class="language-plaintext highlighter-rouge">make info</code>, you will get the sdk location. You can execute this script to install toolchain on another Ubuntu host environment.</p>

<pre><code class="language-bash=">$ apt-get install xz-utils build-essential python python3 
$ ~/Download/fsl-imx-x11-glibc-x86_64-meta-toolchain-qt5-cortexa9hf-neon-toolchain-4.19-warrior.sh
</code></pre>

<p>Follow the prompt, we install toolchian in the default location <code class="language-plaintext highlighter-rouge">/opt/fsl-imx-x11/4.19-warrior</code>. 
For using toolchian, use the command as below to setup compiling environment.</p>

<pre><code class="language-bash=">$ . /opt/fsl-imx-x11/4.19-warrior/environment-setup-cortexa9hf-neon-poky-linux-gnueabi
</code></pre>

<p>Check the <code class="language-plaintext highlighter-rouge">$CC</code> variable.</p>

 
<pre><code class="language-bash=">$ echo $CC
arm-poky-linux-gnueabi-gcc -mfpu=neon -mfloat-abi=hard -mcpu=cortex-a9 --sysroot=/opt/fsl-imx-x11/4.19-warrior/sysroots/cortexa9hf-neon-poky-linux-gnueabi
</code></pre>

<p>Write a <code class="language-plaintext highlighter-rouge">hello.c</code> and test to compile it.</p>

<pre><code class="language-c=">#include &lt;stdio.h&gt;
int main(int argc, char *argv[]){
  printf("%s, %d:  hello\n", __FUNCTION__, __LINE__);
  return 0; 
}
</code></pre>

<pre><code class="language-bash=">$ $CC -Wall -o hello hello.c
</code></pre>

<p>Then, upload <code class="language-plaintext highlighter-rouge">hello</code> to your tpc71wn21pa and execute it to test, ex: <code class="language-plaintext highlighter-rouge">scp</code>.</p>

<pre><code class="language-bash=">root@imx6qtpc71wn21pa:~# ./test 
main, 3: hello
</code></pre>

## References
[IMX_YOCTO_PROJECT_USERS_GUIDE](https://www.nxp.com/docs/en/user-guide/IMX_YOCTO_PROJECT_USERS_GUIDE.pdf)
[imx-manifest-warrior](https://source.codeaurora.org/external/imx/imx-manifest/refs/?h=imx-linux-warrior)
[Yocto Project Reference Manual](https://www.yoctoproject.org/docs/current/ref-manual/ref-manual.html)


***

## Advanced
### Rules and process control makefiles
<pre><code class="language-bash=">$ ls include/
bsp.mk  builddir.mk  build.mk  clean.mk  color.mk  gitserver.mk  image.mk  info.mk  prepare.mk  repo.mk  sdcard.mk  toolchain.mk  usage.mk  yocto.mk
</code></pre>
<ul>
  <li>Yocto environment: <code class="language-plaintext highlighter-rouge">include/yocto.mk</code></li>
  <li>Yocto build command: <code class="language-plaintext highlighter-rouge">include/build.mk</code></li>
  <li>Build image: <code class="language-plaintext highlighter-rouge">include/image.mk</code></li>
  <li>Image upgrade package: <code class="language-plaintext highlighter-rouge">include/bsp.mk</code></li>
</ul>

### Use Yocto project tools - bitbake, devtool…
<p>After done for “<code class="language-plaintext highlighter-rouge">make yocto</code>” or “<code class="language-plaintext highlighter-rouge">make imageqt5</code>”, follow the commands as below to setup yocto env.</p>

<pre><code class="language-bash=">$ cd build/yocto
$ source setup-environment build.imx6qtpc71wn21pa/
ERROR: do not use the BSP as root. Exiting...

Welcome to Freescale Community BSP

The Yocto Project has extensive documentation about OE including a
reference manual which can be found at:
    http://yoctoproject.org/documentation

(...)

$ bitbake --help

...

$ devtool --help

...

</code></pre>

## Modify package source workflow
### Manual setup yocto env
<p>From source package root directory.</p>

<pre><code class="language-bash=">$ cd build/yocto
$ source setup-environment build.imx6qtpc71wn21pa
</code></pre>

<p>Then, you will be in <code class="language-plaintext highlighter-rouge">build.imx6qtpc71wn21pa</code>.</p>

<p>If you want to edit kernel source,  <br />
use <code class="language-plaintext highlighter-rouge">devtool</code> and commands as below to put source code into workspace.</p>

<pre><code class="language-bash=">$ devtool modify linux-imx
</code></pre>

<p>After fetch code done, enter the kernel source workspace.</p>

<pre><code class="language-bash=">$ cd workspace/sources/linux-imx
</code></pre>

<p>Check git hash with commands as below.</p>

<pre><code class="language-bash=">git log --oneline --decorate 
80bfc285af33 (HEAD -&gt; devtool, tag: list, tag: devtool-patched) fix mcu reboot unstable
fde0496926dc enable pci controller
fe8cf7e978cf io reset
00c32ddd4862 mcu reboot
abdd4541e9df fine tune realtek phy
672ecff90190 clock for rgmii
aa3b53191219 update for mcu watchdog
2cafae0f6a57 config and dts for tpc71wn21pa
8507afc3a397 (tag: devtool-base, origin/imx_4.19.35_1.1.0, imx_4.19.35_1.1.0) MLK-23846 ARM64: dts: freescale: fsl-imx8mn-ddr4-evk: correct bd71847 device node
</code></pre>

<ul>
  <li>devtool-base: official release</li>
  <li>devtool-patched: currently patched</li>
  <li>devtool-base: workspace commit</li>
</ul>

Modify the kernel source and re-build kernel image with `bitbake linux-imx` command.
Commit the source code by `git commit` command.
After you commit the code, the `devtool `branch will move forward.

<pre><code class="language-bash=">git log --branches="*devtool*" --oneline --decorate 
84e43b1bc090 (HEAD -&gt; devtool) add dummy file
80bfc285af33 (tag: list, tag: devtool-patched) fix mcu reboot unstable
fde0496926dc enable pci controller
fe8cf7e978cf io reset
00c32ddd4862 mcu reboot
abdd4541e9df fine tune realtek phy
672ecff90190 clock for rgmii
aa3b53191219 update for mcu watchdog
2cafae0f6a57 config and dts for tpc71wn21pa
8507afc3a397 (tag: devtool-base, origin/imx_4.19.35_1.1.0, imx_4.19.35_1.1.0) MLK-23846 ARM64: dts: freescale: fsl-imx8mn-ddr4-evk: correct bd71847 device node

</code></pre>

The `devtool `branch will be ahead of `devbtool-patched`. Then, you can use `devtool update-recipe` command to create patches.

Before updating, it is recommended to create a working layer instead to create patches directly to the original meta/recipe.

Create a dummy meta layer.
`$ bitbake-layers create-layer -p 15 meta-dummy `

Create patches into this dummy meta.
`$ devtool update-recipe -a meta-dummy linux-imx `

Check the files structure of the dummy layer.
<pre><code class="language-bash=">tree meta-dummy/
meta-dummy/
├── conf
│   └── layer.conf
├── COPYING.MIT
├── README
├── recipes-example
│   └── example
│       └── example_0.1.bb
└── recipes-kernel
    └── linux
        ├── linux-imx
        │   └── 0001-add-dummy-file.patch
        └── linux-imx_4.19.35.bbappend

</code></pre>

<p>The patch <code class="language-plaintext highlighter-rouge">0001-add-dummy-file.patch</code> is created, and you can add this patch into original location of kernel recipe.</p>

<pre><code class="language-bash=">$ mv 0001-add-dummy-file.patch ${yocto pacakge rootdir}/build/yocto/sources/meta-advantech/meta-bsp-patch/recipes-kernel/linux/linux-imx
</code></pre>

<p>Append patch file into <code class="language-plaintext highlighter-rouge">SRC_URI</code> this variable in the <code class="language-plaintext highlighter-rouge">linux-imx_4.19.35.bbappend</code>.</p>

<p>${yocto pacakge rootdir}/build/yocto/sources/meta-advantech/meta-bsp-patch/recipes-kernel/linux/linux-imx_4.19.35.bbappend:</p>

<pre><code class="language-bash=">ILESEXTRAPATHS_prepend := "${THISDIR}/${PN}:"

SRC_URI += "file://0001-config-and-dts.patch \
            file://0002-mcu-watchdog.patch \
            file://0003-fec-clock.patch \
            file://0004-rtl8211f.patch \
            file://0005-mcu-reboot.patch \
            file://0006-io-reset.patch \
            file://0001-enable-pci-controller.patch \
            file://0001-fix-mcu-reboot-unstable.patch \
            file://0001-add-dummy-file.patch \
            "
LOCALVERSION = ""
</code></pre>

After update recipe and patches, do not forget to make package leave workspace.

`$ devtool reset linux-imx`


