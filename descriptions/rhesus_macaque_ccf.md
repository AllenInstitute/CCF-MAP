## HMBA Adult Rhesus Macaque Brain Atlas

This three-dimensional brain reference atlas for macaque basal ganglia was created based on the annotation of BG structures on the Mac25Rhesus template, an 
averaged MRI template from 25 rhesus macaque (*M. mulatta*) individual brains resampled to 160 um<sup>3</sup> voxel resolution. Brain regions were annotated using the terms set from the 
Harmonized Ontology of Mammalian Brain Anatomy (HOMBA), a unified cross-species ontology. The atlas also includes selected published subcortical parcellations to aid in 
comparing across parcellation schemes. This atlas enables mapping of samples and integration of multimodal data within and across species. This reference atlas is a 
foundational element for coordinated studies of basal ganglia in the BICAN consortium. 

The atlas also contains a supplementary set of parcellations derived from the AFNI macaque [D99](https://doi.org/10.1016/j.neuroimage.2021.118759) and [Subcortical atlas of the Rhesus Macaque (SARM)](https://doi.org/10.1016/j.neuroimage.2021.117996) atlases. Parcellations from these atlases have been relabeled with HOMBA terminology. 

#### CCF visualization
[![Rhesus macaque visualization](../_static/rhesus_img.png)](https://allen.neuroglass.io/glances/06ae0e38-3fd7-7e7a-8000-f51f45c079b1)

| Data asset                      | S3 location                                                                                                                                            |
|---------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| Mac25 Rhesus template           | https://allen-atlas-assets.s3.us-west-2.amazonaws.com/templates/hmba-adult-rhesusmacaque-mri-template/2025/template_160.nii.gz      |
| Annotation                      | https://allen-atlas-assets.s3.us-west-2.amazonaws.com/annotation-sets/hmba-adult-rhesusmacaque-homba-annotation/2025/annotations_compressed_160.nii.gz                               |

#### API access

This atlas can be programmatically accessed using the [BrainGlobe atlas API](https://brainglobe.info/documentation/brainglobe-atlasapi/index.html)

```
from brainglobe_atlasapi import BrainGlobeAtlas

atlas = BrainGlobeAtlas("hmba-adult-rhesusmacaque-homba-atlas", remote="s3://allen-atlas-assets")
```

#### Related notebooks

- [Getting started](../notebooks/getting_started.ipynb) - Overview of atlases and file organization
- [Working with annotation volume](../notebooks/working_with_annotation_volume.ipynb) - Tutorial on using annotation volumes to query voxels and get region masks