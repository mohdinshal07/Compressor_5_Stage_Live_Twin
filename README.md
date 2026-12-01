# Five-stage compressor: live digital twin

**Site:** https://mohdinshal07.github.io/Compressor_5_Stage_Live_Twin/

Web twin of a 3D-printed five-stage axial compressor. It can run a virtual rig, connect to the rig's ESP32 over USB (Chrome or Edge), and share the rig's readings live with view-only visitors.

- **Labels:** MEAS = received over USB or from a log marked as measured, SIM = simulated, EST = model estimate, DES = design value. Live sharing sends only telemetry received over USB, never virtual-rig or replayed data.
- **View-only:** viewers cannot send commands to the rig.
- **Signed:** each channel has its own key, and the viewer's browser checks the signature on every message. This shows which key sent a reading, not that the sensor is accurate. Use a viewer link that came from the rig team.
- **Relays:** readings pass through the public HiveMQ and EMQX MQTT brokers, with no uptime guarantee. Anyone with a viewer link can watch.
- The model has not been validated against rig measurements. This website is not a safety system or an emergency stop.
