# TCD1304DG + STM32F407 Linear CCD Spectrometer

This project pairs a four-layer TCD1304DG sensor interface board with an STM32F407 development board. The PCB handles CCD timing, power filtering, and analog signal conditioning. The Python desktop application provides a live spectrum viewer with a built-in simulator.

![Annotated four-layer PCB stackup and routing](hardware/figures/pcb-stackup.jpg)

## Hardware

The 90 × 65 mm board buffers the STM32's timing signals, reads the linear CCD's analog output, and conditions it for the STM32 ADC. An inner ground plane provides a continuous reference for the signal layers.

- [Hardware design and KiCad setup](hardware/README.md)
- [Schematic PDF](hardware/figures/schematic.pdf)
- [Design checks and LTspice results](hardware/README.md#verification-and-build-status)

The v0.6 package is a pre-fabrication prototype. The included reports cover schematic and layout checks and SPICE simulations.

## Run the desktop simulator

```sh
git clone https://github.com/lizibai0319-sys/Spectrometer-DAS-baseonMA120001.git
cd Spectrometer-DAS-baseonMA120001
python -m pip install -r requirements.txt
python main.py
```

1. Click **连接设备** (Connect Device) to connect to the simulator.
2. Click **开始采集** (Start Acquisition) to plot a simulated spectrum.
3. Adjust **积分时间** (Integration Time) to change the simulated signal level. Enable **自动缩放 Y 轴** (Auto-Y) to keep the intensity range in view.

The simulator generates 2,048 samples across 350–1,000 nm and uses a 50 ms plot refresh timer. [`main.py`](main.py) contains the simulated driver and PyQt6 window. [`translation.py`](translation.py) localizes the PyQtGraph menus. The current application runs in simulation mode. A hardware acquisition driver and wavelength calibration are future work.

## Software license

MIT, as declared in the [original software README](https://github.com/lizibai0319-sys/Spectrometer-DAS-baseonMA120001/blob/438bd5be56e6686898372fca556f44bfbedd276a/README.md).
