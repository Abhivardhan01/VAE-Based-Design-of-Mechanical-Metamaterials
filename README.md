# VAE-Based Design of Re-entrant Honeycomb Metamaterials

## Overview
This project develops a data-driven framework for generating novel **2D re-entrant honeycomb metamaterial** unit cells using a **Variational Autoencoder (VAE)**.

An analytical model is first used to generate a parametric dataset by varying unit-cell geometry and predicting the corresponding effective mechanical properties. The generated dataset is then used to train a VAE for learning latent geometric representations and generating new designs.

## Methodology
- Developed an analytical model for predicting effective mechanical properties.
- Generated a parametric dataset by varying unit-cell geometry.
- Trained a **Variational Autoencoder (VAE)** on the generated geometries.
- Generated novel unit-cell configurations from the learned latent space.
- Validated generated designs using the analytical model.
- Studied the relationship between unit-cell geometry and mechanical properties.

## Key Components
**Geometry → Analytical Model → Dataset → VAE → New Geometries → Validation**

## Technologies
- Python
- NumPy
- Pandas
- Matplotlib
- PyTorch / TensorFlow
- Variational Autoencoder (VAE)

## Objective
To explore generative machine learning for the **inverse design of mechanical metamaterials** and investigate how geometric parameters influence their effective mechanical properties.
