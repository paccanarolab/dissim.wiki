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

> The `Yes` and `entrez_config` arguments determine whether we get only the major topics, and configs our connection to the PubMed API (see Supplementary Material)

# 4. Calculating similarities


