# SPEDark Dataset: Safety Personal Equipment Dataset in Low Light Environments
A dedicated dataset for safety protection equipment detection in low-light scenarios (e.g., grain depots), supporting research on lightweight object detection, low-light image enhancement, and small-target detection.

## Dataset Overview
- **Dataset Name**: SPEDark (Safety Personal Equipment dataset in low light)
- **Task Type**: Object Detection (YOLO format)
- **Target Categories**: 3 classes (person, safety helmet, ventilator)
- **Total Images**: 18,000 (training: 12,600; validation: 3,600; test: 1,800)
- **Annotation Format**: YOLO v8/v10 compatible (txt files, normalized coordinates)
- **Image Format**: JPEG/PNG (resolution varies, consistent with real grain depot monitoring scenarios)
- **Dataset Split Ratio**: 70% (train) : 20% (val) : 10% (test) (RoboFlow recommended split strategy)

## Dataset Characteristics
SPEDark is constructed to simulate real-world low-light industrial scenarios (focusing on grain depots) with three key features:
1. **Low-light Environment**: Images captured under weak illumination (grain depots with small windows and large internal spaces) with indistinct texture details.
2. **High Dust Interference**: Blurred images caused by grain dust during loading/unloading, stacking, and surface turning processes.
3. **Small-target Dominance**: Long-distance shooting from central depot cameras results in small-scale targets (mainstream target size < 30×30 pixels).

## Target Category Definitions
| Class ID | Class Name | Description & Annotation Rules |
|----------|------------|--------------------------------|
| 0        | person     | Full-body or upper-body regions of workers in grain depots; annotation covers visible body area. |
| 1        | safety helmet | Standard safety helmets worn on the head; must fully cover the top of the head (handheld, hanging, or ordinary hats are not annotated). Annotation covers the entire helmet area. |
| 2        | ventilator | Complete set including oxygen cylinder (carried on the back) and oxygen mask (covering mouth and nose); annotation covers the integrated upper-body equipment area. |

## Data Sources
1. **Web Crawled Images**: 6,000 low-light scene images (filtered to retain grain depot-related scenarios, ensuring data diversity).
2. **Self-collected Images**: 6,000 images from cooperative grain depots (controllable low-light environments, covering fumigation, loading/unloading, and storage scenes).
3. **Data Augmentation**: Original 12,000 images are augmented with random rotation (±15°), brightness adjustment, and dust simulation to expand to 18,000 images.

## Dataset Structure
