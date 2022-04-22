* new dev branch
  * `git checkout -b es8`

### ES v8 installation

* for setup see: https://github.com/dice-group/embeddings.cc/issues/39
* local instance: https://localhost:9208/

### Python packages for ES v8

* updated requirements.txt
* new conda environment (see below)
  * `conda create --name embeddings8`
  * `conda activate embeddings8`
* packages update
  * `conda install -c conda-forge --file requirements.txt`

### Start webservice public

* `./scripts/run-webservice-public-local.sh`
* http://127.0.0.1:1337/