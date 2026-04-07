# Carla Plugin Presets

These files are presets of audio plugins for Carla. 

Warning: Upon loading these plugins, it might still not work. 
Check the patchbay, the plugins may not be connected to the device output/input

## Requirement
- Linux
- Carla

### Audio Plugins
- [Linux Studio Plugin](https://lsp-plug.in/)
- [GxPlugin](https://github.com/brummer10/gxplugins.lv2)

## How to Setup
1. Open Carla
2. Open "Configure Settings"
3. In Engine tab, set the following
- Audio Driver: Jack (Carla doest let you decide the buffer and sample rate)
- Process Mode: Multiple Clients
4. Restart Engine
5. Open/Set Plugin 


## Might Try Next
- DIY MIDI