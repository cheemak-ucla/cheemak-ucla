# AttentionNET for radial CEST-MRF

**Research in progress** · PyTorch, spatial attention, temporal attention and quantitative mapping

An individual MRI frame can resemble its reference even when the pattern across frames has changed. In MR fingerprinting, that pattern drives the estimates of tissue properties.

## What I’m investigating

Building on [MovieNET](movienet.md), I’m studying how a reconstruction model can use spatial context from neighboring features and temporal context across the measurement schedule. The aim is to preserve both anatomical detail and the signal evolution within each voxel.

## How I evaluate it

I compare training based on image error alone with training that also penalizes differences between reconstructed and reference fingerprints. I examine the resulting images, signal curves and tissue maps separately. This helps distinguish the effect of the training objective from the effect of changing the network architecture.

[Related regional analysis](atlas.md) · [Back to portfolio](../README.md)
