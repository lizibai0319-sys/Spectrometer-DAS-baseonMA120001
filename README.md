# Spectrometer Data Acquisition System

A Python desktop application for visualizing spectrometer data. The public prototype uses a simulated spectrometer so the acquisition controls and live plot can be tried without lab hardware.

## Run the simulator

```sh
git clone https://github.com/lizibai0319-sys/Spectrometer-DAS-baseonMA120001.git
cd Spectrometer-DAS-baseonMA120001
python -m pip install -r requirements.txt
python main.py
```

1. Click **连接设备** (Connect Device) to connect to the simulator.
2. Click **开始采集** (Start Acquisition) to display the spectrum.
3. Change **积分时间** (Integration Time) to see how the simulated signal level responds. Enable **自动缩放 Y 轴** (Auto-Y) to keep the intensity range visible as values change.

## Features

- Live wavelength and intensity plot in PyQtGraph with a 50 ms refresh timer.
- Simulated spectra with 2,048 samples across 350–1,000 nm, two peaks, and noise.
- Automatic fitting on the first frame, optional continuous Y-axis autoscaling, and a manual fit button.
- Chinese labels and localized PyQtGraph menus.

## Code and hardware integration

| File | Role |
| --- | --- |
| [`main.py`](main.py) | The `SpectrometerDriver` simulator, acquisition timer, and PyQt6 application. |
| [`translation.py`](translation.py) | Chinese labels for PyQtGraph menus. |
| [`requirements.txt`](requirements.txt) | NumPy, PyQt6, and PyQtGraph dependencies. |

A hardware backend can reuse the window through the driver methods for connection, disconnection, integration time, and acquisition. `acquire_spectrum()` returns matching wavelength and intensity arrays. The current driver simulates all measurements. Device communication and calibration are future work.

## License

MIT, as declared in the [original project README](https://github.com/lizibai0319-sys/Spectrometer-DAS-baseonMA120001/blob/438bd5be56e6686898372fca556f44bfbedd276a/README.md).
