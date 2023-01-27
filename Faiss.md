* https://github.com/facebookresearch/faiss
* https://github.com/facebookresearch/DPR/blob/main/dpr/indexer/faiss_indexers.py

## Test

Test with dbpedia_en_fr_15k_procrustes (30,000 embeddings, 300 dimensions, in text file 189,7 MB):

```
faiss_dense       36,0 MB  DenseFlatIndex
faiss_dense_appr  67,3 MB  DenseHNSWFlatIndex
```