# RPLIDAR ROS

ROS 2 package for SLAMTEC RPLIDAR on Qualcomm platforms.

Slamtec RPLIDAR driver and laser scan topic publishing. Supports RPLIDAR A1/A2/A3/S1/S2/S3/T1 via serial, TCP, or UDP channel.

---

## Table of Contents

- [APIs](#apis)
- [Usage](#usage)
- [Build from Source](#build-from-source)
- [License](#license)

---

## APIs

### `rplidar_node`

| Direction | Type | Name |
|---|---|---|
| Published topic | `sensor_msgs/msg/LaserScan` | `/scan` |

#### Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `channel_type` | string | `serial` | Connection channel: `serial`, `tcp`, or `udp` |
| `serial_port` | string | `/dev/ttyUSB0` | Serial port device path |
| `serial_baudrate` | int | `1000000` | Serial baud rate (use `115200` for A1/A2, `256000` for A3) |
| `tcp_ip` | string | `192.168.0.7` | TCP host IP (when `channel_type=tcp`) |
| `tcp_port` | int | `20108` | TCP port (when `channel_type=tcp`) |
| `udp_ip` | string | `192.168.11.2` | UDP host IP (when `channel_type=udp`) |
| `udp_port` | int | `8089` | UDP port (when `channel_type=udp`) |
| `frame_id` | string | `laser_frame` | TF frame ID attached to the scan message |
| `inverted` | bool | `false` | Invert scan direction |
| `angle_compensate` | bool | `false` | Enable angle compensation for denser scan data |
| `scan_mode` | string | *(default)* | Lidar scan mode (e.g., `Sensitivity`, `Boost`) |
| `scan_frequency` | float | `10.0` | Scan frequency in Hz (`20.0` default for UDP) |

### `rplidar_client`

| Direction | Type | Name |
|---|---|---|
| Subscribed topic | `sensor_msgs/msg/LaserScan` | `/scan` |

---

## Usage

### Serial connection

```bash
source /opt/ros/jazzy/setup.bash

ros2 launch rplidar_ros rplidar_a3_launch.py
```

### Subscribe to scan data (client node)

```bash
source /opt/ros/jazzy/setup.bash

ros2 run rplidar_ros rplidar_client
```

---

## Build from Source

Source is located at `sources/robotics/external/rplidar_ros/` in the workspace.

### Build

```bash
cd build-utils/ubuntu/
python3 build.py --gen-debians --package ros-jazzy-rplidar-ros
```

Built `.deb` files are output to:

```
<workspace>/debian_packages/oss/ros-jazzy-rplidar-ros/
```

### Build dependencies

| Package | Source |
|---|---|
| `ros-jazzy-rclcpp` | apt |
| `ros-jazzy-sensor-msgs` | apt |
| `ros-jazzy-std-srvs` | apt |
| `ros-jazzy-ament-cmake` | apt |

---

## License

This project is licensed under the **BSD 3-Clause-Clear ("New" or "Revised") License**.
