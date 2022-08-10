To run this pipeline, you need access to OMIM (you need both the Download access as well as the API).

Here, I'm assuming that you are in a console at the directory where this repository was cloned, and that you downloaded all OMIM and MeSH files
to a `data` directory.

# 1. Pre-processing OMIM

We start by extracting the OMIM IDs from `mimTitles.txt`.

If you're in a UNIX compatible operating system, this you can simply do:
```bash
cut -f2 mimTitles.txt | grep -v '#' > omim_ids.txt 
```

If you're in windows and don't have access to `cut` and `grep`, you can also run our script (a bit slower but it should run in under a second)
```bash
python MIM2Pubmed/extract_omim_list.py --in data/mimTitles.txt --o data/omim_list.txt
```

# 2. Retrieving all PubMed identifiers related to OMIM IDs

Here you will use the file generated in the previous step. This script requires you to provide a valid apiKey for the OMIM API (we provide a fake non-valid apiKey in this repository). The easiest way to input your key into the script is to change the value of `Key` in the `api_key` file provided, and then run: 

```bash
python MIM2Pubmed/OMIM_query.py data/omim_list.txt data/omim2pubmed MIM2Pubmed/api_key
``` 

This will take a while, as the script will query OMIM 20 items at a time to avoid overloading their API.

# 3. Retrieving all PubMed entries with their MeSH terms

This is a three step process, first, we need to process the file created by the previous step: `omim2pubmed`, and extract all the PubMed IDs that we want to retrieve, for this, we run:

```bash
python MIM2Pubmed/extract_unique_pubmed.py --in data/omim2pubmed --o data/unique_pubmed
```

Now, we need a mapping between MeSH names and identifiers, we build it by running:

```bash
python PubMed2MeSH/mesh_formatter.py --in data/d2022.bin --o data/mesh_map
```

And then, we use the `unique_pubmed` and `mesh_map` file to query PubMed itself and extract the MeSH terms. We run:

```bash
python PubMed2MeSH/PubMed_query.py data/unique_pubmed Yes data/mesh_map data/pubmed2mesh PubMed2MeSH/entrez_config
```

> The `No` and `entrez_config` arguments determine whether we get only the major topics, and configs our connection to the PubMed API (see Supplementary Material). You should [register with NCBI](https://www.ncbi.nlm.nih.gov/books/NBK25497/#chapter2.Usage_Guidelines_and_Requiremen) and configure yout email in the `entrez_config` file.

# 4. Mapping OMIM entries to MeSH

As the last pre-processing step, we need to use the mapping files we calculated to get a mapping file from OMIM to MeSH identifiers, we run:

```bash
python MIM2MeSH/MIM2MESH.py data/omim2pubmed data/pubmed2mesh data/omim2mesh
```

# 5. Calculating similarities

The script that calculates similarities requires us to create two directories, so we can go ahead and run:

```bash
mkdir Cache
mkdir localStore
```

and finally run the calculation script (this might take a while):

```bash
python ComputeSimilarities/compute_combined_similarity.py data/d2022.bin data/omim2mesh Resnik yes all .similarity
```

* The `yes` here refers to whether we want to calculate the ISM (Improved Similarity Metric)
* `all` means that we want to consider the entire MeSH ontology for the calculation, other options are `two` (A and C ontologies) or `five` (A, C, D, E, and G ontologies)
* `.similarity` is an optional extension that will be added to the output file

> Instead of `Resnik` you might want to try another metric, you may choose any of `Resnik`, `Lin`, `Jiang`, `SimUI`, and `SimGIC`

The resulting files will be written in the `localStore` directory we created above.
