---
title: "Part 01 — An Introduction to Artificial Neural Networks"
description: "An introduction to artificial neural networks and the foundations of building one from scratch using Python."
date: "2026-12-20T00:00:00+05:30"
draft: false
heroImage: "../../assets/figure/ann.jpeg"
showHeroImage: true
tags:
  - Python
  - Machine Learning
  - Artificial Neural Networks
categories:
  - Machine Learning
series:
  - Artificial Neural Networks from Scratch
comments: false
sidebar:
  enable: true
  toc: true
  relatedPosts: true
---

# An Introduction to Artificial Neural Networks

Artificial Neural Networks (ANNs) are a class of machine learning models designed to learn patterns and relationships from data. They are used in a variety of tasks, including classification, regression, image recognition, and natural language processing.

Although neural networks can become complex, their basic building blocks are relatively simple mathematical units called *artificial neurons*. Understanding how these neurons work is a useful starting point for understanding the entire network.

I've been interested in understanding how machine learning models work internally, beyond simply using existing libraries to build them. With this in mind, I decided to study the mathematical foundations of artificial neural networks and implement one from scratch using Python.

## What Is an Artificial Neural Network?

An artificial neural network is a computational model inspired, in a simplified way, by the structure of biological neural networks. It consists of interconnected artificial neurons arranged into layers. These neurons process information and pass their outputs to other neurons.

A neural network learns from examples rather than relying entirely on explicitly written rules. During training, it adjusts internal parameters to improve its predictions on the given data.

For example, consider a classification problem where a model needs to distinguish between two categories based on a set of input measurements. A neural network can learn relationships between those measurements and the corresponding categories by processing training examples.

The important idea is that the network does not simply store the examples. It adjusts its parameters to capture patterns that can be used when making predictions on new inputs.

## The Artificial Neuron

The artificial neuron is the basic computational unit of a neural network. It receives one or more inputs, processes them, and produces an output.

Each input is associated with a **weight**, which determines how strongly that input contributes to the neuron's computation. A **bias** is also included to adjust the result. The neuron then applies a mathematical function to produce its output.

At a high level, the process involves three elements:

- Inputs received by the neuron.
- Weights and a bias used to process those inputs.
- A function that determines the neuron's output.

These components work together to produce a result that can either be used as the final prediction or passed to another neuron.

The mathematical operation behind an artificial neuron is straightforward, but understanding how its parameters influence the output is essential. We will examine this in detail in the next part.

## From Neurons to Networks

A single artificial neuron performs a relatively simple computation. However, multiple neurons can be connected to form a network capable of learning more complex relationships.

Neural networks are generally organized into layers. An **input layer** receives the data, one or more **hidden layers** process the information, and an **output layer** produces the final result.

The output of one layer becomes the input to the next. By connecting multiple neurons in this way, a network can progressively transform the input data before producing its prediction.

The number of layers, the number of neurons in each layer, and the way they are connected determine the network's architecture.

## What We Will Build

The objective of this series is to understand these components individually and gradually combine them into a working neural network.

We will begin with the mathematical operation of a single artificial neuron, followed by activation functions and the use of vectors to represent multiple inputs. From there, we will build layers of neurons and connect them to form a multilayer network.

Once the basic architecture is in place, we will study how a network measures prediction errors and learns from them. This will involve loss functions, derivatives, gradient descent, and backpropagation.

The implementation will be developed using Python, with NumPy considered as a numerical and linear algebra helper where useful. The core neural network operations will be implemented ourselves rather than delegated to deep-learning frameworks such as TensorFlow or PyTorch.

The accompanying [GitHub repository](https://github.com/noufanelachola/neural_networks) will contain the implementation and experiments as the project progresses.

This series will follow the development of the network from a single artificial neuron to a model that can be trained on a small dataset. The focus will be on understanding the mathematics behind each component and how those mathematical operations translate into Python code.
