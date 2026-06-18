# Intrusion_Detection-
Wi-Fi Deauth Attack Detector — ESP32 IDS
I've been learning Wi-Fi security for a while now, and deauth attacks genuinely caught me off guard. The idea that you can kick devices off a network with a single spoofed packet — no authentication, no handshake — felt like something worth actually building a defense for, not just reading about.
So I did.
A two-ESP32 intrusion detection system. One acts as the attacker, the other as a passive sniffer. The detector watches 802.11 management frames in real time and screams when something looks wrong.
No internet needed. Fully air-gapped.
How it works
The core problem with detecting deauth attacks is noise. Deauth frames appear on normal networks all the time — a single frame means nothing. So I built two things into the detection logic:
A frame rate threshold — the system only alerts when deauth frames cross a defined count within a fixed time window. Single stray frames get ignored.
A sliding window — static windows miss short bursts because they average everything out. A sliding window shifts forward continuously, so a sudden spike gets caught the moment it happens, even if overall traffic looks normal.
Getting the threshold right was honestly the hardest part. Too low and it panics constantly. Too high and a real attack walks right through. Took a lot of trial and error to land somewhere useful.
