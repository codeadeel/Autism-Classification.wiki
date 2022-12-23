Every component of architecture is containerized, so container building container and respective execution requires certain set of commands. Following commands can be used for respective container builds:

## Inference Server

Autism classification inference server is responsible of batched inference and results computation for clients. It can handle multiple input modes for inference subject to data or parameters provided. To build the container, following command can be used:

```bash
docker build -t autism_classification:server -f Build_Server .
```

Also, to execute container, following command can be used:

```bash
docker run --rm -it --gpus all \
    -v [ Required: Your Directory Path to Saved Output Files ]:/resources \
    -v [ Optional: Your Path to Base Data Directory ]:/data \
    -p [ Your Port to Expose Server ]:8080 \
    autism_classification:server [ Your Arguments ]
```

For the more automated approach, following command can be used:

```bash
docker run --rm -it --gpus all \
    -v [ Required: Your Directory Path to Saved Output Files ]:/resources \
    -v [ Optional: Your Path to Base Data Directory ]:/data \
    -p [ Your Port to Expose Server ]:8080 \
    codeadeel/autism_classification:server [ Your Arguments ]
```

## Trainer
Training on the subject data can be automatically done and handled by training pipeline. To build the container, following command can be used:

```bash
docker build -t autism_classification:trainer -f Build_Trainer .
```

Also, to execute container, following command can be used:

```bash
docker run --rm -it --gpus all \
    -v [ Required: Your Path to Data Directory ]:/data \
    -v [ Required / Optional: Your Directory Path to Save Output Files ]:/resources \
    autism_classification:trainer [ Your Arguments ]
```

For the more automated approach, following command can be used:

```bash
docker run --rm -it --gpus all \
    -v [ Required: Your Path to Data Directory ]:/data \
    -v [ Required / Optional: Your Directory Path to Save Output Files ]:/resources \
    codeadeel/autism_classification:trainer [ Your Arguments ]
```

## Inference
For inference on subject images, you can simply used the [inference client][infclient], from terminal or command line, with the following arguments:

```bash
usage: inference_client.py [-h] -l LINKS [LINKS ...] -ip SERVER_IP

Autism Classification Inference Client.

optional arguments:
  -h,  --help                   show this help message and exit
  -l,  --links [LINKS ...]      Absolute Address of Subject Images
  -ip, --server_ip              IP Address to REST Server => IP:Port
```

Also in terms of API usage:

```python
from inference_client import *

autism_classification_inference_server_ip = 'http://172.17.0.2:8080'

img1 = 'some image path'
img2 = 'some image path'

img_batch = [img1, img2, ...]

target_server = Classify(autism_classification_inference_server_ip)

results, status_code = target_server(img_batch)
```

[infclient]: https://github.com/codeadeel/Autism-Classification/blob/main/Server/inference_client.py