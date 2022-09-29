The whole system is based on server-client architecture. This allows easy usablity and integration without multi accelaration devices and extra resource consumption.

## Macro Architecture
The macro architecture is shown below:

![Autism Classification Macro Architecture][macro architecture]

The above macro architecture is based on following pointers:


* Everything is containerized.
* Training pipeline with fetch data, process it and save trained model onto persistent storage.
* Output resources will be loaded by **Autism Classification Inference Server**, and server will be ready for inference.
* Clients can connect to a single server for inference in ***batched mode***, using REST API.

## Micro Architecture
The micro architecture is also shown below:

![Autism Classification Micro Architecture][micro architecture]

The above micro architecture is based on following pointer:

* Everything is containerized.
* Input images will be converted to batches using batch handler.
* Batched of images will be sent to AI inference server using request handler.
* AI inference server handles batched inputs using REST API.
* Input batch will be processed to CUDA tensor.
* Inference will be done on ***GPU / CPU*** in Pytorch.
* Results are returned to respective client using request handler.
* Request handler on the client side, processes results and make it ready for utilization.

[macro architecture]: https://github.com/codeadeel/Autism-Classification/raw/main/MarkDown-Data/macro_architecture.jpg
[micro architecture]: https://github.com/codeadeel/Autism-Classification/raw/main/MarkDown-Data/micro_architecture.jpg