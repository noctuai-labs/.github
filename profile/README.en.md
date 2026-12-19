# Noctuai Labs

[Polski](https://github.com/noctuai-labs/.github/blob/main/profile/README.md) · **English**

> [!NOTE]
> **Looking for the current production Noctuai industrial platform?** This organization hosts the open R&D archive for EU/NCBR project `POIR.01.01.01-00-0611/20`. For the current on-premise Noctuai platform, official Docker / VMS / MCP deployment toolkits, and a free 30-day offline trial, visit **[noctuai.com](https://noctuai.com/)**, **[noctuai.com/pricing](https://noctuai.com/pricing/)**, and **[github.com/Noctuai](https://github.com/Noctuai)**.

At Noctuai, we developed a system that analyzes camera footage on edge devices. Here we share the results of our research on **detecting falls** and **identifying fire and smoke**.

The Polish National Centre for Research and Development (NCBR) provided funding for project [POIR.01.01.01-00-0611/20](https://www.gov.pl/attachment/86f90eb4-9baa-45cd-b103-fd1207a024de#page=5) under the Smart Growth Operational Programme.

## Datasets

You can access [all files on Google Drive](https://drive.google.com/drive/folders/1M8r6p14EwQXQ1n--ThCsZk-4T4bJw6UL) without signing in. To check the data format before downloading the full dataset, try the [sample of 4 fire and smoke images with 15 annotations](https://drive.google.com/file/d/1Z6xcr9sXA8WsvlGdYJMV2iT3J2EJRims/view).

| Dataset | Contents | Download |
|---|---|---|
| Fall detection | 7,004 synthetic video sequences and 588,546 label files | [ZIP v1](https://drive.google.com/file/d/1jjTPWD-oKtJcc1Gje0cd3mx5q2c0qAJr/view) |
| Fire and smoke | 5,910 synthetic images and 12,586 annotations in COCO format | [ZIP v1](https://drive.google.com/file/d/10sZZ3t_y-X5MN_s_pvIeMQkWfuCU9Y1D/view) |
| CNBOP-PIB test dataset | 40 clips of 20 seconds each from trials recorded with 7 cameras. The clips contain no identifiable people or audio. | [ZIP v1.1](https://drive.google.com/file/d/1kO1OdElhTzMm3mJlwT2p214OMDdOGN8i/view) |

## Model weights

The five ONNX files are available in two packages.

- **[Fall, fire and smoke detection (ZIP v1.3)](https://drive.google.com/file/d/1zBVXZ7OatwIp7MXXmQ0dIoR3BqtA2-_1/view)** contains a YOLOX-S person detector, an EfficientNetV2-B0 fall classifier and two variants of the fire and smoke classifier. One variant also produces an activation map.
- **[General-purpose YOLOX-S detector (ZIP v1)](https://drive.google.com/file/d/1O-65wiRU7u7salB7k_NyzFeUDBEy4lSZ/view)** contains Megvii’s model with input and output formats we adapted for the Video Processing Application (VPA).

## Source code

| Repository | Role in the system |
|---|---|
| [vpa](https://github.com/noctuai-labs/vpa) | Analyzes video to detect events including falls, fire and smoke |
| [wpak](https://github.com/noctuai-labs/wpak) | Detects anomalies in camera streams and evaluates experimental results |
| [backend](https://github.com/noctuai-labs/backend) | Provides an API for managing video streams, analytics settings and users |
| [frontend](https://github.com/noctuai-labs/frontend) | Provides a user interface for configuring the system and reviewing events |
| [reporting-service](https://github.com/noctuai-labs/reporting-service) | Processes and reports alarm events |
| [ptz-contol](https://github.com/noctuai-labs/ptz-contol) | Directs a pan-tilt-zoom (PTZ) camera toward a detected event |

## Licenses

- Noctuai source code is available under the [GNU Affero General Public License, version 3 only](https://github.com/noctuai-labs/vpa/blob/main/LICENSE) (`AGPL-3.0-only`).
- The datasets and sample are available under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0).
- The model weights are available under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).

Third-party components retain their respective licenses. See the notices for [VPA](https://github.com/noctuai-labs/vpa/blob/main/THIRD_PARTY_NOTICES.md) and [WPAK](https://github.com/noctuai-labs/wpak/blob/main/THIRD_PARTY_NOTICES.md).
