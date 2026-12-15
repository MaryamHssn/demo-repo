# OAI mode

• RFSimulator Blocks on Startup. When you run nr-softmodem --rfsim, the gNB acts as a TCP server (rfsimulator.serveraddr = "server"). After initializing NGAP/SCTP with your Open5GS core, the L1/PHY and MAC scheduling threads block and wait for nr-uesoftmodem to connect before processing frames or generating MAC logs.
• No Active Frames = No MAC Logs. Because no slots/frames are ticking while waiting for the UE socket, the MAC layer is idle and produces zero debug messages—leaving both /tmp/MAC.log and nrMAC-stats.log at 0 bytes.
• Legacy mac_log_infile Behavior. In OAI's 5G NR stack, mac_log_infile = 1 creates /tmp/MAC.log at startup via fopen(), but because nr-softmodem lacks an fflush() call on component log files and must be killed with Ctrl+C, that file almost always stays 0 bytes even after traffic starts.


# How to Get Your MAC Logs Immediately

Step 1: Disable mac_log_infile and strip terminal colors
In your gnb.sa.band78.fr1.106PRB.pci0.rfsim.conf, update log_config:
text
log_config :
{
  global_log_level   = "info";
  mac_log_level      = "debug";
  mac_log_infile     = 0;
  global_log_options = ("nocolor", "level", "time");
};

Step 2: Launch the gNB with stdbuf and grep redirection
Run the gNB so MAC logs stream directly to disk in real time (without buffering):
bash
sudo stdbuf -oL ./nr-softmodem \
  -O ~/openairinterface5g/targets/PROJECTS/GENERIC-NR-5GC/CONF/gnb.sa.band78.fr1.106PRB.pci0.rfsim.conf \
  --rfsim 2>&1 | tee gnb_all.log | grep --line-buffered "\[MAC\]" > mac_debug.log





## application goodput
Application goodput is the useful token payload successfully delivered by the application, divided by the client-side transfer completion time.

For each token transfer:
goodput = token payload bytes × 8 / total client completion time

In the report, it is calculated as:

total_bytes = sum of token payload bytes for successful transfers
completion_seconds = sum of client_completion_seconds
'
application_goodput_mbps =
    total_bytes × 8 / completion_seconds / 1,000,000
'
For example, Case 3:
'
Token payload per transfer: 24,576 bytes
182 successful transfers
Total payload: 4,472,832 bytes
Sum of transfer completion times: approximately 60.0 seconds
Goodput: 4.472832 MB × 8 / 60 ≈ 0.596 Mbps
'
The transfer completion timer starts before the client opens the TCP socket and stops after the server sends back an acknowledgement.

It includes:

TCP connection setup
Sending token bytes
Server processing and acknowledgement waiting
Network delay and retransmissions
TCP/application queuing during transfer
It does not include:

Tokenization time
Packet/IP/TCP header overhead
Raw source-image size
Lower-layer gNB radio overhead
Therefore, application goodput is lower than the tunnel packet-capture bandwidth and is a measure of useful application throughput experienced by the token client, not guaranteed physical or radio bandwidth.

## transfer completion and PS95
Transfer completion time is the measured time for one token transfer:
TCP connect + send token payload + receive server acknowledgement

It starts before connecting and ends when the server acknowledgment arrives.

P95 latency is the 95th percentile of these completion times. It means:

    95% of transfers completed within this time
    5% took longer
    It shows the slow-tail behavior better than the mean
For Case 3, mean = 0.330 seconds and P95 = 0.766 seconds. Case 3 is faster and more consistent than the other cases.

## individual token transfer latency
It is the completion time of one repetition of the complete 24,576-byte image-token payload:
'
open TCP connection
+ send 24,576-byte payload
+ wait for server acknowledgement
= one transfer latency
'
It is measured separately for every successful transfer. The boxplot compares the distribution of these individual latency values across the three QoS settings.

## TCP RTT and retransmission
TCP RTT is the network round-trip delay estimated by the Linux TCP stack:

It approximates the time for a TCP segment to reach the server and receive an acknowledgment.
It is measured after each token connection completes, using Linux TCP_INFO.
It includes network, core, gNB, and server-side delay, not radio delay alone.
TCP retransmission occurs when the sender does not receive timely acknowledgment for a TCP segment, so TCP sends that segment again.

Retransmissions indicate loss or excessive delay.
Higher retransmission counts usually mean less reliable or more delayed delivery.
The report sums retransmission counters across the token TCP transfers.
Lower RTT and fewer retransmissions generally indicate better token-transfer performance.

## Port 5401 tunnel packet-capture results
It is a network-level capture of traffic at the UE tunnel interface for TCP port 5401.

In this test:

tcpdump captured packets on oaitun_ue1.
The capture filter included only tcp port 5401.
Port 5401 is the server destination port used by token uploads.
Uplink: UE to server token traffic.
Downlink: server acknowledgments and any server-to-UE packet traffic.
The report derives:

Captured frame bandwidth, including IP/TCP headers and retransmissions.
TCP payload bandwidth, representing useful bytes.
Packet counts and retransmitted packets.
TCP ACK RTT where tshark can identify it.
For the uplink result:

Useful TCP payload is measured as tcp.len × 8 / capture duration.
Frame bandwidth uses the complete captured packet length instead.
This capture is tunnel/interface bandwidth, not gNB physical-radio throughput. It does not prove which QoS flow/QFI carried the packets.

