# `load_gene_embeddings` and `GeneEmbeddings`

RESONATE needs one fixed vector per gene. A table is a list of gene symbols and an `(n_genes, dim)` matrix. Panel genes
missing from the table share one learnable vector; target genes must have one. See
[Choosing a reference and gene embeddings](../tutorials/choosing.md).

**Source:** `src/resonate/embeddings.py`

## `load_gene_embeddings`

<!-- norun -->
```python
resonate.load_gene_embeddings(source, name=None) -> GeneEmbeddings
```

| `source` | read as |
| --- | --- |
| `GeneEmbeddings` | returned unchanged |
| `(genes, matrix)` tuple | rows of `matrix` named by `genes` |
| `pandas.DataFrame` | index = gene symbols, columns = dimensions |
| `AnnData` | `var_names` × `X` |
| path to `.npz` | arrays `genes` and `embeddings` (and optionally `name`) |
| path to `.csv` / `.tsv` (optionally gzipped) | first column = gene symbol, other columns = dimensions |

`name` labels the table (default: the file stem, or `"custom"`). Raises `FileNotFoundError` for a missing path and
`ValueError` for duplicate symbols, a shape mismatch or non-finite values.

```python
emb = resonate.load_gene_embeddings("data/scgpt_spatial_embeddings_subset.npz")
print(len(emb), emb.dim)        # 2244 512
```

## `GeneEmbeddings`

<!-- norun -->
```python
resonate.GeneEmbeddings(genes, matrix, name="custom")
```

| member | description |
| --- | --- |
| `genes`, `matrix`, `name` | symbols, `float32` matrix, label |
| `dim`, `len(emb)` | embedding dimension, number of genes |
| `has(gene)` | whether the table has a vector for `gene` |
| `lookup(genes)` | the rows of `genes` (all must be present) |
| `panel(genes)` | `(V, oov)`: rows for `genes` and a mask of genes without a vector (filled with the mean row) |
| `save(path)` | compressed `.npz` with `genes`, `embeddings`, `name` |
| `GeneEmbeddings.load(path)` | same as `load_gene_embeddings(path)` |

## `extract_scgpt_spatial`

<!-- norun -->
```python
resonate.extract_scgpt_spatial(checkpoint_dir, out_path=None, genes=None) -> GeneEmbeddings
```

Reads the token-embedding table (`encoder.embedding.weight`) of an scGPT-spatial checkpoint folder (`best_model.pt` and
`vocab.json`), drops special tokens, optionally restricts it to `genes`, and saves it to `out_path` when given. Needs
only PyTorch. The checkpoint is a third-party release: scGPT-spatial V1 on figshare
([doi:10.6084/m9.figshare.28356068](https://doi.org/10.6084/m9.figshare.28356068), CC BY 4.0). The demo file
`scgpt_spatial_embeddings_subset.npz` holds exactly the rows this function returns for its 2,244 genes.

## `extract_geneformer`

<!-- norun -->
```python
resonate.extract_geneformer(checkpoint_dir, token_dictionary, gene_ids, out_path=None) -> GeneEmbeddings
```

Reads the input gene embeddings of a Geneformer checkpoint of any size. Needs only PyTorch and NumPy.

| argument | meaning |
| --- | --- |
| `checkpoint_dir` | folder with `model.safetensors`, for example `Geneformer-V2-104M` |
| `token_dictionary` | the dictionary the checkpoint was trained with: `token_dictionary_gc104M.pkl` for the V2 models, `token_dictionary_gc30M.pkl` for V1 |
| `gene_ids` | gene symbol to Ensembl ID: a dictionary or `pandas.Series` (such as `reference.var["ensembl"]`), or the path of Geneformer's `gene_name_id_dict` file |
| `out_path` | also save the table (`.npz`) |

Genes that Geneformer does not know are left out of the table. The checkpoints and dictionaries are in the
[Geneformer repository](https://huggingface.co/ctheodoris/Geneformer).

## `reference_pca_embeddings`

<!-- norun -->
```python
resonate.reference_pca_embeddings(reference, n_components=128, *, layer=None, like=None, seed=0,
                                  out_path=None) -> GeneEmbeddings
```

Gene embeddings from the reference itself, without a foundation model: the principal-component loadings of its genes
times the singular values, after normalisation to 10,000 counts per cell and `log1p`. Works for any species. Only the
cells that reference pre-training trains on are used.

| argument | meaning |
| --- | --- |
| `reference` | the reference `AnnData` given to `prepare`; raw counts in `X`, or in `layers[layer]` |
| `n_components` | embedding dimension |
| `like` | rescale the table to the root-mean-square entry of this table (default: that of scGPT-spatial) |
| `out_path` | also save the table (`.npz`) |

Genes without a count in those cells are left out of the table.

## `random_embeddings`

<!-- norun -->
```python
resonate.random_embeddings(genes, dim=None, *, like=None, seed=0, out_path=None) -> GeneEmbeddings
```

Random vectors at the scale of `like` (default: scGPT-spatial). Use it as a baseline to see how much an embedding
contributes; `dim` defaults to the dimension of `like`, or 512.

## `download_embeddings`

<!-- norun -->
```python
resonate.download_embeddings(name="scgpt_spatial_human", dest=None) -> pathlib.Path
```

Downloads a registered table into `dest` (default `~/.cache/resonate`), checks its checksum and returns the path.

!!! warning "Not available yet"
    The full scGPT-spatial table has not been deposited yet, so the registered address is a placeholder and the
    function raises `RuntimeError` with a pointer to `extract_scgpt_spatial`. The same holds for
    `resonate download-embeddings`.
