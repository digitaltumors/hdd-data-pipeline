# Changelog

## [0.2.0](https://github.com/digitaltumors/hdd-data-pipeline/compare/v0.1.0...v0.2.0) (2026-12-01)


### Features

* add basic plots to qc ([c6e4b30](https://github.com/digitaltumors/hdd-data-pipeline/commit/c6e4b3026bd974c5a514791c6befa799c01ba312))
* add output archive task ([2083386](https://github.com/digitaltumors/hdd-data-pipeline/commit/20833863cd224caf3414f7f7b3d548e33e0f7e9e))
* add output deletion helper task ([958a60b](https://github.com/digitaltumors/hdd-data-pipeline/commit/958a60bef177662a869038b31899d72612c088dc))
* add qc ([6678a20](https://github.com/digitaltumors/hdd-data-pipeline/commit/6678a20ce4684b3e45403e956cdc9381f482bc13))
* added 'Inconclusive' flag to quality control Rmd to ensure proper reporting with new activity_outcome fields ([c6afe1f](https://github.com/digitaltumors/hdd-data-pipeline/commit/c6afe1fce762789db968681324fe44c9e0e31217))
* added 'unspecified' bioassay level ([2a9e9b5](https://github.com/digitaltumors/hdd-data-pipeline/commit/2a9e9b57609cb5a5066d771517a6120c8a24cab5))
* added retrieval for drug - assay interaction metadata to annotationdb fetch ([ecb78cf](https://github.com/digitaltumors/hdd-data-pipeline/commit/ecb78cf024ab244ab3d5e32bdc86b9f34c758848))
* addition to bioassay QC to remove NA, addition of newest QC ([6893a29](https://github.com/digitaltumors/hdd-data-pipeline/commit/6893a2962062d00fb04ac7ebb1ece0d80e8fb8cd))
* batch annotationdb fetch ([3a67a15](https://github.com/digitaltumors/hdd-data-pipeline/commit/3a67a15c53137542c954a4d959e0f33622ee2e6e))
* carry bioassay metadata ([0a46f88](https://github.com/digitaltumors/hdd-data-pipeline/commit/0a46f88e853e661a65db3ec0b488d14667f6e9fe))
* curate Tox21 from the NCATS challenge data ([bace004](https://github.com/digitaltumors/hdd-data-pipeline/commit/bace004c143a3b60337168100e9d2d81fc8e153d))
* deprecate bindingDB ([0e160fb](https://github.com/digitaltumors/hdd-data-pipeline/commit/0e160fbb7d79672db74fb5accc8071075a50516f))
* deprecate bindingdb for 2.1 ([97c6564](https://github.com/digitaltumors/hdd-data-pipeline/commit/97c6564e21f9541437a408437c551b5d95fbcd2f))
* drop uncalculable fingerprints ([43d843a](https://github.com/digitaltumors/hdd-data-pipeline/commit/43d843a212389ab3a1b54688f8bea4f2b67f29f5))
* export MAE to csv ([30fb249](https://github.com/digitaltumors/hdd-data-pipeline/commit/30fb2499926e2b475715f8415bb1123be75360b9))
* filter empty bioassay compounds ([f0ead8d](https://github.com/digitaltumors/hdd-data-pipeline/commit/f0ead8de5063cb2d57916ad8d0b29d155b04bdfa))
* HDD v2 changes ([d974411](https://github.com/digitaltumors/hdd-data-pipeline/commit/d974411b255e1ee57a93a7236b894e8c907af14b))
* hdd v3.2 ([d1449c5](https://github.com/digitaltumors/hdd-data-pipeline/commit/d1449c52d94eda2a92a69d41dbb5588b4a3e464f))
* parameterize deepchem experiments inputs ([3911963](https://github.com/digitaltumors/hdd-data-pipeline/commit/3911963dec9922193fe7cfe917886413aab5278d))
* refresh qc for latest hdd version ([89a11cf](https://github.com/digitaltumors/hdd-data-pipeline/commit/89a11cf42dd37594aa6e05383de6030ccfb04ce3))
* restore bindingdb ([9eca358](https://github.com/digitaltumors/hdd-data-pipeline/commit/9eca358c69d7af5a6febb5864ac500d5261f4dfb))
* restore bindingdb assay ([f7c963f](https://github.com/digitaltumors/hdd-data-pipeline/commit/f7c963f3f0ff5160997330d30e22afe58dbdca72))
* retire the DeepChem SIDER assay ([0a1177c](https://github.com/digitaltumors/hdd-data-pipeline/commit/0a1177c3e6f63e1b55e3e48a671423cb3491b95c))
* rewrite processing for v2 ([0e44dac](https://github.com/digitaltumors/hdd-data-pipeline/commit/0e44daccf715fba4290ee55555e63853d63e104b))
* show bioassay metadata in qc ([d08b5b5](https://github.com/digitaltumors/hdd-data-pipeline/commit/d08b5b5734d1960e6dbbb0e6b2b797595870409e))
* update HDD to v3 ([34161bd](https://github.com/digitaltumors/hdd-data-pipeline/commit/34161bd4e53b95690367325ea2ba49acff6dbbe4))
* update hdd v3.1 with dailymed ([75a40f6](https://github.com/digitaltumors/hdd-data-pipeline/commit/75a40f66bd4f02d249be36024c9401313c164c94))
* update qc for fingerprints ([7960165](https://github.com/digitaltumors/hdd-data-pipeline/commit/7960165854bf74441350fc35fcb1a231665e56aa))
* update qc for v2 ([caf057d](https://github.com/digitaltumors/hdd-data-pipeline/commit/caf057db5676eb7ccd3d9a1197fc44876e4f8bac))
* update qc for v3 ([53cc4d5](https://github.com/digitaltumors/hdd-data-pipeline/commit/53cc4d544e990d5137c3cc636ff5b0da5b99c1d0))
* update to v2.3 with ATC ([432990a](https://github.com/digitaltumors/hdd-data-pipeline/commit/432990a68c51bf5999eb32367b876c07e468895f))


### Bug Fixes

* add retries for annotationdb requests ([3cc3e20](https://github.com/digitaltumors/hdd-data-pipeline/commit/3cc3e2006c0f8015c837778bb0c74788701e4d41))
* address dropped compounds ([3621740](https://github.com/digitaltumors/hdd-data-pipeline/commit/362174095a6a7eb88028a99401b8581b8656fc49))
* adjusted annotation processing script to utilize activity_outcome as an indicator for outcome rather than the activity_outcome_method ([9807780](https://github.com/digitaltumors/hdd-data-pipeline/commit/98077806024b16b3b3a61770ceffe7de159102ac))
* align docs CI with the Pixi lockfile ([9d5ea3c](https://github.com/digitaltumors/hdd-data-pipeline/commit/9d5ea3c61641da05c22e6cd0221c5ea1d95c3374))
* allow NA in tox21 integer conversion ([fadcd51](https://github.com/digitaltumors/hdd-data-pipeline/commit/fadcd512ef5ed9eeca4f2e098f9d5e0a5cbce4c3))
* anchor workflow script paths ([126c950](https://github.com/digitaltumors/hdd-data-pipeline/commit/126c9504e78f0d63e257566a869de28c2214c55a))
* Bioassay activity correction ([ba56616](https://github.com/digitaltumors/hdd-data-pipeline/commit/ba56616eb954a0dc85fb27572af0381839171e1f))
* coerce coldata na values ([585f189](https://github.com/digitaltumors/hdd-data-pipeline/commit/585f189f1bc6f45db58e8683c02826582a5f4030))
* define annotationdb raw rule before use ([5fe4eed](https://github.com/digitaltumors/hdd-data-pipeline/commit/5fe4eed3c7cbd1527f5639b8a83c1e457ce58137))
* disable unused MathJax in HDD QC ([9656766](https://github.com/digitaltumors/hdd-data-pipeline/commit/9656766e7aadcefdc27a1b0c8383a6e9fb8a900d))
* fetch lincs as raw tsv ([7ee3b35](https://github.com/digitaltumors/hdd-data-pipeline/commit/7ee3b35a3d7e79732abefd22c5c1c9f16f067020))
* import Path in download rules ([91bf27b](https://github.com/digitaltumors/hdd-data-pipeline/commit/91bf27b33512c419ee760dad457682f564fb401d))
* improve qc ([e237608](https://github.com/digitaltumors/hdd-data-pipeline/commit/e237608c2c785cc32f5a39b50ed8f57927b53970))
* increase annotationdb batch size ([afbaf64](https://github.com/digitaltumors/hdd-data-pipeline/commit/afbaf64db906c2be1c36b203dab4e06b6ea9e4aa))
* keep literal dollar signs in HDD QC ([b48f40a](https://github.com/digitaltumors/hdd-data-pipeline/commit/b48f40a9b6a5ed4aa687054095df5ba7a433094a))
* keep overlap flags logical ([2dfb802](https://github.com/digitaltumors/hdd-data-pipeline/commit/2dfb8022fb3036442c40b39902f98517e1f29f63))
* keep v2 bioassay rows ([f60e20f](https://github.com/digitaltumors/hdd-data-pipeline/commit/f60e20f158759001cfe9389573abc3b9b8cea9f6))
* make_colData atomic per compound to avoid mismatched col lengths ([6ea36f6](https://github.com/digitaltumors/hdd-data-pipeline/commit/6ea36f63bc398eb0903ee6271aa7f02bcf8e6df2))
* migrate annotationdb to v2 queries ([b819e99](https://github.com/digitaltumors/hdd-data-pipeline/commit/b819e99853bd93ff87b85e155f72cff6e0b0b4c9))
* NA bioassays ([798c287](https://github.com/digitaltumors/hdd-data-pipeline/commit/798c287bb1c7844bb1b5298b2769701136f97216))
* package HDD table exports without local sidecars ([c743627](https://github.com/digitaltumors/hdd-data-pipeline/commit/c743627a5564816a50cfa520bdde53ef8e831b75))
* parameterize bindingdb experiment inputs ([3c875dc](https://github.com/digitaltumors/hdd-data-pipeline/commit/3c875dc52208eada660e683f3f798d0b985cb5ee))
* reduce annotationdb batch size ([8f1d756](https://github.com/digitaltumors/hdd-data-pipeline/commit/8f1d756fcfcbd2b3b929214a5a00c840621d238b))
* rescue deepchem smiles with pubchem cids ([112c94a](https://github.com/digitaltumors/hdd-data-pipeline/commit/112c94aa5cce2b8a4475b3cdb9e561002d025302))
* restore knit-qc task ([654ded2](https://github.com/digitaltumors/hdd-data-pipeline/commit/654ded26c033375468d3b49c01aae5620004c4b8))
* silence mae script startup ([d92016d](https://github.com/digitaltumors/hdd-data-pipeline/commit/d92016ddcd7759014153a3f4657f735759ee5f19))
* skip filtered assays ([c69c867](https://github.com/digitaltumors/hdd-data-pipeline/commit/c69c867c531916a280787ca66b687e57f3ab6a47))
* skip sparse fingerprint csvs ([a951d80](https://github.com/digitaltumors/hdd-data-pipeline/commit/a951d80fbf8b5c35d5bb7ce6f97ff9bbee41c042))
* speed up annotationdb fetch ([4675b1e](https://github.com/digitaltumors/hdd-data-pipeline/commit/4675b1ebd169ce6f2e7b8559f8a33e004526faf4))
* split annotationdb batches on server errors ([a424d09](https://github.com/digitaltumors/hdd-data-pipeline/commit/a424d09a431d76e4560bef2f473609f56d74c01a))
* split deepchem downloads ([8498ce7](https://github.com/digitaltumors/hdd-data-pipeline/commit/8498ce72aefb561fdfceea76a1606b4d96c5f3d0))
* standardize HDD_v1_csv output ([24b1807](https://github.com/digitaltumors/hdd-data-pipeline/commit/24b1807646cd5fc3ce5cbf628e90f61a673b2ec6))
* streamline jumpcp download ([46beaba](https://github.com/digitaltumors/hdd-data-pipeline/commit/46beabaed7532e1787ee0657e8d06ba89781ff6d))
* tune annotationdb fetch workers ([d45ce27](https://github.com/digitaltumors/hdd-data-pipeline/commit/d45ce278e2f7525a365c495e638b673f8816ea2b))
* validate HDD releases from the RDS alone ([d2148a0](https://github.com/digitaltumors/hdd-data-pipeline/commit/d2148a0ac8a61fe7910503ecae673101e808fbeb))
* write sparse fingerprint matrices ([5c33b67](https://github.com/digitaltumors/hdd-data-pipeline/commit/5c33b670fcd9b9f52643107dbc63eefc5f125f04))


### Performance Improvements

* compress HDD exports with gzip level 6 ([d4cf953](https://github.com/digitaltumors/hdd-data-pipeline/commit/d4cf9536cbe23c385f4d783b25aac7e4e1873fc9))
* increase AnnotationDB fetch batch size ([a312fdb](https://github.com/digitaltumors/hdd-data-pipeline/commit/a312fdbd34a28cd6f71c48d1ba6201e5aefe409a))
* omit per-file hashes from HDD export manifests ([7429180](https://github.com/digitaltumors/hdd-data-pipeline/commit/74291808c3b3f358c7a01beccd344658016313d9))

## 3.2.0

- Deprecate the DeepChem SIDER and Tox21 sources; remove the SIDER experiment.
- Re-curate Tox21 from the original, checksum-pinned NCATS 2014 Challenge training archive.
- Reconcile calls by HDD compound and assay; mask active/inactive conflicts as missing.
- Keep the existing Tox21 assay rows and export format, and retain DeepChem BBBP as compound metadata.

## 3.1.0

- Add AnnotationDB DailyMed boxed warnings, warnings/precautions and adverse reactions for 1,750 compounds.
- Preserve label identifiers, selection provenance, source dates, null/empty text and retrieval hashes.
- Preserve all 648,122 compounds, 47 existing metadata columns, seven assays and 55,506 indications from the checksum-pinned v3 release.
- Fetch labels alongside existing AnnotationDB annotations and retain a single QC report updated in place.

## 3.0.0

- Add 55,506 keyed ChEMBL compound indication records from the verified
  AnnotationDB release snapshot.
- Remove deprecated ClinTox and ToxCast experiments.
- Replace the non-regenerative PubChem DeepChem mapping dependency with local
  exact-SMILES/full-InChIKey matching, explicit AnnotationDB preference,
  ambiguity drops, collision handling, and match audits.
- Regenerate HDD from configured sources and export TSV/Matrix Market tables.
- Add release validation, source hashing, and v3 QC.
