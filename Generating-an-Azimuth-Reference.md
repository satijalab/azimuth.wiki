# AzimuthReference

The Azimuth package provides the function `AzimuthReference` to generate an Azimuth compatible reference (meeting the specifications above) from an existing Seurat object. An example of its usage is below:

```R
ref <- AzimuthReference(
  object = ref,
  refUMAP = "umap",
  refDR = "pca",
  metadata = c("class_label", "cluster_label", "subclass_label", "cross_species_cluster_label"),
  dims = 1:50,
  k.param = 31
)
```

For more example, please see the [azimuth-references](https://github.com/satijalab/azimuth-references) repository. 

# Validating an Azimuth Reference 

The Azimuth package also provides a validation function called ValidateAzimuthReference to check that a given Seurat object meets the specifications outlined above. 