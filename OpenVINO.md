The [OpenVINO](https://docs.openvino.ai/latest/index.html) (Open Visual Inference and Neural network Optimization) Toolkit is an open-source tool, originally developed by Intel, that enables optimization of deep learning models and deployment on Intel hardware using a developed inference engine.

## Model Optimizer

The purpose of OpenVINO's model optimizer is to convert deep learning models developed on several frameworks (e.g. TensorFlow, PyTorch, Caffe, etc.) to an Intermediate Representation (IR) of the model which enables inference on OpenVINO's runtime. The produced IR model is optimized for the selected target device, improving the inference speed and at the same time keeping the model's accuracy constant. The IR model can be further optimized using the OpenVINO's Post-training Optimization Tool. For more information about the model optimizer, refer to the [official documentation](https://docs.openvino.ai/latest/openvino_docs_MO_DG_Deep_Learning_Model_Optimizer_DevGuide.html).

<p align="center">
<img src="https://user-images.githubusercontent.com/41332813/188279350-a7a6af05-53c3-4ba4-a8a9-26707633b43e.png" alt="Model Optimizer Workflow" width="600"/>
</p>
<p align="center"> Model Optimizer Workflow (<a href="https://docs.openvino.ai/latest/openvino_docs_MO_DG_Deep_Learning_Model_Optimizer_DevGuide.html">source</a>)</p>


## Post-training Optimization Tool

OpenVINO's Post-training Optimization Tool provides two quantization methods to optimize a model's performance. Since it is performed post-training, it does not require a dataset, but rather a representative calibration set (e.g., 300 samples). Furthermore, the model has to be first converted to OpenVINO's IR format. Granted these requirements, a floating-precision model (FP32 or FP16) can be quantized to 8-bit integer-precision using either the [Default Quantization](https://docs.openvino.ai/latest/pot_default_quantization_usage.html#doxid-pot-default-quantization-usage) algorithm, or the [Accuracy-aware](https://docs.openvino.ai/latest/pot_accuracyaware_usage.html#doxid-pot-accuracyaware-usage) quantization algorithm. The former is recommended as a first step, since it leads to satisfactory  performance for the majority of the cases and it only requires an unannotated calibration dataset, while the latter focuses on keeping the accuracy at a specific range, thus requiring an annotated calibration dataset. Figure 2 showcases the optimization workflow.

<p align="center">
<img src="https://user-images.githubusercontent.com/41332813/188279380-886d8193-3ea6-456a-9848-dde107d8f228.png" alt="Post-training Model Optimization Workflow" width="600"/>
</p>
<p align="center"> Post-training Model Optimization Workflow (<a href="https://docs.openvino.ai/latest/pot_introduction.html#doxid-pot-introduction">source</a>)</p>
