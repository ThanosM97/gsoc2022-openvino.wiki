This timeline is organized based on the official Google Summer of Code 2022 [timeline](https://developers.google.com/open-source/gsoc/timeline). For a more extensive timeline you could look at the repository's [commits](https://github.com/ThanosM97/gsoc2022-openvino/commits/main?before=50b2b4fca517de9d70f5f6b46a36e992a142d0e9+35&branch=main&qualified_name=refs%2Fheads%2Fmain).

* **Student Application Work (March 7 - April 19)**
    * Get familiar with the OpenVINO Toolkit
    * Read documentation about the project
    * Create a [notebook](https://github.com/openvinotoolkit/openvino_notebooks/tree/main/notebooks/217-vision-deblur) demonstrating a use case of OpenVINO
    * Create a [pull request](https://github.com/openvinotoolkit/openvino_notebooks/pull/473)
    * Discuss project details with mentors ([mailing list](https://lists.01.org/hyperkitty/list/gsoc@lists.01.org/thread/BUVJAEUKUFWI3KLRBRA2236TYKR7GQBV/))
    * Write and submit a project proposal

* **Community Bonding Period (May 20 - June 12)**
    * Get to know mentors and the OpenVINO GSoC community
    * Finalize project details
    * Set timeline and milestones
    * Read documentation and papers

* **Phase 1 (June 13 - July 25)**
    * Generate a synthetic dataset using the teacher network ([script](https://github.com/ThanosM97/gsoc2022-openvino/blob/main/generation/create_dataset.py), [commit](https://github.com/ThanosM97/gsoc2022-openvino/commit/afd6747ada466dfdf4b4ac00107e57264648275b))
    * Create DiStyleGAN model ([script](https://github.com/ThanosM97/gsoc2022-openvino/blob/main/generation/distylegan.py), [initial commit](https://github.com/ThanosM97/gsoc2022-openvino/commit/a023bcf0693112b145fe1a0b01651120fa29ba65), [final commit](https://github.com/ThanosM97/gsoc2022-openvino/commit/a8633800f596f5dd62e8190a0a3338a4a4722e65))
    * Create script to generate a GIF illustrating the training process of DiStyleGAN ([script](https://github.com/ThanosM97/gsoc2022-openvino/blob/main/generation/gifmaker.py), [commit](https://github.com/ThanosM97/gsoc2022-openvino/commit/2439278587d945949eba1998e3f84aa8e9bb0357))
    * Create script for t-SNE visualization of DiStyleGAN's synthetic samples ([script](https://github.com/ThanosM97/gsoc2022-openvino/blob/main/generation/tsne.py), [commit](https://github.com/ThanosM97/gsoc2022-openvino/commit/ce105fe5ae58ba080830914bd80f7b6d3d29e3ba))
    * Write a [blog](https://medium.com/openvino-toolkit/train-a-dl-model-for-synthetic-data-generation-for-model-optimization-with-openvino-part-1-314252de7148) for the work of Phase 1

* **Phase 2 (July 26 - September 4)**
    * Create a flask webapp for image generation using DiStyleGAN ([webapp](https://github.com/ThanosM97/gsoc2022-openvino/tree/main/webapp), [commit](https://github.com/ThanosM97/gsoc2022-openvino/commit/491f8a66ce5cce3e319338dadc35150e981f211d)
    * Create a notebook for Default Quantization with OpenVINO ([notebook](https://github.com/ThanosM97/gsoc2022-openvino/blob/main/optimization/defaultQuantization.ipynb), [commit](https://github.com/ThanosM97/gsoc2022-openvino/commit/f8f4853b7aa41f7708d2ef48f50eb5e3367bd6aa))
    * Create a notebook for Accuracy-aware Quantization with OpenVINo ([notebook](https://github.com/ThanosM97/gsoc2022-openvino/blob/main/optimization/accuracyQuantization.ipynb), [commit](https://github.com/ThanosM97/gsoc2022-openvino/commit/d414f90639d22264398e49078dc58ce5ca5e2389))
    * Write a [blog](https://medium.com/openvino-toolkit/train-a-dl-model-for-synthetic-data-generation-for-model-optimization-with-openvino-part-2-fe1e0fb68400) for the work of Phase 2