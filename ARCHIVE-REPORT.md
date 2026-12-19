# Archive report

Ready Tensor Archive, saved on 19 December 2026. This report records what was saved for each publication, how it was checked, and what is missing or different from the live pages. Ready Tensor has announced that the platform goes offline on 30 December 2026 and that its data will be deleted on 31 January 2027 ([shutdown notice](https://www.readytensor.ai/shutdown/)).

All content was read from a signed-in Ready Tensor browser session without changing anything. No text was edited, nothing was saved, unpublished or archived, and no settings were changed. Nothing was uploaded, committed, pushed or deployed.

## Summary

| | 1. Learned Representations | 2. Meta-Blocking and KLSH | 3. AI Images from Podcast Audio |
|---|---|---|---|
| Folder | `entity-resolution-learned-representations/` | `entity-resolution-meta-blocking-and-klsh/` | `ai-images-from-podcast-audio/` |
| Full original Markdown (`original.md`) | Saved, 40,952 bytes, identical to Ready Tensor's stored Markdown | Saved, 38,834 bytes, identical to Ready Tensor's stored Markdown | Saved, 13,115 bytes, identical to Ready Tensor's stored Markdown |
| `README.md` (GitHub edition, full article) | Saved | Saved | Saved |
| `index.html` (offline HTML edition, full article) | Saved | Saved | Saved |
| `publication.pdf` (Chrome: Print → Save as PDF) | Saved, 58 pages, 8.9 MiB | Saved, 35 pages, 6.5 MiB | Saved, 18 pages, 11.0 MiB |
| Image references in the Markdown | 81 | 14 | 8 |
| Matched to images on the rendered page | 81 of 81 | 14 of 14 | 8 of 8 |
| Unique image files saved | 80 | 13 | 8 |
| Cover image (first image, also the page's social-preview image) | `embed_dim_reduced_umap_epoch_0032.png` | `graph_tree.png` | `Compare-Podcast-scaled.webp` |
| Figures shown on the page but not in the Markdown | None | None | None |
| Missing or ambiguous images | None | None | None |
| Attachments in a Files section | None listed on the page | None listed on the page | None listed on the page |
| Code and dataset resources (external links) | 4 | 1 | 5 |
| Embedded videos (external, need internet) | None (4 Vimeo links in the text) | 1 YouTube | 4 YouTube |
| Filename conflicts | None | None | None |
| Derivative files created | None | None | None |
| Editor uploads not used by the article (not saved) | 46 of 125 | 7 of 19 | 1 of 9 |

## How each file was made

- **original.md**: saved as UTF-8 from the publication's raw Markdown in the Ready Tensor editor (Documentation tab, Preview off), without changes. On 19 December 2026 each file was compared with the Markdown text that Ready Tensor serves inside the live publication page. The SHA-256 hashes are identical, so the files match Ready Tensor's stored Markdown byte for byte. The `<!-- RT_DIVIDER -->` comments are Ready Tensor's own section markers in that Markdown. Image references stay as bare file names, as Ready Tensor stores them, and links between the publications still point to Ready Tensor. Both are left unchanged on purpose; use README.md or index.html for reading.
- **README.md**: generated from original.md for GitHub. The only changes are local image links, links to the other archived publication, labelled links in place of YouTube embeds, GitHub's inline maths syntax and backslash line breaks (each listed with counts in the README's Archive notes). A metadata table at the top and the Archive notes at the end are marked as archive additions.
- **index.html**: pre-rendered from original.md into static HTML when the archive was built. There are no scripts and nothing is fetched at runtime. A shared stylesheet, `assets/archive.css`, embeds the fonts (Roboto Flex and Roboto Condensed, SIL Open Font License 1.1) and the styles for the equations, which are rendered to SVG at build time. Code highlighting is also done at build time. All paths are relative to the document.
- **publication.pdf**: the live page was fully loaded (scrolled to the end and all images loaded), then printed with Chrome's Print → Save as PDF on A4 landscape at 85% scale. The PDF metadata records Chrome 156 (Skia/PDF).
- **images/**: the original files served by Ready Tensor, saved under their original file names with no conversion, resizing or re-encoding. Each file was checked for a valid format signature and for the same pixel size that Ready Tensor displays. `inventory.csv` and `inventory.json` map every image reference, in reading order, to its local file with bytes, SHA-256, pixel size, alt text, section and the Ready Tensor file path (recorded as provenance; it stops working when Ready Tensor shuts down).
- **Editor uploads**: the editor's Files step (“Add supplementary materials”) was read without changing anything. It lists every file uploaded for the publication, including the article images. Uploads that no article uses are listed below for each publication but were not downloaded, because they are not shown on the publication pages.

## Entity Resolution: Learned Representations of Tabular Data with a Classic Neural Network

Folder `entity-resolution-learned-representations/`.

### Record

As displayed on Ready Tensor on 19 December 2026.

| Field | Value |
|---|---|
| Title | Entity Resolution: Learned Representations of Tabular Data with a Classic Neural Network |
| Authors | Sergio Solorzano |
| Date | May 16, 2025 (page timestamp 2025-05-16T06:26:13Z) |
| Reads | 29 |
| Tags | `artificial_intelligence` · `deduplication` · `deep_learning` · `entity_resolution` · `neural_network` |
| Original URL | <https://app.readytensor.ai/publications/entity-resolution-learned-representations-of-tabular-data-with-classic-neural-networks-MtUrsAPP6Mdt> |
| Licence label (Ready Tensor page header) | MIT License |
| Licence statement in the article | “© 2025 Sergio Solorzano Gimenez. This work is licensed under Creative Commons Attribution 4.0 International License (CC BY 4.0).” (original.md line 493) |
| Citation in the article | “This is a preprint version. Cite as: Solorzano Gimenez, S. (2025). Entity Resolution: Learned Representations of Tabular Data with a Classic Neural Network. [Preprint]. ReadyTensor. The content has not undergone peer review and is subject to change. Zenodo 10.5281/zenodo.15611742” (original.md line 495) |
| DOI: Preprint (Zenodo) | [10.5281/zenodo.15611742](https://doi.org/10.5281/zenodo.15611742): concept DOI given in the article; the article links it to the version record https://zenodo.org/records/15611743 (10.5281/zenodo.15611743). Zenodo lists the licence as CC BY 4.0. |
| Code repository (GitHub) | <https://github.com/sergiosolorzano/entity_resolution/tree/main/siameselike_encoder> |

The Ready Tensor licence label (MIT License) and the licence statement in the article (CC BY 4.0) differ. Both are recorded with their sources. The archive does not reconcile them and adds no licence of its own.

### Files saved

| File | Size | Notes |
|---|---|---|
| `original.md` | 40,952 bytes | SHA-256 `039aecddca112f6da0948c5f0d0fd1c37bb39164fc9fb85b90fd6aec820380e9`, identical to Ready Tensor's stored Markdown; 19 `<!-- RT_DIVIDER -->` section markers |
| `README.md` | 43,493 bytes | Full article for GitHub with local images |
| `index.html` | 120,623 bytes | Full article, static HTML, 39 headings |
| `publication.pdf` | 9,351,350 bytes (8.9 MiB) | 58 pages, A4 landscape, printed from the live page |
| `images/` | 25,351,845 bytes (24.2 MiB) | 80 files |

- Code: 15 code blocks, all `python`, highlighted with the One Dark colours that Ready Tensor uses.
- Equations: 1 display equation (original.md line 140), rendered to SVG when the archive was built.

### Images

- 81 image references in the Markdown, all matched to the images on the rendered page in the same order. 80 unique files saved. The cover is the first image, `embed_dim_reduced_umap_epoch_0032.png`, which the page also uses as its social-preview image. No figures appear on the page without a Markdown reference, and no image is missing or ambiguous.
- `test_dataset_reconstruction_error_tripletloss_tailsuppressed_shuffle_1.png` is used 2 times (line 360, H3 “Network Tested with Triplet Margin Loss criterion and Enhanced Test Dataset”; line 428, H3 “Hierarchical Clustering Results using the Enhanced Test Dataset”). Each position shows the same local file.
- The DeepWiki badge (line 19) is an external image from img.shields.io, not a Ready Tensor file. It was saved locally so that it works offline, as `DeepWiki-sergiosolorzano_entity__resolution-blue.svg`. The name in its URL, `DeepWiki-sergiosolorzano%2Fentity__resolution-blue.svg`, decodes to a name containing “/”, which cannot be a file name, so “/” became “_”. This is the only file not saved under its exact original name; the mapping is in the inventory.
- Alt text: in 3 places the Markdown alt text names a different file from the image it shows. Ready Tensor's rendered alt attribute uses the file name instead; the archive keeps the alt text from the Markdown. Ready Tensor and the archive show the same image in each place:
  - line 217: alt `distance_distrib_Train_e_100_contrastive_0.png`, image `distance_distrib_Train_e_200_contrastive_0.png`
  - line 343: alt `distance_matrix_heatmapdistance_matrix_heatmap_tripletloss_shuffle_0.png`, image `distance_matrix_heatmap_tripletloss_shuffle_0.png`
  - line 388: alt `distance_distrib_Train_e_100_tailsuppressed_shuffle_0.png`, image `distance_distrib_Train_e_200_tailsuppressed_shuffle_0.png`
- 4 animated GIFs (5.7 MiB, 2.8 MiB, 5.2 MiB, 4.3 MiB) animate in the HTML and README but appear as still frames in the PDF.

### Attachments, resources and links

- Attachments: the publication page has no Files section and lists no downloadable files, so there is no `files/` folder.
- Resources listed beside the article on Ready Tensor, all external links (not downloadable Ready Tensor files). Their content is not stored here:
  - Code: [Model trained with Contrastive Loss Margin Criterion](https://drive.google.com/file/d/1LR7428EcQuVHw04b8MaTrZwj1G8iHabJ/view?usp=sharing)
  - Code: [Model trained with Triplet Loss Margin Criterion](https://drive.google.com/file/d/1ju7FQ6Vi8B9yyxMc0ZGiSFYGohXKkhhB/view?usp=sharing)
  - Code: [Model trained with Triplet Margin Loss criterion Criterion and Hard-negative mining](https://drive.google.com/file/d/1QJVgmT1xWAdWKDAa66OBYAqaMWq2X5fm/view?usp=sharing)
  - Datasets: [train_eval_test_datasets](https://drive.google.com/drive/folders/1DPOzgqo5A86pMh3QpcatOxESyAVEfN6h?usp=sharing)
- Links to Vimeo videos in the text (original.md lines 221, 287, 323, 392) stay external links, as on Ready Tensor.
- The link to the other Ready Tensor publication (original.md line 4) opens the archived HTML page in index.html and the archived README in README.md. It still points to Ready Tensor in original.md.
- Links that still depend on Ready Tensor: in README.md and index.html, only the provenance link to the original page. In publication.pdf, the printed site links (navigation, Edit publication, suggested publications, author profiles) point to Ready Tensor and will stop working after the shutdown.

### Editor uploads not used by the article

The editor's Files step lists 125 uploads for this publication. 79 are images used in the article and are saved in `images/`. The other 46 are not referenced by the article or shown on the publication page, so they were not downloaded. They stay on Ready Tensor until its data is deleted on 31 January 2027.

<details><summary>46 unused uploads</summary>

- `layer-summ.png`
- `distance_distrib_Train_e_150_contrastive_0.png`
- `distance_distrib_Eval_e_150_contrastive_0.png`
- `distance_distrib_Train_e_300_contrastive_1.png`
- `distance_distrib_Eval_e_300_contrastive_1.png`
- `l2_distance_similarity_constrastive_1.png`
- `quick_arch.png`
- `distance_distrib_Train_e_200_contrastive_1.png`
- `distance_distrib_Eval_e_200_contrastive_1.png`
- `test_hierarchical_results_contrastive_1.png`
- `distance_distrib_Train_e_0_tripletloss_0.png`
- `distance_distrib_Train_e_50_tripletloss_0.png`
- `distance_distrib_Train_e_100_tripletloss_0.png`
- `distance_distrib_Train_e_200_tripletloss_0.png`
- `distance_distrib_Eval_e_0_tripletloss_0.png`
- `distance_distrib_Eval_e_50_tripletloss_0.png`
- `distance_distrib_Eval_e_100_tripletloss_0.png`
- `distance_distrib_Eval_e_200_tripletloss_0.png`
- `train_loss_hist_tripletloss_0.png`
- `runtime_metrics_bar_tripletloss_0.png`
- `tne_auroc_tripletloss_0.png`
- `tne_cm_tripletloss_0.png`
- `test_dataset_regression_tripletloss_.0.png`
- `test_dataset_correl_matrix.png`
- `Embeddings umap evolution Contrastive Loss_0-high.gif`
- `Embeddings_Umap_Evolution_TripletMarginLoss_0_short.gif`
- `distance_distrib_Eval_e_0_tailsuppressed_0.png`
- `distance_distrib_Eval_e_50_tailsuppressed_0.png`
- `distance_distrib_Eval_e_200_tailsuppressed_0.png`
- `distance_distrib_Eval_e_100_tailsuppressed_0.png`
- `distance_distrib_Train_e_0_tailsuppressed_0.png`
- `distance_distrib_Train_e_50_tailsuppressed_0.png`
- `distance_distrib_Train_e_100_tailsuppressed_0.png`
- `distance_distrib_Train_e_200_tailsuppressed_0.png`
- `runtime_metrics_bar_tailsuppressed_0.png`
- `tne_auroc_tailsuppressed_0.png`
- `tne_cm.png`
- `train_loss_hist_tailsuppressed_0.png`
- `tne_cm_tailsuppressed_0.png`
- `test_dataset_regression_tailsuppressed_0.png`
- `distance_matrix_heatmap_tailsuppressed_0.png`
- `distance_matrix_heatmap_tripletloss_0.png`
- `surviving_tail_suppressed_triplet.png`
- `embeddings_umap_evolution_tailsuppressed_0.gif`
- `embeddings_umap_evolution_tripletloss_shuffle_0.gif`
- `thumbnail_publication.png`

</details>

### Differences from the live page

In addition to the differences shared by all three publications (next section):

- One link label (original.md line 480, “Adaptive Real-Time Multi-Loss Function Optimization Using Dynamic Memory Fusion Framework: A Case Study on Breast Cancer Segmentation”) is cut short with an ellipsis on Ready Tensor but wraps onto a second line in the archive, so that block is 16 px taller.
- Ready Tensor gives both “Hierarchical Clustering Results” headings (H3) the id `hierarchical_clustering_results`. The archive gives the second one (original.md line 403) the id `hierarchical_clustering_results-2`, so its table-of-contents entry goes to the right heading.
- 3 images keep the Markdown alt text (see Images).

## Entity Resolution: Meta-Blocking and KLSH

Folder `entity-resolution-meta-blocking-and-klsh/`.

### Record

As displayed on Ready Tensor on 19 December 2026.

| Field | Value |
|---|---|
| Title | Entity Resolution: Meta-Blocking and KLSH |
| Authors | Sergio Solorzano |
| Date | May 13, 2025 (page timestamp 2025-05-13T17:22:14Z) |
| Reads | 49 |
| Tags | `deduplication` · `entity_resolution` · `klsh` · `kmeans` · `machine_learning` |
| Original URL | <https://app.readytensor.ai/publications/entity-resolution-meta-blocking-and-klsh-3hz55CPSvHPs> |
| Licence label (Ready Tensor page header) | MIT License |
| Licence statement in the article | “© 2025 Sergio Solorzano Gimenez. This work is licensed under Creative Commons Attribution 4.0 International License (CC BY 4.0).” (original.md line 530) |
| Citation in the article | “This is a preprint version. Cite as: Solorzano Gimenez, S. (2025). Entity Resolution: Meta-Blocking and KLSH. [Preprint]. ReadyTensor. The content has not undergone peer review and is subject to change. DOI: 10.5281/zenodo.15685013” (original.md line 532) |
| DOI: Preprint (Zenodo) | [10.5281/zenodo.15685013](https://doi.org/10.5281/zenodo.15685013): version DOI given in the article (record https://zenodo.org/records/15685013; concept DOI 10.5281/zenodo.15685012). Zenodo lists the licence as CC BY 4.0. |
| DOI: Dataset (Zenodo) | [10.5281/zenodo.15704974](https://doi.org/10.5281/zenodo.15704974): dataset DOI given in the article (record https://zenodo.org/records/15704975: piano_dataset.csv, piano_dataset_readme.txt). Zenodo lists the licence as CC BY 4.0. |
| Code repository (GitHub) | <https://github.com/sergiosolorzano/entity_resolution/tree/main/block_klsh> |

The Ready Tensor licence label (MIT License) and the licence statement in the article (CC BY 4.0) differ. Both are recorded with their sources. The archive does not reconcile them and adds no licence of its own.

### Files saved

| File | Size | Notes |
|---|---|---|
| `original.md` | 38,834 bytes | SHA-256 `7e1b49c324ee87dacbd650e4bed90960289e1587e04515321035bf77112e3be5`, identical to Ready Tensor's stored Markdown; 15 `<!-- RT_DIVIDER -->` section markers |
| `README.md` | 40,956 bytes | Full article for GitHub with local images |
| `index.html` | 147,833 bytes | Full article, static HTML, 20 headings |
| `publication.pdf` | 6,786,847 bytes (6.5 MiB) | 35 pages, A4 landscape, printed from the live page |
| `images/` | 3,092,081 bytes (2.9 MiB) | 13 files |

- Code: 16 code blocks: 10 `python` and 5 `json`, highlighted with One Dark as on Ready Tensor, and 1 block without a language label (original.md line 167), shown as plain text as on Ready Tensor.
- Equations: 3 inline equations written as `$$^2$$` (original.md lines 19, 204 and 465), rendered to SVG when the archive was built.

### Images

- 14 image references in the Markdown, all matched to the images on the rendered page in the same order. 13 unique files saved. The cover is the first image, `graph_tree.png`, which the page also uses as its social-preview image. No figures appear on the page without a Markdown reference, and no image is missing or ambiguous.
- `graph_tree.png` is used 2 times (line 1, (before first heading); line 180, H4 “Block Generation”). Each position shows the same local file.
- The DeepWiki badge (line 39) is an external image from img.shields.io, not a Ready Tensor file. It was saved locally so that it works offline, as `DeepWiki-sergiosolorzano_entity__resolution-blue.svg`. The name in its URL, `DeepWiki-sergiosolorzano%2Fentity__resolution-blue.svg`, decodes to a name containing “/”, which cannot be a file name, so “/” became “_”. This is the only file not saved under its exact original name; the mapping is in the inventory.

### Attachments, resources and links

- Attachments: the publication page has no Files section and lists no downloadable files, so there is no `files/` folder.
- Resources listed beside the article on Ready Tensor, all external links (not downloadable Ready Tensor files). Their content is not stored here:
  - Datasets: [training_piano_models_dataset](https://drive.google.com/file/d/1uWZWkqOq-9g-Td9DNbpJtdSMCYrLth-T/view?usp=sharing)
- Embedded YouTube videos cannot play offline. Each one is replaced, in the same position, by a box labelled “External YouTube video – not stored in this archive; it needs an internet connection”, with the title and a link:
  - line 42: “Meta Block Generation and Component Clustering” (Sergio Solorzano), <https://www.youtube.com/watch?v=xp78pBUlAHU>
- The link to the other Ready Tensor publication (original.md line 4) opens the archived HTML page in index.html and the archived README in README.md. It still points to Ready Tensor in original.md.
- Links that still depend on Ready Tensor: in README.md and index.html, only the provenance link to the original page. In publication.pdf, the printed site links (navigation, Edit publication, suggested publications, author profiles) point to Ready Tensor and will stop working after the shutdown.

### Editor uploads not used by the article

The editor's Files step lists 19 uploads for this publication. 12 are images used in the article and are saved in `images/`. The other 7 are not referenced by the article or shown on the publication page, so they were not downloaded. They stay on Ready Tensor until its data is deleted on 31 January 2027.

<details><summary>7 unused uploads</summary>

- `klsh-numeric-cossim.png`
- `klsh-numeric-cossim_data.png`
- `klsh_entities_graph_comp_0.png`
- `klsh_entities_graph_k_2_comp_0.png`
- `klsh_entities_graph_k_1_comp_1.png`
- `klsh_entities_graph_k_1_comp_2.png`
- `klsh_elbow_component0 -weight.png`

</details>

### Differences from the live page

In addition to the differences shared by all three publications (next section):

- One link label (original.md line 524, “Use of more algos on phonetic decreases missing matches and increases precision by reducing false matches that might occur with just one algorithm”) is cut short with an ellipsis on Ready Tensor but wraps onto a second line in the archive, so that block is 17 px taller.
- The H4 heading “KMeans fitting: …” (original.md line 224) has no id on Ready Tensor. The archive gives it an id so that it can be linked.
- 1 YouTube embed is shown as labelled link boxes with the same 16:9 footprint.

## We Ask AI To Generate Images From A Podcasts' Audio

Folder `ai-images-from-podcast-audio/`.

### Record

As displayed on Ready Tensor on 19 December 2026.

| Field | Value |
|---|---|
| Title | We Ask AI To Generate Images From A Podcasts' Audio |
| Authors | Sergio Solorzano, Maurizio Raffone |
| Date | Dec 30, 2024 (page timestamp 2024-12-30T11:50:16Z) |
| Reads | 85 |
| Tags | `chatgpt` · `onnxruntime` · `stable_diffusion` · `unity` · `whisper` |
| Original URL | <https://app.readytensor.ai/publications/we-ask-ai-to-generate-images-from-a-podcasts-audio-KXvlYJgFryRJ> |
| Licence label (Ready Tensor page header) | MIT License |
| Licence statement in the article | None |
| Citation in the article | None |
| DOI | None given |
| Talkomic app code (GitHub) | <https://github.com/sergiosolorzano/TalkomicApp-Unity> |
| Real-ESRGAN fork (GitHub) | <https://github.com/sergiosolorzano/real-esrgan> |

Ready Tensor shows the licence label MIT License. The article text has no copyright or licence statement. The archive adds no licence of its own.

### Files saved

| File | Size | Notes |
|---|---|---|
| `original.md` | 13,115 bytes | SHA-256 `3f656224c2648bf0154446d91823bc883e028c5a52fc474018c5a6b20470ec1e`, identical to Ready Tensor's stored Markdown; 18 `<!-- RT_DIVIDER -->` section markers |
| `README.md` | 16,580 bytes | Full article for GitHub with local images |
| `index.html` | 42,231 bytes | Full article, static HTML, 23 headings |
| `publication.pdf` | 11,572,213 bytes (11.0 MiB) | 18 pages, A4 landscape, printed from the live page |
| `images/` | 1,355,252 bytes (1.3 MiB) | 8 files |

- Code: No code blocks.
- Equations: No equations.
- Original.md line 80 contains `<section_transcribed_audio_chunks>`. Ready Tensor shows it as literal text, and so do the HTML and README.
- Original.md line 113 contains `<ChatGPT Image Description>`. Ready Tensor treats it as an HTML tag and does not display it. The HTML and README match this, and the text is still in original.md.

### Images

- 8 image references in the Markdown, all matched to the images on the rendered page in the same order. 8 unique files saved. The cover is the first image, `Compare-Podcast-scaled.webp`, which the page also uses as its social-preview image. No figures appear on the page without a Markdown reference, and no image is missing or ambiguous.

### Attachments, resources and links

- Attachments: the publication page has no Files section and lists no downloadable files, so there is no `files/` folder.
- Resources listed beside the article on Ready Tensor, all external links (not downloadable Ready Tensor files). Their content is not stored here:
  - Code: [Real esrgan](https://github.com/sergiosolorzano/real-esrgan)
  - Code: [Onnx](https://huggingface.co/CompVis/stable-diffusion-v1-4/tree/onnx)
  - Code: [Whisper tiny](https://huggingface.co/openai/whisper-tiny)
  - Code: [Chatgpt quickstart](https://learn.microsoft.com/en-us/azure/ai-services/openai/chatgpt-quickstart?tabs=command-line%2Cjavascript-keyless%2Ctypescript-keyless%2Cpython-new&pivots=programming-language-csharp)
  - Datasets: [Watch](https://www.youtube.com/watch?v=bfhjocPqB3Y)
- Embedded YouTube videos cannot play offline. Each one is replaced, in the same position, by a box labelled “External YouTube video – not stored in this archive; it needs an internet connection”, with the title and a link:
  - line 36: “Talkomic app - Tecshift f9 podcast image generation” (Sergio Solorzano), <https://www.youtube.com/watch?v=1V0Vclc3xHA>
  - line 68: “Convert whisper ai model to onnx format using microsoft olive” (Sergio Solorzano), <https://www.youtube.com/watch?v=syKJn-T8cjM>
  - line 132: “Talkomic app prototype trailer” (Sergio Solorzano), <https://www.youtube.com/watch?v=GYuQMtvJeN0>
  - line 136: “Episode 8 with Chaya Topas with AI-generated images with the Talkomic App” (Tech Shift F9), <https://www.youtube.com/watch?v=pWK4vFLD6_E>
- Links that still depend on Ready Tensor: in README.md and index.html, only the provenance link to the original page. In publication.pdf, the printed site links (navigation, Edit publication, suggested publications, author profiles) point to Ready Tensor and will stop working after the shutdown.

### Editor uploads not used by the article

The editor's Files step lists 9 uploads for this publication. 8 are images used in the article and are saved in `images/`. The remaining upload is not referenced by the article or shown on the publication page, so it was not downloaded. It stays on Ready Tensor until its data is deleted on 31 January 2027.

- `7_Discussion_on_Artificial_8-1-uai-1440x1440.jpg`

### Differences from the live page

In addition to the differences shared by all three publications (next section):

- 8 headings that have no id on Ready Tensor get ids in the archive (original.md lines 3, 22, 23, 39, 71, 130, 139 and 141).
- 4 YouTube embeds are shown as labelled link boxes with the same 16:9 footprint.

## Differences shared by all three HTML editions

- Not copied from Ready Tensor: the site navigation, account menu, branding and logo, shutdown and cookie banners, author avatars, the Like, Bookmark and Share buttons, Edit publication, Get certificate (publication 3), the Comments section (all three showed “No comments yet!” on 19 December 2026), the “You might be interested” suggestions and the site footer.
- Added by the archive: a “Back to archive” link where Ready Tensor shows “Back to publications” and again at the foot of the page; links to the PDF, README.md, original.md and the archive record in the row where Ready Tensor shows Like, Bookmark and Share; an “Archive record” box with provenance and licence details below the table of contents; and the labelled YouTube boxes.
- Kept close to Ready Tensor: the header layout (date, reads, licence label, title, tags, authors), the 786 px reading column, the fonts (Roboto Flex for text, Roboto Condensed for headings), heading sizes, tables, code colours and image positions. Block by block, the archived pages match the live pages except where listed in this report.
- Table of contents: the archive lists every heading in a scrolling box. Ready Tensor shows about 13 entries and a “View all” button.
- Links: external links open in a new tab with a small external-link icon, as on Ready Tensor (the icon is the archive's own). Links between the archived publications open the local copy in the same tab, without the icon.
- Equations are pre-rendered SVG, so no maths renderer runs in the browser.
- Code: the token colours match Ready Tensor's. Ready Tensor wraps plain text in extra elements, which makes no visible difference.
- Fonts in the PDFs: in the browser used for printing, Ready Tensor's heading font (Roboto Condensed, which the site loads from Google Fonts) fell back to Liberation Sans Bold, so the PDF headings use that font. The body text uses Roboto Flex. The HTML editions bundle both fonts.
- README.md on GitHub uses GitHub's own styles, so headings, tables, code colours and spacing look like GitHub, not Ready Tensor. YouTube boxes appear as links, and the `<!-- RT_DIVIDER -->` comments are hidden.

## Verification

### Compared with the live pages

In the same signed-in Chrome browser, each archived page was compared top to bottom with the live page: the rendered text, headings, images (order, file and size) and the height of every content block.

- Learned Representations: identical text, 39 of 39 headings, 81 of 81 images in the same order. One block is 16 px taller (the wrapped link label).
- Meta-Blocking and KLSH: identical text apart from the YouTube box, 20 of 20 headings, 14 of 14 images. One block is 17 px taller (the wrapped link label).
- AI Images from Podcast Audio: identical text apart from the four YouTube boxes, 23 of 23 headings, 8 of 8 images. Every block is the same height.

### README previews

The READMEs were previewed locally with a GitHub-style Markdown pipeline (GitHub Flavored Markdown, GitHub-like HTML sanitising, KaTeX for maths and GitHub's Markdown stylesheet), not on github.com. All images loaded from the local `images/` folders (81, 14 and 8). Line breaks matched the live pages, and the equations rendered without errors (1 display equation in publication 1, 3 inline in publication 2). GitHub renders maths with MathJax, so equations can look slightly different there. Rendering on github.com itself was not tested.

### Offline test of the ZIP

On 19 December 2026 the ZIP was extracted into a new, empty folder. The extracted files were identical to the working copy, and all 123 other files matched their checksums in `SHA256SUMS.txt`. The extracted root `index.html` was then opened directly from disk (`file://`, no server) in headless Chromium 159 with networking switched off and every non-local request blocked. Results:

- Home page: lists all three publications by full title. Each title link opened the matching local page, whose heading matched the title.
- Back to archive: on each publication page, both links (top of page and footer) returned to the root `index.html`.
- Images: 81, 14 and 8 article images displayed, with 0 broken, in the same order as on the live pages. The three cover images on the home page displayed.
- Equations: the display equation in publication 1 and the 3 inline equations in publication 2 rendered as SVG. No page contains a script.
- Files: each PDF link opened the local `publication.pdf` in the browser's built-in PDF viewer (58, 35 and 18 pages). Each `README.md` and `original.md` link opened the expected local file. There are no attachments to test.
- Links between publications: the link in publication 1 opened the archived page of publication 2, and the link in publication 2 opened the archived page of publication 1.
- Network: 0 requests to any outside host from any page, so no styles, fonts, images, media or scripts depend on a remote service. There were 0 console errors. The only non-file addresses were the PDF viewer's own built-in components (`chrome://` and `chrome-extension://`).
- Paths: all 465 local links and image paths were checked against the extracted files with exact letter case, with 0 problems.
- Text: the extracted pages were compared with the live pages again, with the same result as for the working copy (see Compared with the live pages). The README previews built from the extracted files matched the working-copy previews.

### GitHub Pages project path

The extracted copy was served by a plain local static server (Python 3.14 `http.server`) under the project path `/Ready-Tensor-Archive/`, the same shape as `https://<user>.github.io/Ready-Tensor-Archive/`, with every other host blocked. The home page at the folder address, the three publication pages, images, fonts, equations, PDFs and Markdown files all loaded. Every file request returned HTTP 200, with no 404s. The PDFs and Markdown files were served at their exact sizes on disk, and both Back to archive links returned to `/Ready-Tensor-Archive/index.html`. A few home-page cover requests were cancelled when the test moved on before they finished. When the home page was allowed to finish loading, all three covers displayed.

This is a local simulation. No live GitHub Pages site was deployed or tested.

### Links and file names

Every local link and image path in the HTML and Markdown files (465 references) was resolved against the files on disk with exact, case-sensitive matching, including `#` targets and GitHub heading anchors: 0 problems. No two files differ only by letter case. No text file contains a signed Ready Tensor URL or access token.

## Before uploading or making public

- Size: 124 files, about 55.7 MiB in total. The largest are `ai-images-from-podcast-audio/publication.pdf` (11.0 MiB), `entity-resolution-learned-representations/publication.pdf` (8.9 MiB), `entity-resolution-meta-blocking-and-klsh/publication.pdf` (6.5 MiB), `entity-resolution-learned-representations/images/Embeddings_umap_evolution_Contrastive_Loss_0_short.gif` (5.7 MiB), `entity-resolution-learned-representations/images/Embeddings_Umap_Evolution_TripletMarginLoss_with_Shuffle_0_short.gif` (5.2 MiB). Every file is under GitHub's 25 MiB browser-upload limit and 100 MiB file limit, so none needs Git LFS ([GitHub Docs](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github)).
- Upload batches: GitHub's browser upload takes up to 100 files at a time ([GitHub Docs](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository)), so upload the archive in two batches, for example `entity-resolution-learned-representations/` first and everything else second. Check that the hidden file `.nojekyll` was included.
- PDFs: printed from your signed-in session. They include the print header (date and time), a footer with the page URL, the shutdown and cookie banners, the site navigation with Start publication and Edit publication, your Like state (“Liked” on publication 3), Get certificate (publication 3), the empty Comments section, and “You might be interested” cards showing other authors' publications. No email address or other account details appear in the PDF text. Review them before making them public.
- original.md: on GitHub its images will not display (bare file names) and its links to the other publication go to Ready Tensor. This is intentional, because the file is kept exactly as exported. README.md is the readable GitHub edition.
- Licences: the archive adds none. For publications 1 and 2, the Ready Tensor label (MIT License) and the article's own statement (CC BY 4.0) differ, so decide which applies before publishing. Publication 3 has only the Ready Tensor label.
- Third-party material: the DeepWiki badge images come from img.shields.io, and the PDFs show YouTube video thumbnails and other authors' publication cards.
- Inventories: `inventory.csv` and `inventory.json` record Ready Tensor file paths without access tokens.

## Checksums

`SHA256SUMS.txt` lists a SHA-256 checksum for every file in the archive except itself. To check the files, run `sha256sum -c SHA256SUMS.txt` inside the `Ready-Tensor-Archive` folder.
