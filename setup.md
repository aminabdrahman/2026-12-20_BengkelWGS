```
"${SHELL}" <(curl -L micro.mamba.pm)
```
```
# Use `conda` as an alias for micromamba

conda() { micromamba "$@"; }
mamba() { micromamba "$@"; }
export -f conda mamba micromamba 2>/dev/null || true

conda activate base
```

```
nano .condarc
```

```
channels:
  - conda-forge
  - bioconda
channel_priority: strict
```

```
conda config --set ssl_verify false
```