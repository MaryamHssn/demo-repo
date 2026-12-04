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
