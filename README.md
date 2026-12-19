# Ready Tensor Archive

Archive of three Ready Tensor publications by Sergio Solorzano (one co-authored with Maurizio Raffone), saved on 19 December 2026. Ready Tensor has announced that the platform goes offline on 30 December 2026 and that its data will be deleted on 31 January 2027 ([shutdown notice](https://www.readytensor.ai/shutdown/)).

## Publications

1. **[Entity Resolution: Learned Representations of Tabular Data with a Classic Neural Network](entity-resolution-learned-representations/README.md)**  
   Sergio Solorzano · May 16, 2025 · [HTML](entity-resolution-learned-representations/index.html) · [PDF](entity-resolution-learned-representations/publication.pdf) · [original Markdown](entity-resolution-learned-representations/original.md)  
   Original: <https://app.readytensor.ai/publications/entity-resolution-learned-representations-of-tabular-data-with-classic-neural-networks-MtUrsAPP6Mdt>  
   Preprint (Zenodo): [10.5281/zenodo.15611742](https://doi.org/10.5281/zenodo.15611742)

2. **[Entity Resolution: Meta-Blocking and KLSH](entity-resolution-meta-blocking-and-klsh/README.md)**  
   Sergio Solorzano · May 13, 2025 · [HTML](entity-resolution-meta-blocking-and-klsh/index.html) · [PDF](entity-resolution-meta-blocking-and-klsh/publication.pdf) · [original Markdown](entity-resolution-meta-blocking-and-klsh/original.md)  
   Original: <https://app.readytensor.ai/publications/entity-resolution-meta-blocking-and-klsh-3hz55CPSvHPs>  
   Preprint (Zenodo): [10.5281/zenodo.15685013](https://doi.org/10.5281/zenodo.15685013) · Dataset (Zenodo): [10.5281/zenodo.15704974](https://doi.org/10.5281/zenodo.15704974)

3. **[We Ask AI To Generate Images From A Podcasts' Audio](ai-images-from-podcast-audio/README.md)**  
   Sergio Solorzano, Maurizio Raffone · Dec 30, 2024 · [HTML](ai-images-from-podcast-audio/index.html) · [PDF](ai-images-from-podcast-audio/publication.pdf) · [original Markdown](ai-images-from-podcast-audio/original.md)  
   Original: <https://app.readytensor.ai/publications/we-ask-ai-to-generate-images-from-a-podcasts-audio-KXvlYJgFryRJ>

## Using the archive

- **Offline:** extract the ZIP and double-click `index.html` in the `Ready-Tensor-Archive` folder. Pages, images, equations and fonts load from local files, with no server or internet connection.
- **On GitHub:** each publication folder has a `README.md` that GitHub renders with the local images.
- **On GitHub Pages:** upload the contents of this folder to a repository, then choose Settings → Pages → Deploy from a branch → `main` → `/ (root)`. No build step or workflow is needed; the empty `.nojekyll` file tells GitHub Pages to publish the files as they are.
- **Uploading in the browser:** GitHub accepts up to 100 files per browser upload and 25 MiB per file ([GitHub Docs](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository)). This archive has 124 files, so upload it in two batches, for example the `entity-resolution-learned-representations` folder first and everything else second. Every file is under 25 MiB. Some file managers hide names that start with a dot, so check that `.nojekyll` was uploaded.

## Folder layout

```text
Ready-Tensor-Archive/
├── index.html            archive home page (links to the three HTML editions)
├── README.md             this file
├── ARCHIVE-REPORT.md     what was saved, what is missing, known differences
├── inventory.csv         image references → local files, sizes, checksums
├── inventory.json        same data as JSON
├── SHA256SUMS.txt        checksums for every file
├── .nojekyll             tells GitHub Pages to skip Jekyll
├── assets/               shared stylesheet (fonts embedded) and font licences
├── entity-resolution-learned-representations/
├── entity-resolution-meta-blocking-and-klsh/
├── ai-images-from-podcast-audio/
│   ├── index.html        HTML edition
│   ├── README.md         GitHub edition
│   ├── original.md       Markdown exported unchanged from the Ready Tensor editor
│   ├── publication.pdf   live page printed to PDF from the browser
│   └── images/           figures referenced by the article, with their original filenames
```

None of the three publication pages lists downloadable files or attachments, so there are no `files/` folders. The `images/` folders hold the figures the articles show. Files uploaded in the Ready Tensor editor but not used by any article are listed in ARCHIVE-REPORT.md and are not included.

## Licences and copyright

This archive does not add a licence of its own. Each publication keeps the statements recorded from Ready Tensor and from the article text:

- **Entity Resolution: Learned Representations of Tabular Data with a Classic Neural Network**: the Ready Tensor page shows the licence label “MIT License”. The article text states: “© 2025 Sergio Solorzano Gimenez. This work is licensed under Creative Commons Attribution 4.0 International License (CC BY 4.0).” The two statements differ and are both recorded here without being reconciled.
- **Entity Resolution: Meta-Blocking and KLSH**: the Ready Tensor page shows the licence label “MIT License”. The article text states: “© 2025 Sergio Solorzano Gimenez. This work is licensed under Creative Commons Attribution 4.0 International License (CC BY 4.0).” The two statements differ and are both recorded here without being reconciled.
- **We Ask AI To Generate Images From A Podcasts' Audio**: the Ready Tensor page shows the licence label “MIT License”. The article text has no copyright or licence statement.

The bundled fonts (Roboto Flex, Roboto Condensed) are under the SIL Open Font License 1.1; see `assets/fonts/`.

## Not included

- Ready Tensor navigation, account interface, comments, avatars, reading statistics widgets and branding.
- Embedded YouTube videos: each one is replaced by a labelled external link in the same position.
- Content behind external links (GitHub repositories, Google Drive resources, Zenodo records, papers and other websites).
- Files uploaded to the Ready Tensor editor that the articles do not reference (listed in ARCHIVE-REPORT.md).

See [ARCHIVE-REPORT.md](ARCHIVE-REPORT.md) for the full per-publication record.
