Action that builds an attestation manifest for inclusion as a DLL mod in the Sea Power workshop. An example of using the action is

```
name: Release mod
 
on:
  push:
    tags: ["v*"]
 
permissions:
  contents: write      # for the release upload below
  id-token: write      # required by attest-mod (Sigstore certificate)
  attestations: write  # required by attest-mod (store attestation on GitHub)
 
jobs:
  build-and-attest:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4
        with:
          persist-credentials: false
 
      # --- mod compilation goes here - this is just a trivial example -------
      - run: mkdir my-mod
      - run: touch my-mod/README.md
      # ----------------------------------------------------------------------
 
      # Provenance embed. my-mod/ is the Workshop item content folder.
      - name: Attest mod folder
        id: attest
        uses: KrautApps/sp-mod-attestation@v1.2.0
        with:
          path: my-mod
 
      - name: Attach to GitHub Release
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          zip -r -X "my-mod-${GITHUB_REF_NAME}.zip" my-mod   # extracts to my-mod/...
          if ! gh release view "$GITHUB_REF_NAME" >/dev/null 2>&1; then
            gh release create "$GITHUB_REF_NAME" --generate-notes
          fi
          gh release upload "$GITHUB_REF_NAME" --clobber "my-mod-${GITHUB_REF_NAME}.zip"
```

This example builds a trivial mod called `my-mod` containing a single empty file `README.md`. It then invokes the attest action on the `my-mod` path (which generates the attestation certificate and a manifest of the files and their hashes in th emod) and then attaches it to the Github release.
It's currently set up to run on pushes that are tagged with a version of the form `v*` so it'll automatically attest versioned releases. To use it, add the example to your `.github/workflows/release.yaml` [tag a release](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository),
and then it will embed a file containing the entire release. For an end-to-end trivial example, see [this repository](https://github.com/BenChung/sp-mod-example).
