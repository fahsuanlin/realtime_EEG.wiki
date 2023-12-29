## 1. Definitions

- "PC": A Windows PC with Bittium software to communicate with the EEG amplifier.
- "EEG": Bittium EEG amplifier.
- "MAC": A Mac PC with Matlab to visualize Bittium EEG signals (via real-time outputs). This PC **cannot** control Bittium EEG amplifier (because Bittium does not provide a controller for Mac)
- "real-time target": A real-time computer (by Speedgoat). We also call it 'speedgoat' sometimes.


## 2. Connection between EEG and PC
This is just to make sure that 1) EEG can be configured and recorded by PC, and 2) data can be output via real-time output port to PC. The timing is **NOT** accurate.

[[https://github.com/fahsuanlin/realtime_EEG/blob/main/images/connect_eeg_pc.png]]

## 3. Connection between EEG, PC, and Mac
This is just to make sure that 1) EEG can be configured and recorded by PC, and 2) data can be output via real-time output port to a Mac in Matlab. The timing is **NOT** accurate.

[[https://github.com/fahsuanlin/realtime_EEG/blob/main/images/connect_eeg_pc_mac.png]]

## 4. Connection between EEG, PC, and a real-time target
This is just to make sure that 1) EEG can be configured and recorded by PC, and 2) data can be output via real-time output port to a real-time target machine. The timing **is** accurate.

[[https://github.com/fahsuanlin/realtime_EEG/blob/main/images/connect_eeg_pc_rt.png]]
