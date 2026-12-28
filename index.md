# Nyquist formula: relating data rate and bandwidth 

This experiment looks at the relationship between data transmission rate, bandwidth, and modulation scheme, as described by the Nyquist formula.

We will send a known data sequence over a single narrowband carrier, receive it with a software defined radio, and look at a waterfall plot that shows us spectrum usage over time.

It should take about 60-120 minutes to run this experiment.

You can run this experiment on COSMOS or on POWDER. Refer to the testbed-specific prerequisites listed below.

<div class="cosmos-specific">
  <h4>COSMOS-specific instructions: Prerequisites</h4>
<p>To run this experiment on <a href="http://cosmos-lab.org">COSMOS</a>, you will need a COSMOS account, and you will need to have joined a project. You should have already uploaded your SSH keys to your profile. (If you haven't used COSMOS before, you may want to first go through <a href="https://teaching-on-testbeds.github.io/hello-cosmos/">Hello, COSMOS</a>.)</p>
  <p>This experiment uses either the sb5 sandbox or the sb7 sandbox. You must reserve time on one of these sandboxes in advance, and you must run this experiment during your reserved time.</p>
</div>

<div class="powder-specific">
  <h4>POWDER-specific instructions: Prerequisites</h4>
<p>To run this experiment on <a href="https://www.powderwireless.net/">POWDER</a>, you will need an account, you will need to have <a href="https://docs.powderwireless.net/users.html">joined a project</a>, and you will need to have uploaded your SSH key to your profile.</p>
  <p>You should also reserve a pair of radios in advance, for the time when you plan to run this experiment. To make a reservation, log in to the POWDER portal, open the "Experiments" menu, and click on <a href="https://www.powderwireless.net/resgroup.php">"Reserve Resources"</a>. Then:</p>
<ul>
<li>Select your project.</li>
<li>Under "Cluster(s)", select "Emulab" and the first radio in the pair: <code>nuc1</code> or <code>nuc3</code>.</li>
<li>Click on the + to add another row, and select "Emulab" and the second radio in the same pair: <code>nuc2</code> if you chose <code>nuc1</code>, or <code>nuc4</code> if you chose <code>nuc3</code>.</li>
<li>Leave the "Frequency Range(s)" section empty, since nothing is transmitted over the air.</li>
<li>Set the start and end of your reservation, and write a short reason.</li>
<li>Click "Check", and if the radios are available at that time, submit your request.</li>
</ul>
<br>
</div>

- Skip to [Results](#results)
- Skip to [Run my experiment](#run-my-experiment)

## Background

The Nyquist formula gives the upper bound for the data rate of a transmission system by calculating the bit rate directly from the number of signal levels and the bandwidth of the system.

Specifically, in a noise-free channel, Nyquist tells us that we can transmit data at a rate of up to

$$ C = 2B\\;log\_2\\;M$$

bits per second, where *B* is the bandwidth (in Hz) and *M* is the number of signal levels.

Nyquist is only an upper bound, and on the baseband signal bandwidth - the occupied transmission bandwidth for a wireless signal will further depend on how the signal is modulated onto a carrier frequency for wireless transmission. In this experiment, we will use [PSK modulation](https://en.wikipedia.org/wiki/Phase-shift_keying), a digital modulation scheme in which the phase of a carrier signal is varied to represent different bits, or different groups of bits, and there are a discrete number of signal "levels" represented by different phase shifts.

In our experiment, the modulated wireless signal at RF will occupy a transmission bandwidth that is **double** the Nyquist bandwidth (at baseband):

![](Baseband_to_RF.svg)

**Image: Original bitmap version by Splash, SVG version by Qef.** [**CC-BY-SA-3.0**](https://creativecommons.org/licenses/by-sa/3.0/)**, via** [**Wikimedia Commons**](https://commons.wikimedia.org/wiki/File:Baseband_to_RF.svg)

(the transmissions here have a 5% roll-off so you can expect a few percent more than this.)

The basic relationships implied by Nyquist will still hold:

- Doubling the data rate (*C*) and keeping the number of signal levels (*M*) the same, will double the bandwidth used (*B*), and
- Squaring the number of signal levels (*M*) and keeping the data rate (*C*) the same, will halve the bandwidth used (*B*).

In this experiment, we will send a constant amount of data over a wireless channel, with varying data rates (*C*) and number of signal levels (*M*). We will observe the effect of these variations on two metrics:

1. The total time required to transfer the data, and
2. The transmission bandwidth.

We expect to see that there are two ways to increase the speed of data transmission: using more bandwidth, or using more signal levels.

## Results

When we send 5 megabytes (40 Mbits) of data at a rate of 0.5 Mbps, using BPSK (2 signal levels), we see that about 0.5 MHz of bandwidth is used, and the total transmission takes a little over 80 seconds:

![NovaSDR waterfall: BPSK, 500 kbps, 5 MB](images/nyq-bpsk-500k.png)

If we change the bitrate to 2 Mbps, 2 MHz of bandwidth is used and the transmission takes about 20 seconds. To reduce the speed of data transfer by a factor of 4, we had to increase the bandwidth by a factor of 4:

![NovaSDR waterfall: BPSK, 2 Mbps, 5 MB](images/nyq-bpsk-2M.png)

Finally, on changing the constellation size to 4 points (squaring the number of signal levels relative to the first transmission), the transmission also takes about 20 seconds, but uses only half the bandwidth, 1 MHz, when transmitting at 2 Mbps:

![NovaSDR waterfall: QPSK, 2 Mbps, 5 MB](images/nyq-qpsk-2M.png)

## Run my experiment

The [Nyquist lab repository](https://github.com/teaching-on-testbeds/nyquist) contains the NovaSDR configuration files and transmitter script.

To run this experiment, you will need two software-defined radios: a transmitter and a receiver. Follow the instructions for the testbed that you are using.

### Set up testbed

<div class="cosmos-specific">
  <h4>COSMOS-specific instructions: Set up resources (sb5)</h4>
<p>The sb5 sandbox has USB USRP B210 radios. We will use <code>node1-1</code> as the receiver node and <code>node1-2</code> as the transmitter node.</p>
  <p>At your reserved time, open a terminal and log in to the console of the testbed:</p>
<pre><code># runs on your workstation
ssh YOUR_USERNAME@sb5.cosmos-lab.org
</code></pre>
<br>
  <p>Then, you must load a disk image onto the testbed nodes. From the testbed console, run:</p>
<pre><code># runs on the sb5 console
omf tell offs -t node1-1,node1-2
omf load -i baseline-sdr.ndz -t node1-1,node1-2
</code></pre>
<br>
  <p>This disk image has the <a href="http://gnuradio.org/">GNU Radio</a> software suite, the USRP/UHD drivers, and the SoapySDR abstraction layer (including the SoapySDR UHD support module) pre-installed.</p>
  <p>This process can take 5-10 minutes. Don't interrupt it in middle - you'll just have to start again, and it will only take longer.</p>
  <p>If it's been successful, then once the process finishes running completely you should see output similar to:</p>
<pre> -----------------------------
 Imaging Process Done
 2 nodes successfully imaged - Topology saved in '/tmp/omf-load-XXXX-topo-success.rb'
 -----------------------------</pre>
<br>
  <p>Sometimes, transient errors can cause the process to fail - if you haven't successfully imaged 2 nodes, wait a few minutes and try again.</p>
  <p>Then, turn on your nodes with the following command:</p>
<pre><code># runs on the sb5 console
omf tell on -t node1-1,node1-2
</code></pre>
<br>
  <p>Wait a few minutes for your testbed nodes to turn on. Then, log in to the receiver node:</p>
<pre><code># runs on the sb5 console
ssh root@node1-1
</code></pre>
<br>
</div>

<div class="cosmos-specific">
  <h4>COSMOS-specific instructions: Set up resources (sb7)</h4>
<p>The sb7 sandbox has Ethernet USRP N210 radios with SBX daughterboards. We will use <code>node1-1</code> as the receiver node and <code>node1-2</code> as the transmitter node.</p>
  <p>At your reserved time, open a terminal and log in to the console of the testbed:</p>
<pre><code># runs on your workstation
ssh YOUR_USERNAME@sb7.cosmos-lab.org
</code></pre>
<br>
  <p>Then, you must load a disk image onto the testbed nodes. From the testbed console, run:</p>
<pre><code># runs on the sb7 console
omf tell offs -t node1-1,node1-2
omf load -i baseline-sdr.ndz -t node1-1,node1-2
</code></pre>
<br>
  <p>This disk image has the <a href="http://gnuradio.org/">GNU Radio</a> software suite, the USRP/UHD drivers, and the SoapySDR abstraction layer (including the SoapySDR UHD support module) pre-installed.</p>
  <p>This process can take 5-10 minutes. Don't interrupt it in middle - you'll just have to start again, and it will only take longer.</p>
  <p>If it's been successful, then once the process finishes running completely you should see output similar to:</p>
<pre> -----------------------------
 Imaging Process Done
 2 nodes successfully imaged - Topology saved in '/tmp/omf-load-XXXX-topo-success.rb'
 -----------------------------</pre>
<br>
  <p>Sometimes, transient errors can cause the process to fail - if you haven't successfully imaged 2 nodes, wait a few minutes and try again.</p>
  <p>Then, turn on your nodes with the following command:</p>
<pre><code># runs on the sb7 console
omf tell on -t node1-1,node1-2
</code></pre>
<br>
  <p>Wait a few minutes for your testbed nodes to turn on. Then, log in to the receiver node:</p>
<pre><code># runs on the sb7 console
ssh root@node1-1
</code></pre>
<br>
  <p>On sb7, the radio is attached over a network. Assign the receiver interface its IP address now. You will configure the transmitter interface when you log in to that node.</p>
<pre><code># runs on node1-1
ip addr add 192.168.10.1/24 dev enp4s0
</code></pre>
<br>
  <p>(If the address is already set, the command will report that it already exists, which is fine.)</p>
</div>

<div class="powder-specific">
  <h4>POWDER-specific instructions: Set up resources</h4>
<p>On POWDER, we will use two USRP B210 radios that are connected to each other by cable, so nothing is transmitted over the air.</p>
  <p>Open this profile page, and click "Next":</p>
  <p><a href="https://www.powderwireless.net/p/nyunetworks/two-b210-cable">https://www.powderwireless.net/p/nyunetworks/two-b210-cable</a></p>
<p>There are two pairs of radios, and you can use either one. Choose the pair that you reserved:</p>
<ul>
<li><b>nuc1 (rx) and nuc2 (tx)</b>: <code>nuc1</code> is the receiver and <code>nuc2</code> is the transmitter</li>
<li><b>nuc3 (rx) and nuc4 (tx)</b>: <code>nuc3</code> is the receiver and <code>nuc4</code> is the transmitter</li>
</ul>
<br>
  <p>At your reserved time, click "Next", select your project, and finish starting the experiment.</p>
  <p>Wait until the experiment is ready. Then, click on "List View" to get the SSH login details for the two nodes. For both pairs, the receiver node is listed as <code>rx</code> and the transmitter node is listed as <code>tx</code>, and the rest of the instructions are the same.</p>
  <p>Log in to the receiver node, <code>rx</code>. Then, switch to the root user:</p>
<pre><code># runs on the receiver node
sudo -i
</code></pre>
<br>
  <p>and install one more package that is needed to use this radio:</p>
<pre><code># runs on the receiver node
apt-get update
apt-get install -y soapysdr-module-uhd
</code></pre>
<br>
</div>

### Install NovaSDR (spectrum analyzer) on the receiver

NovaSDR is a web-based SDR receiver application (spectrum + waterfall in your browser).

On the receiver node, get the experiment repository (it contains the NovaSDR configuration files in `conf/`):

```
# runs on the receiver node
git clone https://github.com/teaching-on-testbeds/nyquist.git
```

Then install the system libraries that NovaSDR needs (SoapySDR, opus for compressed audio streams, and clFFT, which the prebuilt release links against):

```
# runs on the receiver node
apt-get update
apt-get install -y libsoapysdr0.8 soapysdr-tools \
  libopus0 libclfft-dev
```

Download and unpack the NovaSDR release:

```
# runs on the receiver node
cd /root
curl -fsSL -o novasdr.tar.gz \
  https://github.com/phasor-labs/NovaSDR/releases/download/0.3.7/novasdr-0.3.7-linux-x86_64.tar.gz
tar xzf novasdr.tar.gz
cd /root/novasdr-0.3.7-linux-x86_64
```

Check that the radio is visible to SoapySDR:

```
# runs on the receiver node
SoapySDRUtil --find
```

You should see a line like `driver = uhd` with a label that starts with `B210` (on sb5 and POWDER) or with `N210` or `F` (on sb7). You may also see some messages about audio devices, which you can ignore.

Copy the configuration file into the NovaSDR directory, and start the server. (If you are using sb7 on COSMOS, or `nuc3` and `nuc4` on POWDER, use the commands in the boxes below instead.)

```
# runs on the receiver node
cp \
  /root/nyquist/conf/config.json \
  /root/nyquist/conf/receivers.json \
  /root/novasdr-0.3.7-linux-x86_64/config/
cd /root/novasdr-0.3.7-linux-x86_64
./novasdr-server -c config/config.json -r config/receivers.json
```

<div class="cosmos-specific">
  <h4>COSMOS-specific instructions: Start NovaSDR on sb7</h4>
<p>If you are using sb7, run these commands instead:</p>
<pre><code># runs on the receiver node
cp \
  /root/nyquist/conf/config-n210.json \
  /root/nyquist/conf/receivers-n210.json \
  /root/novasdr-0.3.7-linux-x86_64/config/
cd /root/novasdr-0.3.7-linux-x86_64
./novasdr-server -c config/config-n210.json \
  -r config/receivers-n210.json
</code></pre>
<br>
</div>

<div class="powder-specific">
  <h4>POWDER-specific instructions: Start NovaSDR on nuc3</h4>
<p>The two pairs of radios on POWDER are not completely isolated from one another. If another group is using <code>nuc1</code> and <code>nuc2</code>, you could see their signal. To avoid this, on <code>nuc3</code> and <code>nuc4</code> we will use 2420 MHz instead of 2400 MHz:</p>
<pre><code># runs on the receiver node
cp \
  /root/nyquist/conf/config.json \
  /root/nyquist/conf/receivers.json \
  /root/novasdr-0.3.7-linux-x86_64/config/
cd /root/novasdr-0.3.7-linux-x86_64
sed -i "s/2400000000/2420000000/" config/receivers.json
./novasdr-server -c config/config.json -r config/receivers.json
</code></pre>
<br>
</div>

Keep this terminal open, so that `novasdr` stays running.

The configuration is for a radio tuned to 2.4 GHz at 8 MS/s. This sample rate gives a ±4 MHz view of the spectrum, which is wide enough to see the occupied bandwidth of all the transmissions in this lab (up to about 2 MHz). The B210 config uses a receive gain of 40 dB and the sb7 config uses 30 dB (the N210 SBX receive gain range is 0-31.5 dB).

### Prepare your browser

On your laptop, open a new terminal and set up an SSH tunnel from your laptop to the receiver node's NovaSDR port.

<div class="cosmos-specific">
  <h4>COSMOS-specific instructions: Set up a tunnel</h4>
<p>If you are using sb5, run</p>
<pre><code># runs on your workstation
ssh -L 9002:127.0.0.1:9002 \
  -J YOUR_USERNAME@sb5.cosmos-lab.org \
  root@node1-1
</code></pre>
<br>
  <p>If you are using sb7, run</p>
<pre><code># runs on your workstation
ssh -L 9002:127.0.0.1:9002 \
  -J YOUR_USERNAME@sb7.cosmos-lab.org \
  root@node1-1
</code></pre>
<br>
</div>

<div class="powder-specific">
  <h4>POWDER-specific instructions: Set up a tunnel</h4>
<p>Find the SSH command for the <code>rx</code> node in the "List View", which looks like <code>ssh USERNAME@HOSTNAME</code>. Then, run the following command, using the username and hostname from the portal in place of <code>USERNAME</code> and <code>HOSTNAME</code>:</p>
<pre><code># runs on your workstation
ssh -L 9002:127.0.0.1:9002 USERNAME@HOSTNAME
</code></pre>
<br>
</div>

Keep that terminal open. Then open your browser at:

<pre>http://localhost:9002/</pre>

You should see the NovaSDR waterfall, although there is no current transmission. You may adjust the min/max setting and colormap of the waterfall display to your preference.

### Prepare your transmitter

In a third terminal, log in to the node that will act as transmitter.

<div class="cosmos-specific">
  <h4>COSMOS-specific instructions: Log in to the transmitter</h4>
<p>If you are using sb5, run</p>
<pre><code># runs on your workstation
ssh -J YOUR_USERNAME@sb5.cosmos-lab.org root@node1-2
</code></pre>
<br>
  <p>If you are using sb7, run</p>
<pre><code># runs on your workstation
ssh -J YOUR_USERNAME@sb7.cosmos-lab.org root@node1-2
</code></pre>
<br>
  <p>and on sb7, you must also configure the network interface for the radio:</p>
<pre><code># runs on node1-2
ip addr add 192.168.10.1/24 dev enp4s0
</code></pre>
<br>
</div>

<div class="powder-specific">
  <h4>POWDER-specific instructions: Log in to the transmitter</h4>
<p>Use the SSH command for the <code>tx</code> node in the "List View". After you log in, switch to the root user:</p>
<pre><code># runs on the transmitter node
sudo -i
</code></pre>
<br>
  <p>The cable between the two radios is connected through an attenuator, a device that makes the signal weaker. Run this command to set how much weaker (you can paste it all at once):</p>
<pre><code># runs on the transmitter node
for i in $(/usr/local/etc/emulab/tmcc attenuatorlist | cut -d: -f1 | tr ',' ' '); do
  /usr/local/etc/emulab/tmcc attenuator $i 15
done
</code></pre>
<br>
  <p>If you are using <code>nuc3</code> and <code>nuc4</code>, use <code>-f 2420e6</code> instead of <code>-f 2400e6</code> in every transmit command in this experiment.</p>
</div>

On the transmitter node, get the lab repository (it contains the transmitter, `src/narrowband_tx.py`):

```
# runs on the transmitter node
git clone https://github.com/teaching-on-testbeds/nyquist.git
```

Then, to generate a PSK signal, run:

```
# runs on the transmitter node
time python3 /root/nyquist/src/narrowband_tx.py \
  -f 2400e6 -r 0.5e6 -M 5 -p 2 --excess-bw=0.05
```

<div class="cosmos-specific">
  <h4>COSMOS-specific instructions: Transmit on sb7</h4>
<p>If you are using sb7, add <code>--args addr=192.168.10.2 --subdev A:0 --tx-gain 20</code> to the end of this command, and to the end of every transmit command in the rest of this experiment. For example:</p>
<pre><code># runs on the transmitter node
time python3 /root/nyquist/src/narrowband_tx.py \
  -f 2400e6 -r 0.5e6 -M 5 -p 2 \
  --excess-bw=0.05 --args addr=192.168.10.2 --subdev A:0 \
  --tx-gain 20
</code></pre>
<br>
</div>

where

- `-f` is used to set the frequency at which to transmit,
- `-r` specifies the bitrate at which to transmit, in bits per second,
- `-M` specifies the total amount of data to transmit, in megabytes,
- `-p` indicates how many constellation points (signal levels) to use (must be a power of 2),
- `--excess-bw` is a filter setting that determines how much "extra" leakage bandwidth the signal is allowed to use.

Later in this experiment, we will modify the values of the `-r` and `-p` arguments.

When we run this, we see that about 0.5 MHz of bandwidth is used, and the total transmission takes a little over 80 seconds. To get the time to deliver the data, look at the last line that the transmitter prints, `transmitted 5.0 MB ... in ... s`:

<pre>TX BPSK at 0.500 Mbps  sym_rate=500000  sample_rate=2000000  sps=4  excess_bw=0.05
transmitted 5.0 MB (40000000 bits) in 80.00 s</pre>

(The "real" time that `time` prints after that is a few seconds longer, because it also includes the time it takes to start up the radio before any data is sent. The first time you run the transmitter after the node boots, this startup can take about 10 seconds.)

However, if we change the bitrate to 2 Mbps, 2 MHz of bandwidth is used and the transmission takes about 20 seconds:

```
# runs on the transmitter node
time python3 /root/nyquist/src/narrowband_tx.py \
  -f 2400e6 -r 2e6 -M 5 -p 2 --excess-bw=0.05
```

Finally, changing the constellation size to 4 points, the transmission still takes about 20 seconds, but uses only half the bandwidth, 1 MHz, when transmitting at 2 Mbps:

```
# runs on the transmitter node
time python3 /root/nyquist/src/narrowband_tx.py \
  -f 2400e6 -r 2e6 -M 5 -p 4 --excess-bw=0.05
```

### Varying bitrate and modulation

Using the same procedure as described above, measure the time to deliver 5 MB and the occupied transmission bandwidth for each of the following experiments (i.e. fill in the table):

| Number of signal levels | Bitrate (bps) | Time to deliver 5MB (s) | Occupied bandwidth (Hz) |
|---|---|---|---|
| 2 | 500,000.00 | | |
| 2 | 1,000,000.00 | | |
| 2 | 2,000,000.00 | | |
| 4 | 500,000.00 | | |
| 4 | 2,000,000.00 | | |
| 4 | 1,000,000.00 | | |
| 16 | 500,000.00 | | |
| 16 | 2,000,000.00 | | |
| 16 | 1,000,000.00 | | |

Note that `-p 16` corresponds to 16-QAM in the script (GR 3.10 has no 16-PSK constellation, but 16-QAM has the same number of signal levels).

**Lab report**: Complete the table with the measured delivery time and occupied bandwidth for all nine transmissions. Compare each measurement with the Nyquist prediction.

Create a scatter plot of your experiment data. Put time to deliver 5MB on the y-axis, occupied bandwidth on the x-axis, and have the color of each data point indicate the number of signal levels. Add lines connecting data points of the same color.

**Lab report**: Include the scatter plot. Explain how changing bitrate changes bandwidth and transmission time, and how changing the number of signal levels changes bandwidth at a fixed bitrate.

Also take a screenshot of the waterfall image in the browser for each of these three transmissions, all at the same bitrate (2 Mbps) so that the only difference between them is the number of signal levels:

1. 2PSK (BPSK, `-p 2`) - throughout the transmission, the occupied bandwidth is about 2 MHz
2. 4PSK (QPSK, `-p 4`) - the occupied bandwidth is about 1 MHz
3. 16QAM (`-p 16`) - the occupied bandwidth is about 0.5 MHz

When you look at these three screenshots side by side, confirm that the bitrate, and therefore the transmission time (about 20 seconds for 5 MB), did not change, but the occupied bandwidth halved each time as the number of signal levels doubled. This is the Nyquist result: with the data rate fixed, more signal levels reduce the required bandwidth.

**Lab report**: Include the three waterfall screenshots and describe the bandwidth trend for BPSK, QPSK, and 16-QAM.

## Notes

This experiment was updated in September 2026, to use NovaSDR instead of ShinySDR (which was not compatible with modern SDRs).


### Debugging

If you aren't able to see the transmission in the NovaSDR window, you may have to make some adjustments; some testbeds may have more attenuation (signal loss) between the transmitter and receiver, and so the default gain settings are not sufficient to see the transmission. You can increase the gain on both the receiver and the transmitter:

- To increase the gain on the receiver, change `"gain": 40.0` (sb5) or `"gain": 30.0` (sb7) to a higher value in the `receivers*.json` file and restart NovaSDR.
- To increase the transmission amplitude on the transmitter, run the transmitter with `--tx-amplitude=0.8` at the end of the command, each time you run it. For example:

```
# runs on node1-2
time python3 /root/nyquist/src/narrowband_tx.py -f 2400e6 -r 0.5e6 -M 5 -p 2 --excess-bw=0.05 --tx-amplitude=0.8
```

You can also raise the TX gain on sb7, up to 31.5 dB, e.g. `--tx-gain 25`. On the B210, the TX gain is already at its maximum, 89 dB.

On POWDER, you can also use a smaller attenuation value than 15.

### Testbed hardware variants

The configuration files and the transmit commands differ slightly by
sandbox because the USRP model and its gain range differ.

**B210 (sb5 and POWDER):** `conf/config.json` + `conf/receivers.json` (gain 40 dB);
device is `type=b200`, subdevice `A:A`, TX gain up to 89 dB (default 89).

**SB7 (N210 with SBX daughterboard):** `conf/config-n210.json` +
`conf/receivers-n210.json` (gain 30 dB; the SBX RX gain range is 0-31.5 dB).
The radios are Ethernet devices at `addr=192.168.10.2`, subdevice `A:0`,
and TX gain is 0-31.5 dB so use `--tx-gain 20`. After imaging, the USRP
interface needs its IP assigned once on each node:

```
# runs on node1-1 and node1-2
ip addr add 192.168.10.1/24 dev enp4s0
```

then the transmitter command becomes

```
# runs on node1-2
time python3 /root/nyquist/src/narrowband_tx.py -f 2400e6 -r 0.5e6 -M 5 -p 2 \
  --excess-bw=0.05 --args addr=192.168.10.2 --subdev A:0 --tx-gain 20
```
