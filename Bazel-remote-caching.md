The remote cache feature in Bazel allows to use pre-built caches from remote locations to accelerate builds. Our current remote cache setup resides in AWS. By default this feature is currently only used in CI. This is because the needed bandwidth can not be assumed in local setups and because of AWS costs.

### How to set up the remote cache for bazel

The following graph illustrates what arguments for the script `bazel/scripts/remote_cache_bazelrc_setup.sh` should be used to set up the remote cache for bazel. The first two arguments are always required.

1. The `CACHE_KEY` argument specifies what cache entries should be considered.
    - Any string is valid.
    - Filled caches are e.g. `bazel-base-image`, `magma-dev-vm`
2. The `REMOTE_DOWNLOAD_OPTIMIZATION` argument ('true'|'false') determines the remote cache download behaviour.
3. The `BAZEL_REMOTE_PASSWORD` can enable write access to the remote cache.


```mermaid
graph TD;
    A[Do you want to use the remote cache?]--Yes-->B;
    A--No-->C[Disk cache is the default.];
    B[Do you have the remote cache password?]--Yes-->D;
    B --No-->H;
    D --Yes--->G[bazel/scripts/remote_cache_bazelrc_setup.sh CACHE_KEY 'false' PASSWORD];
    D[Do you need to use sudo?]--No----> E[bazel/scripts/remote_cache_bazelrc_setup.sh CACHE_KEY 'true' PASSWORD];
    H--Yes-->M[bazel/scripts/remote_cache_bazelrc_setup.sh CACHE_KEY 'false'];
    H[Do you need to use sudo?]--No---> K[bazel/scripts/remote_cache_bazelrc_setup.sh CACHE_KEY 'true'];
    style G fill:#933,stroke:#555,stroke-width:4px
    style E fill:#933,stroke:#555,stroke-width:4px
    style M fill:#933,stroke:#555,stroke-width:4px
    style K fill:#933,stroke:#555,stroke-width:4px
```

### Download optimization in CI
The following graph visualizes the remote download options that should be used depending on the commands that need to be run in CI:

```mermaid
graph TD;
   D --Yes-->G[No remote download optimization.];
    D[Is sudo required?]--No--> E;
    E[Is a 'bazel run' executed?] --Yes--> F[ '--remote_download_toplevel' should be used. ];
    E--No-->I['--remote_download_minimal' should be used.];
```
