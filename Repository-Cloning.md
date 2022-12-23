It is required to download trained resources from storage bucket. The cloning and setup procedure for this repository is given below:

```bash
# To clone repository
git clone https://github.com/codeadeel/Autism-Classification.git
# To download trained resources
cd ./Autism-Classification
mkdir ./Resources
mkdir ./Resources/pretrained
mkdir ./Resources/pretrained/logs
mkdir ./Resources/pretrained/models
wget -O ./Resources/resnet50-11ad3fa6.pth https://storage.googleapis.com/codeadeel-github/Autism-Classification/resnet50-11ad3fa6.pth
wget -O ./Resources/pretrained/labels https://storage.googleapis.com/codeadeel-github/Autism-Classification/labels
wget -O ./Resources/pretrained/logs/logs https://storage.googleapis.com/codeadeel-github/Autism-Classification/logs/logs
wget -O ./Resources/pretrained/models/model_21 https://storage.googleapis.com/codeadeel-github/Autism-Classification/models/model_21
wget -O ./Resources/pretrained/models/model_24 https://storage.googleapis.com/codeadeel-github/Autism-Classification/models/model_24
```

[gdown link]: https://github.com/wkentaro/gdown