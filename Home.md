Autism spectrum disorder (ASD) is a complex neurodevelopmental condition characterized by social, communication, and behavioral challenges. One key feature of ASD is the difficulty in understanding and expressing emotions through facial expressions. Early diagnosis and intervention can significantly improve outcomes for individuals with ASD. Leveraging advancements in artificial intelligence (AI) and computer vision, innovative tools can be developed to analyze facial expressions for autism classification, assisting healthcare professionals in their decision-making process and enhancing patient care.

Modern AI-driven approaches, such as deep learning algorithms and convolutional neural networks (CNNs), have shown promising results in facial expression recognition tasks. These algorithms can be trained to detect and classify subtle emotional expressions by analyzing large annotated datasets of facial images. By identifying deviations from typical emotional responses in facial expressions, these algorithms can help in detecting ASD-related patterns.

The subject repository is responsible for Autism Classification. The subject architecture is trained on autistic children dataset. Currently inference architecture supports two modes for classification.

* Classification using classification layer
* Classification using one shot learning

In terms of classification using classification layer, the pretrained model can classify two follwoing classes.

* Autism
* Non-Autism

In terms of classification using one shot learning, the pretrained model classifies the sample on the basis of base data similarity.

The model used in this architecture is ***ResNet-50***, trained on subject data using ***Pytorch*** framework.