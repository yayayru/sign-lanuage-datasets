# Sign Language Datasets

[![GitHub stars](https://img.shields.io/github/stars/yayayru/sign-lanuage-datasets?style=social)](https://github.com/yayayru/sign-lanuage-datasets/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/yayayru/sign-lanuage-datasets?style=social)](https://github.com/yayayru/sign-lanuage-datasets/network/members)
[![Last commit](https://img.shields.io/github/last-commit/yayayru/sign-lanuage-datasets)](https://github.com/yayayru/sign-lanuage-datasets/commits/master)
[![License](https://img.shields.io/github/license/yayayru/sign-lanuage-datasets)](LICENSE)

> A curated, research-oriented catalogue of **sign language datasets, corpora, lexical resources, fingerspelling collections, and 3D/pose data** — with task, language, scale, modality, access, and licensing notes.

**Last reviewed:** 1 December 2026 · **Scope:** datasets and data resources only · **Contributions:** welcome

Looking for papers, models, methods, annotation tools, or deployment guidance? See the companion repository: [**AI for Sign Language — Research & Engineering Map**](https://github.com/yayayru/AI-for-Sign-language).

---

## Contents

- [Start here](#start-here)
- [2026 updates](#2026-updates)
- [How to read this catalogue](#how-to-read-this-catalogue)
- [Continuous and sentence-level corpora](#continuous-and-sentence-level-corpora)
- [Word-level and isolated-sign datasets](#word-level-and-isolated-sign-datasets)
- [Fingerspelling datasets](#fingerspelling-datasets)
- [3D, pose, and derived datasets](#3d-pose-and-derived-datasets)
- [Lexical resources and dataset indexes](#lexical-resources-and-dataset-indexes)
- [Historical and access-restricted resources](#historical-and-access-restricted-resources)
- [Choosing a dataset](#choosing-a-dataset)
- [Dataset documentation checklist](#dataset-documentation-checklist)
- [Licensing, consent, and responsible use](#licensing-consent-and-responsible-use)
- [How to contribute](#how-to-contribute)
- [Citation](#citation)

## Start here

| Research goal | Useful starting points |
|---|---|
| Continuous sign language translation (video → text) | [How2Sign](https://how2sign.github.io/), [OpenASL](https://github.com/chevalierNoir/OpenASL), [YouTube-ASL](https://github.com/google-research/google-research/tree/master/youtube_asl), [PHOENIX14T](https://www-i6.informatik.rwth-aachen.de/~koller/RWTH-PHOENIX-2014-T/), [CSL-Daily](https://ustc-slr.github.io/datasets/2021_csl_daily/) |
| Isolated sign recognition | [WLASL](https://dxli94.github.io/WLASL/), [MS-ASL](https://www.microsoft.com/en-us/research/project/ms-asl/), [AUTSL](https://cvml.ankara.edu.tr/datasets/), [INCLUDE](https://github.com/AI4Bharat/INCLUDE) |
| Low-resource and regional datasets | [iSign (ISL)](https://exploration-lab.github.io/iSign/), [MoSL (Moroccan Sign Language)](https://data.mendeley.com/datasets/23phgyt3mt/1), [CASL-W60](https://doi.org/10.1016/j.dib.2025.111790), [LSA-T](https://midusi.github.io/lsa-t/) |
| Fingerspelling | [FS23K (BSL)](https://taeinkwon.com/projects/fs23k), [ChicagoFSWild](https://ttic.uchicago.edu/~klivescu/ChicagoFSWild.htm), [ChicagoFSWild+](https://ttic.uchicago.edu/~klivescu/ChicagoFSWild.htm#download) |
| 3D signing, pose, and avatar research | [SignAvatars](https://signavatars.github.io/), [Épée](https://huggingface.co/datasets/CLERC-DATA/epee), [SignNet-1M](https://github.com/openhe-hub/SignNet-1M) |
| Search for a resource by signed language | [Sign Language Dataset Compendium](https://www.sign-lang.uni-hamburg.de/lr/compendium/), [Language index](https://www.sign-lang.uni-hamburg.de/lr/compendium/language/index.html) |

## 2026 updates

The dataset landscape is changing quickly. These recent resources and releases are especially relevant:

- **A large-scale dataset survey:** *Sign-Language Datasets at Scale* (ACL 2026) indexes **120 resources across 35 signed languages**, analyses modality imbalance, annotation granularity, and signer bias, and introduces a 24-field Sign-Language Datasheet. [Paper](https://aclanthology.org/2026.acl-long.1928/) · [DOI](https://doi.org/10.18653/v1/2026.acl-long.1928).
- **SignNet-1M:** an ECCV 2026 project that creates augmented versions of source corpora across ASL, Chinese Sign Language (CSL), and German Sign Language (DGS). As of 24 November 2026, the project lists released How2Sign and PHOENIX14T viewpoint-augmentation subsets; the full project is released subset by subset. These are **derived/augmented data**, not one million independently recorded signing clips. [Project and release status](https://github.com/openhe-hub/SignNet-1M).
- **FS23K:** a 2026 British Sign Language fingerspelling resource with about **23K words** and **133K temporal boundaries**. Access is provided through the BOBSL resource page and may be restricted. [Project](https://taeinkwon.com/projects/fs23k) · [BMVC 2026 paper](https://www.bmva.org/bmvc/2026/proceedings/papers/paper_00043.html) · [BOBSL](https://www.robots.ox.ac.uk/~vgg/data/bobsl/).
- **Épée v0.4:** an ASL keypoint-and-annotation release with **2,400 clips, 8 Deaf signers, 179.9 minutes, 1,501 unique glosses, and 128 keypoints per frame**. The public release contains keypoints and annotations, not raw video, and is licensed **CC BY-NC-SA 4.0**. [Dataset](https://huggingface.co/datasets/CLERC-DATA/epee) · [Release details and DOI](https://clerc.io/data).
- **MoSL:** a Moroccan Sign Language collection with **2,199 isolated-sign videos from 9 native signers**. The Mendeley Data record lists CC BY 4.0. [Dataset](https://data.mendeley.com/datasets/23phgyt3mt/1) · [Data in Brief paper](https://doi.org/10.1016/j.dib.2025.112395).
- **CASL-W60:** a Central African Sign Language word-level collection with **5,889 videos, 60 vocabulary items, and 19 volunteers**. The paper describes a limited vocabulary and a signer pool with a strong gender imbalance; access is subject to the dataset's data-use agreement. [Paper](https://doi.org/10.1016/j.dib.2025.111790) · [Full article](https://pmc.ncbi.nlm.nih.gov/articles/PMC12266567/).

The [Sign Language Dataset Compendium](https://www.sign-lang.uni-hamburg.de/lr/compendium/) is also an essential complementary index. Its v1.5.0 release covers corpora and lexical resources; its language index currently lists resources involving 83 signed languages. The compendium and the ACL survey use different scopes and counting methods, so their totals should not be compared as if they were the same benchmark.

## How to read this catalogue

Dataset sizes and access conditions can change. Counts below are taken from the linked project pages or publications and should be treated as **release-specific**, not timeless facts.

### Access labels

- **Open / public:** a public download or public dataset record is available. This does not automatically grant commercial or redistribution rights.
- **Research agreement:** a data-use agreement, application, or institutional approval may be required.
- **Request / restricted:** access is controlled by the authors or resource owners.
- **Video IDs / links:** annotations may be public while the original videos remain on a third-party platform.
- **Derived / synthetic:** data are generated from, or transformed from, one or more source corpora. The source corpora's terms still apply.
- **Dictionary / lexical resource:** useful for vocabulary, retrieval, and representation learning, but not necessarily a sentence-aligned corpus.

### Task abbreviations

| Abbreviation | Meaning |
|---|---|
| ISLR | Isolated Sign Language Recognition |
| CSLR | Continuous Sign Language Recognition |
| SLT | Sign Language Translation |
| SLP | Sign Language Production / Generation |
| FS | Fingerspelling |
| SLP corpus | Linguistic corpus of signed-language use |
| Pose / 3D | Landmark, skeleton, mesh, motion-capture, or avatar-oriented data |

---

## Continuous and sentence-level corpora

These resources are useful for continuous recognition, translation, alignment, discourse research, or multimodal modelling. They differ substantially in domain and annotation quality.

| Dataset | Signed language / task | Scale and modalities | Access and important notes |
|---|---|---|---|
| [RWTH-PHOENIX-Weather 2014T (PHOENIX14T)](https://www-i6.informatik.rwth-aachen.de/~koller/RWTH-PHOENIX-2014-T/) | DGS ↔ German; CSLR and SLT | 8,257 sentence pairs from broadcast weather forecasts; video, glosses, and German translations | Public research benchmark. Narrow weather domain; do not infer general conversational performance from it. Check the current benchmark protocol and known split-overlap analyses. |
| [CSL-Daily](https://ustc-slr.github.io/datasets/2021_csl_daily/) | Chinese Sign Language ↔ Mandarin; CSLR and SLT | About 20.6K daily-life sentence clips with gloss and spoken-language annotations | Research access requires following the release agreement. A useful complement to the narrow PHOENIX domain. |
| [How2Sign](https://how2sign.github.io/) | ASL ↔ English; continuous SLT and multimodal learning | More than 80 hours; multi-view RGB, depth, pose annotations, glosses, and English translations | Research release under CC BY-NC 4.0; check the official page for exact modality availability and terms. |
| [OpenASL](https://github.com/chevalierNoir/OpenASL) | ASL ↔ English; in-the-wild SLT | 288 hours of online videos from 200+ signers, with English subtitles | Video provenance and source-platform terms matter. The repository provides dataset information and processing resources. |
| [YouTube-ASL](https://github.com/google-research/google-research/tree/master/youtube_asl) | ASL ↔ English; open-domain SLT | 11,093 videos, about 984 hours, and 610K+ English captions | The release provides IDs and annotations; source videos remain on YouTube and are subject to creator/platform availability and terms. |
| [BOBSL](https://www.robots.ox.ac.uk/~vgg/data/bobsl/) | BSL; continuous signing, subtitle alignment, sign spotting, and fingerspelling | More than 1,400 hours of broadcast video and large-scale automatic annotations | Access is controlled and requires agreement with the resource owners/BBC terms. The site hosts multiple annotation releases; record the exact subset used. |
| [BSL-1K](https://www.robots.ox.ac.uk/~vgg/research/bsl1k/) | BSL; sign spotting and recognition | 1,000 hours of broadcast signing with weak subtitle alignment and a 1,000-sign vocabulary | Weakly aligned labels are not equivalent to manually verified sentence translations. See BOBSL for a broader resource family. |
| [iSign](https://exploration-lab.github.io/iSign/) | Indian Sign Language ↔ English; video/text and pose/text tasks | More than 118K video–sentence/phrase pairs; benchmark tasks include video-to-text and pose-to-text | A major ISL benchmark. Check the project page for the specific task split, release, and licence. |
| [LSA-T](https://midusi.github.io/lsa-t/) | Argentinian Sign Language ↔ Spanish; continuous SLT | Sentence-level video, subtitles, and signer keypoints; published corpus and later project releases report different counts | Cite the exact release/version used. Do not mix the paper's corpus statistics with the current downloadable subset. |
| [Public DGS Corpus](https://www.sign-lang.uni-hamburg.de/dgs-korpus/public-dgs-corpus.html) | German Sign Language; corpus linguistics and continuous signing | Public selections from a much larger DGS corpus; video and rich linguistic annotation | Excellent linguistic resource. Public portals expose selected material; access conditions and annotation layers vary. |
| [SIGNUM](https://www.phonetik.uni-muenchen.de/forschung/Bas/SIGNUM/) | DGS; lexical and recognition research | Historical multi-signer video resource; older catalogues report 33K+ recordings and 25 signers | Large legacy resource; verify current download route, exact subset, and licence with the project. |

## Word-level and isolated-sign datasets

These datasets are suitable for vocabulary classification, sign spotting components, fingerspelling subproblems, and controlled recognition experiments. **Isolated-word accuracy is not sentence translation.**

| Dataset | Signed language / task | Scale and modalities | Access and important notes |
|---|---|---|---|
| [WLASL](https://dxli94.github.io/WLASL/) | ASL; ISLR | 21,083 videos, 2,000 word classes, 119 signers | Popular large-vocabulary benchmark. Check the current download instructions and original video rights. |
| [MS-ASL](https://www.microsoft.com/en-us/research/project/ms-asl/) | ASL; ISLR | 25,513 annotated videos, 1,000 classes, 222 signers | Includes signer-independent evaluation. Still an isolated-sign benchmark, not continuous SLT. |
| [AUTSL](https://cvml.ankara.edu.tr/datasets/) | Turkish Sign Language; ISLR | 38,336 samples, 226 signs, 43 signers; RGB, depth, and skeleton modalities | Useful for controlled cross-signer and multi-modal experiments. Use the official splits and access terms. |
| [INCLUDE](https://github.com/AI4Bharat/INCLUDE) | Indian Sign Language; ISLR | 4,287 videos, 263 sign classes, 7 signers | Focused vocabulary benchmark with a small signer pool; not representative of all ISL variation. |
| [LSA64](https://facundoq.github.io/unlp/lsa64/index.html) | Argentinian Sign Language; ISLR | 3,200 videos, 64 signs, 10 signers | Useful small-scale baseline; vocabulary and signer coverage are limited. |
| [MoSL — Moroccan Sign Language](https://data.mendeley.com/datasets/23phgyt3mt/1) | Moroccan Sign Language; ISLR | 2,199 isolated-sign videos from 9 native signers; alphabet, numbers, pronouns, and everyday vocabulary | Mendeley Data lists CC BY 4.0. See the [2026 Data in Brief paper](https://doi.org/10.1016/j.dib.2025.112395). |
| [CASL-W60](https://doi.org/10.1016/j.dib.2025.111790) | Central African Sign Language (as defined by the authors); word-level recognition | 5,889 videos, 60 vocabulary items, 19 volunteers | Access is subject to a data-use agreement. The paper notes a limited vocabulary, signer imbalance, and landmark-detection limitations. |
| [DEVISIGN-G / DEVISIGN-D / DEVISIGN-L](http://vipl.ict.ac.cn/homepage/ksl/data.html#page3) | Chinese Sign Language; isolated recognition | Historical releases are reported with 36, 500, and 2,000 classes respectively; RGB video | Verify the exact subset, class definitions, download availability, and licence with the resource owners. |
| [DGS Kinect 40](https://www.cvssp.org/data/KinectSign/webpages/downloads.html) | DGS; isolated recognition | 3,000 samples, 40 classes, 15 signers; Kinect video/depth | Older controlled-capture benchmark; useful for historical comparisons, not in-the-wild generalisation. |
| [GSL 20](https://www.sign-lang.uni-hamburg.de/lr/compendium/) | Greek Sign Language; isolated vocabulary | Older catalogue reports 20 classes and approximately 840 samples | The original access route is unclear; use the compendium to locate current resource information. |
| [PSL Kinect 30](http://vision.kia.prz.edu.pl/dynamickinect.php) | Polish Sign Language; isolated recognition | 30 signs, 10 repetitions, approximately 300 clips; Kinect depth/RGB | Legacy dataset; the original catalogue reports one signer. |
| [PSL ToF 84](http://vision.kia.prz.edu.pl/dynamictof.php) | Polish Sign Language; isolated recognition | 84 signs, 20 repetitions, approximately 1,680 samples; time-of-flight depth | Legacy depth dataset; check current availability and one-signer limitation. |
| [BosphorusSign](https://www.cmpe.boun.edu.tr/pilab/BosphorusSign/home_en.html) | Turkish Sign Language; sign recognition | Dataset of Turkish signs; detailed scale and access should be checked on the project page | Older project; verify the current status before building a pipeline around it. |
| [IIITA-ROBITA](https://robita.iiita.ac.in/dataset.php) | Indian Sign Language; isolated gestures/signs | Older RGB dataset; historical catalogues report 23 classes, but sample and signer metadata are incomplete | Treat published figures as provisional until confirmed against the original release. |
| [ArASL](https://data.mendeley.com/datasets/y7pckrw6z2/1) | Arabic alphabet sign language; static alphabet recognition | 54,049 images across 32 alphabet classes | Image classification resource, not continuous signing or sentence translation. |
| [Boston ASLLVD](https://www.bu.edu/av/asllrp/dai-asllvd.html) | ASL; lexical video database and sign recognition | More than 3,300 signs and about 9,800 annotated tokens in historical descriptions | Rich lexical/phonological resource. Check the official access and annotation documentation. |
| [Purdue ASL Dataset](http://www2.ece.ohio-state.edu/~aleix/ASLdatabase.htm) | ASL; historical video resource | Older catalogue reports multiple signers; current scale and availability need confirmation | Access may require a request or legacy media. Verify before citing sample counts. |
| [CUNY ASL Corpus for Animation](https://facundoq.github.io/unlp/sign_language_datasets/latlab.cs.qc.cuny.edu/corpus) | ASL; animation-oriented corpus | Historical descriptions report a large set of glossed/annotated material | Designed for animation research; not interchangeable with a modern naturalistic video corpus. |
| [SignsWorld Atlas](https://www.sciencedirect.com/science/article/pii/S1319157814000548) | Arabic sign resources; lexical/visual benchmark | Includes multiple resource types; older catalogue metadata is incomplete | Treat as a historical reference and verify the actual downloadable data and licence. |

## Fingerspelling datasets

Fingerspelling is a distinct subtask: letters are produced sequentially, often with coarticulation, handshape variation, and mouthings. A fingerspelling dataset should not be presented as a general sign-language translation corpus.

| Dataset | Language / task | Scale and annotations | Access and notes |
|---|---|---|---|
| [FS23K](https://taeinkwon.com/projects/fs23k) | BSL; fingerspelling in continuous signing | About 23K fingerspelled words and 133K temporal boundaries; 2026 release includes letter-aware annotations | Available through [BOBSL](https://www.robots.ox.ac.uk/~vgg/data/bobsl/); access may be restricted. [BMVC 2026 paper](https://www.bmva.org/bmvc/2026/proceedings/papers/paper_00043.html). |
| [ChicagoFSWild](https://ttic.uchicago.edu/~klivescu/ChicagoFSWild.htm) | ASL; in-the-wild fingerspelling | Naturalistic fingerspelling segments from online video | Useful for names and out-of-vocabulary words; inspect annotation granularity and source-video conditions. |
| [ChicagoFSWild+](https://ttic.uchicago.edu/~klivescu/ChicagoFSWild.htm#download) | ASL; fingerspelling recognition | Expanded resource associated with ChicagoFSWild research | Follow the official download and use instructions. |
| [ASL Fingerspelling Dataset](http://empslocal.ex.ac.uk/people/staff/np331/index.php?section=FingerSpellingDataset) | ASL; fingerspelling recognition | RGB/depth hand imagery and sequences; older work reports 131K samples in one release description | Check the exact release and original paper; not all versions share the same structure. |
| [RWTH-PHOENIX-Weather 1M Hands](https://www-i6.informatik.rwth-aachen.de/~koller/1miohands-data/) | DGS; hand-image/handshape pretraining | Large collection of weakly labelled hand crops | Auxiliary hand-appearance data derived from continuous signing; not a sentence-level corpus. |
| [Japanese Sign Language Fingerspelling](http://home.agh.edu.pl/~bkw/research/data/mva/jsl.zip) | JSL; alphabet fingerspelling | Historical description reports 8,055 images, 41 classes, and 10 signers | Static/segmented image benchmark; verify current download availability. |
| [Irish Sign Language letters](https://github.com/marlondcu/ISL) | Irish Sign Language; alphabet recognition | Historical paper describes 468 videos / 58,114 frames | Letter-level resource; do not confuse Irish Sign Language with Indian Sign Language (both are often abbreviated ISL). |

## 3D, pose, and derived datasets

These resources are particularly relevant to holistic motion modelling, avatar generation, pose-based recognition, and robustness research. Always distinguish captured human data from synthetic or transformed data.

| Resource | Language / task | Scale and representation | Access and important notes |
|---|---|---|---|
| [SignAvatars](https://signavatars.github.io/) | Multi-source sign motion; 3D recognition and production | 70K motion sequences, 153 signers, and 8.34M 3D holistic annotations; body, hands, and face | A 3D motion/mesh resource and benchmark. Verify source subsets and dataset terms before reuse. [Code](https://github.com/ZhengdiYu/SignAvatars). |
| [Épée v0.4](https://huggingface.co/datasets/CLERC-DATA/epee) | ASL; keypoint sequences, glosses, and temporal segmentation | 2,400 clips, 8 Deaf signers, 179.9 minutes, 1,501 unique glosses, 128 keypoints/frame | Public release contains keypoints and annotations, not raw video. CC BY-NC-SA 4.0; see [release notes and DOI](https://clerc.io/data). |
| [SignNet-1M](https://github.com/openhe-hub/SignNet-1M) | ASL, CSL, and DGS; robustness and augmentation benchmarks | Approximately one million augmented clips planned across source corpora; released subsets include 350,530 How2Sign viewpoint clips and 82,570 PHOENIX14T viewpoint clips as of 24 Nov 2026 | Derived data, not independent recordings. Released data are non-commercial; original source-corpus terms override where more restrictive. See the [dataset release table](https://signnet.chatsign.ai/). |
| [MSR Gesture 3D](https://www.uow.edu.au/~wanqing/#Datasets) | Depth-based hand gestures; auxiliary visual pretraining | Small depth-sequence gesture benchmark | Not a general sign-language corpus. Include it only when the experimental task genuinely concerns the gestures represented in the dataset. |
| [NYU Hand Pose Dataset](https://cims.nyu.edu/~tompson/NYU_Hand_Pose_Dataset.htm) | Generic hand pose; auxiliary hand-keypoint research | RGB/depth hand-pose annotations | Not a signed-language dataset. Useful only for generic hand-pose components or pretraining, with explicit task caveats. |

## Lexical resources and dataset indexes

Lexical resources and dictionaries are valuable for vocabulary lookup, sign retrieval, weak supervision, and cross-lingual representation learning. They are **not automatically sentence-aligned corpora** and may have different rights from research datasets.

- [Sign Language Dataset Compendium](https://www.sign-lang.uni-hamburg.de/lr/compendium/) — research-oriented index of signed-language corpora and lexical resources. The language index covers resources involving 83 signed languages. [Language index](https://www.sign-lang.uni-hamburg.de/lr/compendium/language/index.html).
- [SpreadTheSign](https://www.spreadthesign.com/) — multilingual sign dictionary resource. Useful for lexical video retrieval and representation learning; check terms before scraping, downloading, or training.
- [ASL-LEX](https://asl-lex.org/) — lexical and phonological database for American Sign Language.
- [Auslan Signbank](https://auslan.org.au/) — Australian Sign Language dictionary and lexical resource.
- [BSL SignBank](https://bslsignbank.ucl.ac.uk/) — British Sign Language lexical resource.
- [DGS-Korpus / Public DGS Corpus](https://www.sign-lang.uni-hamburg.de/dgs-korpus/) — German Sign Language corpus and linked lexical/linguistic resources.
- [Open-Sign-Language](https://github.com/Ginqwerty/Open-Sign-Language) — community-maintained index of sign-language datasets, papers, and reported benchmarks.
- [Sign-Language Datasets at Scale (ACL 2026)](https://aclanthology.org/2026.acl-long.1928/) — survey of 120 resources across 35 signed languages and a proposed 24-field Sign-Language Datasheet.

## Historical and access-restricted resources

These resources remain useful for literature reviews and reproducing older experiments, but their download routes, metadata, or licensing may be outdated. Confirm all details with the original maintainers before use.

| Resource | Language / focus | Notes |
|---|---|---|
| [SIGNUM](https://www.phonetik.uni-muenchen.de/forschung/Bas/SIGNUM/) | DGS | Historical multi-signer resource; check current access and exact release. |
| [DGS Kinect 40](https://www.cvssp.org/data/KinectSign/webpages/downloads.html) | DGS | Controlled Kinect recordings; 40-class benchmark. |
| [GSL 20](https://www.sign-lang.uni-hamburg.de/lr/compendium/) | Greek Sign Language | Older small vocabulary dataset; original access route may be unavailable. |
| [PSL 101](http://vision.kia.prz.edu.pl/) | Polish Sign Language | Legacy entry with incomplete class, signer, and sample metadata. |
| [Purdue ASL](http://www2.ece.ohio-state.edu/~aleix/ASLdatabase.htm) | ASL | Legacy video collection; access details should be confirmed. |
| [CUNY ASL Corpus for Animation](https://facundoq.github.io/unlp/sign_language_datasets/latlab.cs.qc.cuny.edu/corpus) | ASL | Animation-oriented linguistic resource; check the exact data format. |
| [SignsWorld Atlas](https://www.sciencedirect.com/science/article/pii/S1319157814000548) | Arabic sign resources | Older benchmark; metadata and availability need re-checking. |
| [BosphorusSign](https://www.cmpe.boun.edu.tr/pilab/BosphorusSign/home_en.html) | Turkish Sign Language | Historical resource; verify access and current project status. |
| [IIITA-ROBITA](https://robita.iiita.ac.in/dataset.php) | Indian Sign Language | Legacy isolated-sign database; older metadata is incomplete. |

### Resources intentionally excluded from the core catalogue

Generic hand-gesture datasets, action-recognition datasets, face datasets, and audio-visual speech/lip-reading corpora are not sign-language datasets merely because they contain hands, faces, or human movement. They can be useful auxiliary resources, but should be labelled as such and not mixed into sign-language benchmark comparisons.

---

## Choosing a dataset

Use the following checklist before selecting a dataset or comparing published results:

1. **Language identity:** identify the signed language and regional variety. ASL, BSL, DGS, CSL, ISL (Indian), ISL (Irish), LSA, MoSL, and other signed languages are not interchangeable.
2. **Task fit:** distinguish isolated sign recognition, continuous recognition, translation, fingerspelling, sign spotting, lexical retrieval, and sign production.
3. **Annotation fit:** check whether the resource provides glosses, spoken-language translations, temporal boundaries, facial/non-manual annotations, pose, depth, or 3D meshes.
4. **Signer diversity:** record signer count, demographic coverage, signing experience, handedness, and whether the test signers are unseen during training.
5. **Domain diversity:** inspect camera angle, lighting, background, clothing, recording setup, region, genre, and whether the corpus is studio, broadcast, classroom, or in-the-wild.
6. **Leakage risk:** check repeated phrases, duplicate clips, overlapping source videos, and signer overlap across train/validation/test splits.
7. **Versioning:** pin a release, download date, annotation version, and checksum where available.
8. **Rights:** verify rights for raw video, derived pose data, annotations, redistribution, commercial use, and model training separately.
9. **Representativeness:** do not generalise from a small vocabulary, one signer, one dialect, or a narrow domain to an entire signed language.
10. **Community review:** involve Deaf signers and relevant language experts in annotation validation and evaluation design.

## Dataset documentation checklist

For every new entry, document as many of these fields as the source makes available:

| Field | What to record |
|---|---|
| Identity | Dataset name, acronym, version, year, DOI, and canonical project page |
| Language | Signed language, regional variety, country/region, and spoken-language translation pair |
| Task | ISLR, CSLR, SLT, fingerspelling, segmentation, retrieval, production, or linguistic corpus |
| Domain | Conversation, news, weather, education, dictionary, studio, in-the-wild, or other |
| Scale | Hours, clips, sentences, tokens, classes, signers, and annotation counts |
| Modalities | RGB, multi-view, depth, audio, pose, face, hands, body, mesh, or text |
| Annotation | Gloss, translation, temporal boundaries, phonology, non-manual features, signer IDs, or metadata |
| Collection | Recording setup, camera properties, prompts, elicitation protocol, and collection period |
| Splits | Official train/validation/test split and signer/source independence |
| Access | Public download, application, agreement, video IDs, or contact-author process |
| Rights | Licence for each component: video, annotations, pose, derived data, and code |
| Ethics | Consent, data governance, privacy restrictions, and permitted research uses |
| Reproducibility | Preprocessing, checksums, evaluation scripts, and baseline references |
| Limitations | Known bias, missing modalities, low signer diversity, weak labels, and domain constraints |

The [ACL 2026 Sign-Language Datasheet paper](https://aclanthology.org/2026.acl-long.1928/) proposes a 24-field documentation framework. Use the paper's original schema when implementing that datasheet; the checklist above is a practical summary for catalogue contributions, not a replacement for the published schema.

## Licensing, consent, and responsible use

- **Publicly accessible does not mean unrestricted.** A public link does not grant permission to redistribute videos, train commercial models, or use data outside the stated purpose.
- **Check each component separately.** Video, annotations, pose/keypoints, meshes, translations, and code may have different licences.
- **Respect source-platform terms.** For datasets built from online videos, the release may provide IDs and annotations rather than the videos themselves.
- **Do not remove provenance.** Cite the dataset paper, original maintainers, release version, and any source corpus used to create derived data.
- **Protect signer privacy.** Faces, bodies, and motion patterns can be identifying. Follow consent, retention, access, and re-identification restrictions.
- **Avoid misleading language claims.** A dataset collected from a small group of volunteers is not automatically representative of every regional community using a named language.
- **Include Deaf expertise.** Deaf signers and language experts should be involved in collection design, annotation, validation, and evaluation, with appropriate compensation.

## How to contribute

Contributions are welcome: new datasets, updated access information, corrected statistics, missing languages, new releases, and verified licensing details.

### Before opening a pull request

- Prefer the original dataset page, paper, DOI, or institutional repository over secondary blog posts.
- Confirm that the resource contains signed-language data or clearly label it as an auxiliary hand-pose/gesture resource.
- Do not infer sample counts, signers, licences, or download permissions from a paper title.
- Add a release/version date where possible.
- Report whether the resource is open, restricted, derived, synthetic, or ID-only.
- Keep one canonical entry per dataset; list aliases and versions in the same entry.
- If a link is broken, open an issue with the dataset name and the last known source.

### Suggested contribution format

```markdown
| [Dataset name](official-url) | Language; task | Hours/clips/classes/signers; modalities; annotations | Access status; licence; key limitations |
```

For a fuller entry:

```markdown
- **Dataset name** (Year, version)
  - Signed language(s):
  - Task(s):
  - Scale:
  - Modalities and annotations:
  - Official data page:
  - Paper / DOI:
  - Access and licence:
  - Official split / evaluation:
  - Known limitations:
  - Last checked:
```

Please update the **Last reviewed** date only after checking the relevant source pages. Corrections to access conditions and licensing are especially valuable.

## Citation

If you use this catalogue, please cite the original dataset papers and resource maintainers for every dataset used. A citation to this index does not replace the original dataset citation.

```bibtex
@misc{sign_language_datasets_catalogue,
  title        = {Sign Language Datasets: A Curated Catalogue},
  author       = {Alexey Prikhodko},
  year         = {2026},
  howpublished = {\url{https://github.com/yayayru/sign-lanuage-datasets}}
}
```

The repository's own content is distributed under the licence in [LICENSE](LICENSE). Third-party datasets, videos, papers, annotations, and linked resources retain their own licences and terms.

---

If this catalogue helps you find the right data faster, consider giving it a ⭐, sharing it with your research group, and contributing a verified dataset entry. The most useful contributions improve coverage, accuracy, provenance, and reproducibility.
