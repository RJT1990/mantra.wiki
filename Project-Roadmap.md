# Roadmap

**Last updated:** 8 October 2018

Mantra is a community effort and everyone is welcome to contribute. This Roadmap document provides guidance about the priorities of the project and where development focus is likely to be located within the immediate future. We are driven by community feedback and contributions.

# Features

## Cloud Integration

Currently **mantra** supports an AWS backend. We would like the framework to be cloud-agnostic and support additional cloud providers such as:

- Google Cloud
- Microsoft Azure

This would enable the provisioning of instances on these cloud providers, and also provide alternatives to S3 as the default place to store code, data and models. Contributions are very welcome for these cloud integrations.

## Framework Integration

Currently **mantra** supports PyTorch and TensorFlow. We would like to support additional popular frameworks such as:

- Scikit-learn 
- XGBoost
- Stan (and other Bayesian libraries such as PyMC3, Prophet, and so on)

Contributions are very welcome for these frameworks. We should warn contributors that we would still like mantra's primary focus to be on deep learning models, but if a machine learning framework is sufficiently popular, then we will consider it.

## API Design Ideas

Currently **mantra** uses an object-oriented approach through the `MantraModel` class:

```python
from mantraml.models import MantraModel
```
This class contains methods for cloud configuration, allowing mantra to easily recognise your model and set it up in a cloud instance (ready for training) or locally, as well as versioning support for your models and data. The other steps that are required to use mantra support are to:

1. Define your logic in a `run()` method within the class - mantra will call this method when training your model.
2. Write an `__init__(self, data, task)` method that has data and task as arguments - this allows model, dataset and task composability, allowing you to easily swap out datasets and tasks when trying out a model.
3. Use of callbacks to track the model during training so you can monitor during training, and evaluate after training is complete. For example, the necessary Keras callbacks are:

```python
tb_callback = TensorBoard(mantra_model=self, write_graph=True, write_images=True)
exp_callback = StoreTrial(mantra_model=self)
eval_callback = EvaluateTask(mantra_model=self)
checkpoint_callback = ModelCheckpoint(mantra_model=self)
```

4. If using a task to evaluate the model, the user should also write a `predict()` method in the class so that mantra knows how to use a model to make predictions (that can then be evaluated)

As we can see, to get these benefits of (a) cloud devops abstraction, (b) data and models versioning, (c) data, task, model composability, (d) experiment tracking and (e) model evaluation - we have to do a lot of code standardisation to get things right! 

The ideal solution would be to achieve all these benefits with less steps. An alternative solution would be to drop some features (and some benefits) if it makes standardisation easier. We welcome ideas and contributions. The project will remain in alpha until the API design has been finalised.

## Distributed Training

Currently **mantra** supports training on a single instance. Ideally we would like to be able to use distributed training methods. This could mean integration with libraries such as [Horovod](https://github.com/uber/horovod), or a custom solution.

## Hyperparameter Optimization

You can do hyperparameter optimisation in an ad hoc way in mantra at the moment, by doing a run with a new hyperparameter value and comparing results in the UI. It would be nice to do this in a principled way. This could involve integration with services such as [Amazon Sagemaker](https://aws.amazon.com/sagemaker/) or [SigOpt](https://sigopt.com/) or a custom solution.

