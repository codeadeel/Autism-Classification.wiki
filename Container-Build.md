Every component of architecture is containerized, so container building container and respective execution requires certain set of commands. Following commands can be used for respective container builds:

## Inference Server

Autism classification inference server is responsible of batched inference and results computation for clients. It can handle multiple input modes for inference subject to data or parameters provided. To build the container, following command can be used:

```bash
docker build -t autism_classification:server -f Build_Server .
```

Also, to execute container, following command can be used:

```bash
docker run --rm -it --gpus all \
    -v [ Required: Your Directory Path to Save Output Files ]:/resources \
    -v [ Required: Your Path to Base Data Directory ]:/data \
    -p [ Your Port to Expose Server ]:8080 \
    autism_classification:server [ Your Arguments ]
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