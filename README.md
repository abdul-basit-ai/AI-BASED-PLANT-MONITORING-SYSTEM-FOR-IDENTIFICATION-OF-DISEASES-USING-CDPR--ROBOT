<div align="center">

# Plant Disease Monitoring with a Cable-Driven Robot

Bahria University electrical engineering capstone · Computer vision · Raspberry Pi

</div>

> **Problem.** Inspecting leaves by hand takes time. Could a robot move a camera over plants and use a compact image classifier to flag visible signs of disease?
>
> **Answer.** The team built a cable-driven parallel robot (CDPR) prototype with a camera and Raspberry Pi at its end effector. The model study compared five CNNs across 18 reported leaf-image classes from apple, grape, potato, and tomato. ResNet50 led on reported test accuracy. The report favored the MobileNet family for the Pi’s compute budget. [Defense report](Final%20Defense%20Report.pdf)

<p align="center">
  <img src="https://github.com/user-attachments/assets/0c729f71-f1b0-4283-878e-1e71ee582ebb" width="300" alt="Camera module mounted on the cable-driven robot end effector">
  <br>
  <sub>Camera module on the CDPR end effector. See Chapter 2 of the defense report for the system design.</sub>
</p>

## From leaf image to prediction

```mermaid
flowchart LR
    A["CDPR positions the camera"] --> B["Camera captures a leaf image"]
    B --> C["Raspberry Pi preprocesses the frame"]
    C --> D["CNN predicts a leaf class"]
    D --> E["Display the prediction"]
    classDef motion fill:#dcefe0,stroke:#367650,color:#173825
    classDef vision fill:#e8f0fc,stroke:#3d6c9f,color:#193550
    class A,B motion
    class C,D,E vision
```

The report documents the prototype and describes a TensorFlow Lite inference pipeline for the Pi. The checked-in notebook covers the training side. It uses a frozen ImageNet-pretrained MobileNetV2 backbone, global average pooling, and a softmax classification head. [Hardware and pipeline, Chapters 2–3](Final%20Defense%20Report.pdf) · [MobileNetV2 notebook](main_model.ipynb.ipynb)

## Reported model comparison

The defense report describes 7,200 original images and a nominal 75/15/10 train, validation, and test split. Each model ran for 50 epochs with a batch size of 32. The figures below come from Table 4.1 on page 61. [Defense report](Final%20Defense%20Report.pdf)

| Model | Reported test accuracy |
| --- | ---: |
| **ResNet50** | **98.61%** |
| VGG16 | 95.73% |
| VGG19 | 91.67% |
| MobileNetV2 | 91.04% |
| MobileNet | 90.66% |

The report describes augmentation before partitioning. Reproducing the comparison would require checking that variants of each original image stayed in one split. The table measures the image dataset. Field accuracy and Raspberry Pi latency remain unverified here.

## Explore the project

| Artifact | What it contains |
| --- | --- |
| [Defense report](Final%20Defense%20Report.pdf) | Dataset, prototype design, training curves, and model comparison |
| [Project poster](Standee%205%20by%202%20%281%29.pdf) | Presentation overview of the system |
| [MobileNetV2 notebook](main_model.ipynb.ipynb) | Image loading, Keras training, evaluation, and model export code |
| [Literature review workbook](Literarture%20Review%20of%20Image%20Processing%20Techniques%20used%20in%20Agriculture%20Sector%20%282%29.xlsx) | Background research on agricultural image processing |

The notebook expects class folders at `/kaggle/input/mini-plant-village` and resizes images to 256 × 256 pixels. Training requires supplying the dataset. Running on the robot also requires exported weights and a Pi runtime. A test-accuracy cell also needs its leading indentation corrected before a run from top to bottom.

## Credits and license

Abdul Basit, Aniqa Firdous, and Abdul Aziz completed the capstone under the supervision of Dr. Abdul Attayyab Khan. [Project attribution](Final%20Defense%20Report.pdf) · [MIT license](LICENSE)
