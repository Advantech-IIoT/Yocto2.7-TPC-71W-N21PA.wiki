<h2 id="quick-start">Quick Start</h2>

<h3 id="prereguisites">Prereguisites</h3>

<ul>
  <li>Ubuntu 18.04 64bits Host PC or virtual machine</li>
  <li>Install <code class="language-plaintext highlighter-rouge">docker</code> packages.</li>
</ul>

<h3 id="fetch-build-package-source">Fetch build package source</h3>

<pre><code class="language-bash=">$ git clone git@github.com:advantechralph/tpc71w-u16.git
# or
$ git clone https://github.com/advantechralph/tpc71w-u16.git
$ cd tpc71w-u16
</code></pre>

<h3 id="make-image-installer">Make image installer</h3>

<p>For <code class="language-plaintext highlighter-rouge">makefile</code> usage</p>
<pre><code class="language-bash=">$ make 
</code></pre>

<p>Make specific model</p>

<pre><code class="language-bash=">$ make info modelname=tpc71wn21pa_soreel
</code></pre>

<h3 id="add-a-new-model">Add a new model</h3>

<p>All supported models are in <code class="language-plaintext highlighter-rouge">models</code> folder, you can add a new model in this folder by adding <code class="language-plaintext highlighter-rouge">${modelname}.mk</code></p>

<p>ex: 
modelname=tpc71wn21pa_soreel
add tpc71wn21pa_soreel.mk in models</p>

<pre><code class="language-=">ifeq ($(modelname),tpc71wn21pa_soreel)
bspname:=TPC71W-N21PA-r1-Ubuntu1604-SOREEL-$(shell date +"%Y%m%d")
rootfs=$(CURRDIR)/rootfs/n21pa
spl=$(CURRDIR)/spl/n21pa/SPL
dtb=$(CURRDIR)/dtb/n21pa/imx6q-tpc71w-n21pa.dtb
u-boot=$(CURRDIR)/u-boot/n21pa
logo=$(CURRDIR)/logo/soreel/adv_logo_1024x600_32bpp.bmp
endif
</code></pre>

<hr />
<h6 id="tags-tpc71wn21pa-ubuntu-docs">tags: <code class="language-plaintext highlighter-rouge">tpc71wn21pa</code> <code class="language-plaintext highlighter-rouge">ubuntu</code> <code class="language-plaintext highlighter-rouge">docs</code></h6>

