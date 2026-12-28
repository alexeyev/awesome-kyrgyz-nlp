# Awesome Kyrgyz NLP [![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)

A curated list of awesome Kyrgyz language processing software, models and datasets. Inspired by [awesome-ML](https://github.com/josephmisiti/awesome-machine-learning). 

The main focus is on **open source** tools, **downloadable** data and research **papers with code**.

If you want to contribute to this list (please do), send me a pull request.
Also, a listed repository should be tagged as deprecated if:

* Repository's owners explicitly say that "this library is not maintained".
* Not committed to for a long time (2~3 years).

Here `[DEPRECATED]` flags repository maintenance. A dated repository may still contain useful data or weights.

## Table of Contents
<!-- MarkdownTOC depth=3 -->
- [Awesome Kyrgyz NLP](#awesome-kyrgyz-nlp)
  - [Table of Contents](#table-of-contents)
  - [Datasets](#data)
  - [Pretrained models](#pretrained-models)
  - [Methods/Software](#software)
      - [Morphology](#morphology-s)
      - [Hate Speech detection](#hate-speech)
      - [Spelling and orthography](#spelling)
      - [Other](#other)
  - [Online Demos](#demos)
  - [Miscellaneous](#misc)
  - [Contributions to this list](#contributions)
<!-- /MarkdownTOC -->

<a name="data"></a>
## Datasets

#### Corpora

* [Manas-UdS](https://fedora.clarin-d.uni-saarland.de/kyrgyz/index.html): 1.2M words, 84 literary texts, 5 genres: novel, novelette, epic, minor epic, and fairy tale; lemmata, PoS tags, rich per-text metadata
* [kyWaC](https://www.sketchengine.eu/kywac-kyrgyz-corpus/): Kyrgyz corpus from the web, 19M words, Jan 2012 [not open]
* [Kyrgyz in Leipzig Corpora Collection](https://wortschatz-leipzig.de/en/download/kir): Community data / Newscrawl (1M sentences) / Wikipedia (300K sentences)
* [Kyrgyz News Corpus](https://huggingface.co/datasets/the-cramer-project/Kyrgyz_News_Corpus): 256,364 news items with source information. CC BY-NC 4.0
* [KyrText](https://huggingface.co/datasets/tchubakov/kyrtext): 2,334,281 rows of Kyrgyz text across the two splits. The [paper](https://aclanthology.org/2026.loreslm-1.39/) reports 680.5M words and specifies research use. [Pretraining and fine-tuning notebooks](https://github.com/tilekchubakov/kyrtext)
* [HPLT 3.0](https://huggingface.co/datasets/HPLT/HPLT3.0): about 1.49M Kyrgyz web documents. [Kyrgyz shard list](https://data.hplt-project.org/three/sorted/kir_Cyrl.map)
* [FineWeb2](https://huggingface.co/datasets/HuggingFaceFW/fineweb-2/tree/main/data/kir_Cyrl): Kyrgyz web text with source URLs and language identification scores. Use the `kir_Cyrl` configuration

#### Raw text and frequency tables
* [Kyrgyz frequency tables](https://github.com/kyrgyz-nlp/text-analytics-kyrgyz-keyboard): word frequencies, character counts, bigrams, trigrams and stopwords in plain text, with Go scripts
  
#### Character recognition
* [Kyrgyz language hand-written letters (Kyrgyz MNIST)](https://github.com/Akyl-AI/kyrgyz_MNIST): hand-written Kyrgyz alphabet letters collection for machine learning applications; original images (a total of 80,213) have been transformed to 50x50 images, then to CSV format. CC BY-NC 4.0
* [TurkicOCR Cyrillic](https://huggingface.co/datasets/alenisaw/turkicocr-cyrillic): synthetic Kyrgyz and Kazakh document pages with text and layout annotations. CC BY 4.0

#### LLM Evaluation Data
* [KyrgyzLLM-Bench](https://huggingface.co/collections/TTimur/kyrgyzllm-bench): [KyrgyzMMLU](https://huggingface.co/datasets/TTimur/kyrgyzMMLU) (7,977 questions per dataset card, gated), [KyrgyzRC](https://huggingface.co/datasets/TTimur/kyrgyzRC) (400 test questions) and five translated tasks. [Evaluation scripts](https://github.com/golden-ratio/kyrgyzLLM_bench) and [upstream Lighteval tasks](https://github.com/huggingface/lighteval/blob/main/src/lighteval/tasks/multilingual/tasks/kyrgyz_eval.py).
* [KyEval](https://huggingface.co/datasets/BDigit/kyeval): 5,710 tasks written in Kyrgyz, including school olympiads and grammatical error correction, plus 6,417 translated tasks. [Scoring code](https://huggingface.co/datasets/BDigit/kyeval/tree/main/code) and [terms by source](https://huggingface.co/datasets/BDigit/kyeval/blob/main/LICENSE.md).
* [Belebele](https://huggingface.co/datasets/facebook/belebele/blob/main/data/kir_Cyrl.jsonl): 900 multiple-choice reading comprehension questions in Kyrgyz based on FLORES passages

#### Morphology &amp; Syntax
* [UD project comments](https://universaldependencies.org/tr/) on difficulties in Turkish language processing, might bring light to the question why parsing Kyrgyz is hard as well
* [UD Kyrgyz-KTMU](https://github.com/UniversalDependencies/UD_Kyrgyz-KTMU): 2,530 sentences in [UD 2.19](https://universaldependencies.org/treebanks/ky_ktmu/), mostly news headlines (1,308 train and 1,222 test)
* [UD Kyrgyz-TueCL](https://github.com/UniversalDependencies/UD_Kyrgyz-TueCL): 173 test sentences in [UD 2.19](https://universaldependencies.org/treebanks/ky_tuecl/), with translations and transliterations. The [168 glossed examples](https://huggingface.co/datasets/lowresource-igt/Kyrgyz_igt_dataset) are a subset of this treebank
* [UniMorph Kyrgyz](https://github.com/unimorph/kir): 5,544 verb-form rows from Alima Aytnatova’s conjugation handbook, annotated by Eleanor Chodroff. The file has 98 distinct lemma strings

#### Named Entity Recognition
* [WikiANN](https://huggingface.co/datasets/unimelb-nlp/wikiann/tree/main/ky): Kyrgyz named entity data, 100 examples in each of train, validation and test
* [KyrgyzNER](https://github.com/Akyl-AI/KyrgyzNER): 1,499 articles from 24.kg, 10,900 sentences and 39,075 entity-tagged tokens. The [released files](https://github.com/Akyl-AI/KyrgyzNER/tree/main/data) contain 16,819 `B-` tags and 25 observed entity types. [XLM-R checkpoint and label map](https://huggingface.co/TTimur/xlm-roberta-base-kyrgyzNER)

#### Text Classification
* [Kyrgyz Multi-Label News Classification](https://github.com/alexeyev/kyrgyz-multi-label-topic-classification): 964 training and 486 test articles after cleanup, with baseline code. The [AIST 2023 release](https://github.com/alexeyev/kyrgyz-multi-label-topic-classification/tree/aist-2023-version) has the original 1,000/500 split
* [SIB-200](https://huggingface.co/datasets/Davlan/sib200/tree/main/data/kir_Cyrl): 1,004 Kyrgyz sentences from FLORES labelled with seven topics

#### Sentence pairs and sentiment

* [Native Kyrgyz Sentiment](https://huggingface.co/datasets/bnqye/native-kyrgyz-sentiment) — reviews and film comments written in Kyrgyz. The authors report 1,072 scored examples from 1,250 double-annotated texts. CC BY-NC 4.0
* [Kyrgyz SST-2](https://huggingface.co/datasets/metinovadilet/kyrgyz-sst2), [MRPC](https://huggingface.co/datasets/metinovadilet/kyrgyz-mrpc) and [STS-B](https://huggingface.co/datasets/metinovadilet/kyrgyz-stsb): translated sentiment, paraphrase and similarity datasets for research. STS-B test scores are all `-1`. Use validation for scoring
* [KyrText downstream data](https://github.com/tilekchubakov/kyrtext/tree/main/data): translated PAWS-X and XNLI plus news topic classification

#### Summarization

* [XL-Sum](https://huggingface.co/datasets/csebuetnlp/xlsum/resolve/main/data/kyrgyz_XLSum_v2.0.tar.bz2): 3,266 Kyrgyz BBC articles with summaries (2,266 train, 500 validation, 500 test). CC BY-NC-SA 4.0
* [CrossSum](https://huggingface.co/datasets/csebuetnlp/CrossSum): cross-lingual summaries aligned from XL-Sum. The Kyrgyz–Russian and Russian–Kyrgyz directions each have 765 training, 95 validation and 95 test examples. CC BY-NC-SA 4.0

#### Spelling, normalization and punctuation

* [Misspelled-KG](https://huggingface.co/datasets/the-cramer-project/Misspelled-KG-dataset): synthetic spelling and punctuation errors in news text, with 2M training and 66,223 test rows. CC BY-NC 4.0.
* [Kyrgyz letter restoration](https://huggingface.co/datasets/murat/kyrgyz_sentences_with_incorrect_and_correct_umlaut_characters): paired sentences for restoring ө, ү, ң and ё. [Gemma-based model](https://huggingface.co/murat/kyrgyz_umlaut_corrector)
* [Kyrgyz text normalization](https://huggingface.co/datasets/Zarinaaa/kyrgyz-text-normalization): 20,000 noisy–clean training pairs and 1,000 human-verified test pairs; [code](https://github.com/Zarina33/Kyrgyz-Text-Normalization-Conference) and [mT5 model](https://huggingface.co/Zarinaaa/mt5-small-kyrgyz-normalization)
* [Punctuation restoration](https://huggingface.co/datasets/Zarinaaa/kyrgyz-punctuation-dataset): 14,028 original sentences and an augmented version with 2,000 extra questions. [Training and evaluation code](https://github.com/Zarina33/kyrgyz-punctuation-restoration) and [XLM-R model](https://huggingface.co/Zarinaaa/xlmr-kyrgyz-punctuation)

#### Word Similarity and Word Sense Disambiguation
* [HJ-Ky-0.1](https://arxiv.org/abs/2411.10724): the [evaluation repository](https://github.com/alexeyev/kyrgyz-embedding-evaluation) does not yet contain the annotated pairs; two [fastText models](https://zenodo.org/records/14544743) are available
* [kyrgyz-nlp/disambiguator](https://github.com/kyrgyz-nlp/disambiguator) project studies the ability of popular embedding models to select word senses based on the word hints (anchor words)

#### Instructions
* [Machine-Translated Alpaca](https://github.com/Akyl-AI/kyrgyz-alpaca): [Stanford Alpaca](https://github.com/tatsu-lab/stanford_alpaca) instructions translated into Kyrgyz using ChatGPT and Google Translate; research use only
* [Kakugo Kyrgyz](https://huggingface.co/datasets/ptrdvn/kakugo-kir): 39,900 synthetic conversation and translated instruction records; [model](https://huggingface.co/ptrdvn/kakugo-3B-kir), [code](https://github.com/Peter-Devine/kakugo)

#### Machine-readable dictionaries
* [Country names table](https://github.com/kyrgyz-nlp/country_names/blob/main/country_names_in_kyrgyz.tsv): Kyrgyz-Russian-English
* [KyrSpell](http://kyrgyzorfo.narod.ru/) — Kyrgyz orthographic thesaurus. **⚠️ License caveat:** the package's terms appear to prohibit unpacking/extracting its contents — review the license before doing so
* [Tatu Ylonen's enwiktionary-based dictionary](https://kaikki.org/dictionary/Kyrgyz/index.html) (also please see [the derived En-Ky Anki deck](https://ankiweb.net/shared/info/518863963) for language learners)
* [Structured Yudakhin sample](https://huggingface.co/datasets/murat/structured_yudakhin_ru_ky_small): 4,635 Russian–Kyrgyz dictionary records with text and structured JSON
* [Anadil Kyrgyz wordlists](https://huggingface.co/datasets/Anadilorg/Anadil_Kyrgyz_Wordlist): 33,471 Kyrgyz–Turkish and 11,284 Kyrgyz–English word pairs in CSV

#### Machine Translation
* [OLDI Seed](https://huggingface.co/datasets/openlanguagedata/oldi_seed/blob/main/seed/kir_Cyrl.jsonl): 6,193 Kyrgyz translations aligned by ID with the [English file](https://huggingface.co/datasets/openlanguagedata/oldi_seed/blob/main/seed/eng_Latn.jsonl). [Experiments](https://github.com/kyrgyz-nlp/oldi-dataset-experiments), [mini-dictionary](https://github.com/kyrgyz-nlp/oldi-dataset-experiments/blob/main/mini-dictionary.txt) and [WMT 2025 paper](https://aclanthology.org/2025.wmt-1.84/).
* **TurkLang-7**, 426,190 Kyrgyz-Russian pairs (not publicly available): [paper](https://ceur-ws.org/Vol-2780/paper8.pdf)
* **X-WMT** — 500 English–Kyrgyz pairs. [TIL repository](https://github.com/turkic-interlingua/til-mt) and [paper](https://aclanthology.org/2021.wmt-1.60/)
* [NLLB v1](https://object.pouta.csc.fi/OPUS-NLLB/v1/moses/en-ky.txt.zip): 21,360,637 English–Kyrgyz pairs (1.25 GB ZIP); check the language of the Kyrgyz side before use
* **GoURMET v2** — [14,498 English–Kyrgyz pairs](https://object.pouta.csc.fi/OPUS-GoURMET/v2/moses/en-ky.txt.zip) and [23,017 Kyrgyz–Russian pairs](https://object.pouta.csc.fi/OPUS-GoURMET/v2/moses/ky-ru.txt.zip)
* [FLORES+](https://huggingface.co/datasets/openlanguagedata/flores_plus): gated evaluation data under `kir_Cyrl`, with 997 `dev` and 1,012 `devtest` sentences
* [OPUS-100](https://huggingface.co/datasets/Helsinki-NLP/opus-100/tree/main/en-ky): English–Kyrgyz parallel data with 27,215 training, 2,000 validation and 2,000 test pairs; check upstream terms
* [LoResMT 2026 Russian–Kyrgyz data](https://huggingface.co/datasets/Novokshanov/ru-ky-synthetic-loresmt2026): 1,623,456 synthetic training pairs and 1,951 validation pairs. [Bidirectional mT0 model](https://huggingface.co/Novokshanov/ru-ky-mt0-loresmt2026). CC BY-NC 4.0.

#### Speech <a name="speech-data"></a>
* [Common Voice Scripted Speech 28.0, Kyrgyz](https://mozilladatacollective.com/datasets/cmxnvoh9g00b707o08t7ii7gc): read speech and transcripts from Mozilla Data Collective. [Earlier community mirror](https://huggingface.co/datasets/fsicoli/common_voice_22_0) (22.0)
* [CSLT ASR data](http://index.cslt.org/mediawiki/index.php/ASR-nsfc-data): 128h speech, 163 speakers (100m/63f), audio transcriptions, lexicon at the word level. License must be requested by emailing `shiying@cslt.org` or `lilt@cslt.org`; original Kyrgyz texts are not shared (only the phonetic transcription)
* [FLEURS](https://huggingface.co/datasets/google/fleurs/tree/main/data/ky_kg): Kyrgyz read speech with transcripts (`ky_kg`), 2,818 train, 422 validation and 977 test clips. CC BY 4.0
* [AkylAI STT Benchmark](https://huggingface.co/datasets/the-cramer-project/Akylai_STT_Benchmark): 2,700 audio records with raw and normalized transcripts and augmentation metadata
* [KSTU ASR-Verified](https://huggingface.co/datasets/kstunlp/kyrgyz-asr-verified-v1): 874 hours of **synthetic** Kyrgyz speech filtered by ASR agreement, with a character error rate for each clip. CC BY-NC-SA 4.0

<a name="pretrained-models"></a>
## Pretrained models

* [Polyglot morfessor](https://github.com/aboSamoor/polyglot/blob/master/docs/MorphologicalAnalysis.rst) —  pretrained [morfessor](http://www.cis.hut.fi/cis/projects/morpho/) model, number 6
* [fastText](https://fasttext.cc/docs/en/crawl-vectors.html) — 300-dimensional fastText vectors provided by the authors: [bin](https://dl.fbaipublicfiles.com/fasttext/vectors-crawl/cc.ky.300.bin.gz), [txt](https://dl.fbaipublicfiles.com/fasttext/vectors-crawl/cc.ky.300.vec.gz).
* [compressed fastText](https://github.com/avidale/compress-fasttext) — [fasttext-ky-mini](https://zenodo.org/record/4905385/files/fasttext-ky-mini?download=1) prepared by Liebl Bernhard in 2021.
* [fastText trained on Leipzig Corpora](https://zenodo.org/records/14544743) — best-performant 100/300-dimensional fastText vectors provided by the authors of the [HJ-Ky-0.1 paper](https://arxiv.org/pdf/2411.10724).
* [fastText from Kuriyozov et al.'2020](https://zenodo.org/records/3666697) — trained on SketchEngine's KyWaC
* [BERT-based NER](https://huggingface.co/murat/kyrgyz_language_NER) —  `bert-base-multilingual-cased` fine-tuned on Wikiann for NER on Kyrgyz. The author warns that this model is not usable and is built just as a proof of concept. Will be updated later.
* [Manas-GPT](https://github.com/janarosmonaliev/Manas-GPT/)  —  Janar Osmonaliev's fun personal project: training nanoGPT on Sayakbai Karalaev's version of Epic of Manas
* [kyrgyz-tokenizers-collection](https://huggingface.co/collections/metinovadilet/kyrgyz-tokenizers-collection-67bc7511855a6b996b94286c)  —  pre-trained subword tokenizers for Kyrgyz (by @metinovadilet)
* [KyrgyzBert](https://huggingface.co/metinovadilet/KyrgyzBert) — BERT (6 encoders, 8 heads, hidden dim 512) trained on Kyrgyz texts (data is not available) **from scratch**  (by @metinovadilet)
* [DFKI GloVe](https://huggingface.co/DFKI/glove-ky-cc100) — 300-dimensional Kyrgyz vectors trained on CC-100 and released in text and binary formats. CC BY-SA 4.0.
* [KyrgyzBert2](https://huggingface.co/metinovadilet/KyrgyzBert2) — a 98M-parameter ModernBERT-style encoder trained from scratch. Research release with [NER](https://huggingface.co/metinovadilet/KyrgyzBert2-ner), [MRPC](https://huggingface.co/metinovadilet/KyrgyzBert2-mrpc), [STS-B](https://huggingface.co/metinovadilet/KyrgyzBert2-stsb) and [SST-2](https://huggingface.co/metinovadilet/KyrgyzBert2-sst2) checkpoints
* [HPLT BERT for Kyrgyz](https://huggingface.co/HPLT/hplt_bert_base_ky) — monolingual LTG-BERT trained on HPLT 1.2 with its own tokenizer. [Training code](https://github.com/hplt-project/HPLT-WP4)
* [Goldfish](https://huggingface.co/goldfish-models/kir_cyrl_1000mb) — a Kyrgyz GPT-2 language model with [training code](https://github.com/tylerachang/goldfish) and smaller training corpus variants
* [Kyrgyz morphological tagger](https://huggingface.co/NurtilekAlibekov/kyrgyz-morph-tagger) — predicts lemmas, UPOS, XPOS and UD features. The weights and [Python package](https://pypi.org/project/kyrgyz-morph-tagger/) use PolyForm Noncommercial 1.0.0
* [Tesseract OCR](https://github.com/tesseract-ocr/tesseract) — Kyrgyz `kir.traineddata` for printed text in the [fast](https://github.com/tesseract-ocr/tessdata_fast/blob/main/kir.traineddata) and [best](https://github.com/tesseract-ocr/tessdata_best/blob/main/kir.traineddata) collections

#### Speech <a name="speech-models"></a>
* [AkylAI TTS Mini](https://huggingface.co/the-cramer-project/akylai-tts-mini) ([code](https://github.com/Akyl-AI/tts-mini)) — Matcha-TTS-based Kyrgyz text-to-speech model, trained on ~13h of speech / 7,000 samples; training scripts included.
* [TurkicTTS](https://github.com/IS2AI/TurkicTTS) — multilingual TTS by IS2AI covering ten Turkic languages including Kyrgyz; built on top of KazakhTTS2.
* [TurkicASR](https://github.com/IS2AI/TurkicASR) — multilingual speech recognition including Kyrgyz, with training and inference code and links to weights.
* [AkylAI STT Small](https://huggingface.co/the-cramer-project/AkylAI-STT-small) — Whisper fine-tuned for Kyrgyz ASR.
* [KaniTTS Kyrgyz](https://huggingface.co/nineninesix/kani-tts-400m-ky) ([code](https://github.com/nineninesix-ai/kani-tts)) — 400M-parameter Kyrgyz TTS model with two voices, `syimyk` and `elina`, by NineNineSix.
* [KaniTTS 2](https://huggingface.co/nineninesix/kani-tts-2-pt) ([code](https://github.com/nineninesix-ai/kani-tts-2)) — multilingual TTS supporting Kyrgyz, English and Spanish, with zero-shot voice cloning.
* [KSTU ASR](https://huggingface.co/kstunlp/kstu-asr) — Kyrgyz adaptation of MMS-1B with evaluation scripts. CC BY-NC-SA 4.0.
* [Silero TTS](https://github.com/snakers4/silero-models) — Kyrgyz voices `kir_0` in `v5_turkic` and `kir_nurgul` in `v5_cis_base`.

<a name="software"></a>
## Methods/Software

* [spaCy](https://github.com/explosion/spaCy/tree/master/spacy/lang/ky) basic support: tokenization, stopwords, `like_num`
* [stanza-ky](https://huggingface.co/stanfordnlp/stanza-ky) pipeline called 'ktmu'; use with care, seems to have a very suspicious brackets processing
* [TurkicNLP](https://github.com/turkic-nlp/turkicnlp) — Python toolkit with Kyrgyz-specific lexicons, tag mappings and support for multiple morphology backends
* [English–Kyrgyz Apertium](https://github.com/apertium/apertium-eng-kir) — bilingual dictionary, lexical selection and transfer rules for machine translation

#### Morphology <a name="morphology-s"></a>
* [Kyrgyz for Apertium](https://github.com/apertium/apertium-kir/): morphological analysis, tagging, generation and segmentation (`kir-seg`). The [Docker image](https://github.com/kyrgyz-nlp/apertium-kir-docker) defaults to segmentation. [DEPRECATED] [Older Python wrapper](https://github.com/apertium/apertium-python/).
* [DEPRECATED] [kymopl](https://github.com/denpatin/kymopl): Kyrgyz morphology in Prolog
* [kyrgyz](https://github.com/ramput-labs/kyrgyz): Python generator for the six cases of non-possessive Kyrgyz nouns, with vowel harmony and consonant assimilation

#### Hate Speech detection <a name="hate-speech"></a>
* [DEPRECATED] [Jupyter Notebook for hate speech detection](https://github.com/kyrgyz-nlp/hate-speech-examples)

#### Spelling and orthography <a name="spelling"></a>
* [DEPRECATED] [ӨҮҢизатор](https://github.com/kyrgyz-nlp/letter_replacer): a proof-of-concept letter-replacement Telegram bot demo, fixes incorrect usages of 'О', 'У', 'Н' ⇒ 'Ө', 'Ү', 'Ң'
* [kyrgyz-transliteration](https://github.com/ramput-labs/kyrgyz-transliteration) — Python library and CLI for Kyrgyz Cyrillic and ASCII Latin conversion; reverse conversion uses a dictionary for ambiguous letters

#### Other
* [DEPRECATED] [Tilchi](https://github.com/IncorexLLC/Tilchi) electronic Russian-Kyrgyz dictionary, open source desktop application
* [DEPRECATED] [Number-to-words conversion](https://github.com/AzamatSoodaev/number-to-words-kg) (JavaScript) by [@AzamatSoodaev](https://github.com/AzamatSoodaev)
* [DEPRECATED] [Number-to-words conversion](https://github.com/timursaurus/sandar) (TypeScript) by [@timursaurus](https://github.com/timursaurus)
* [DEPRECATED] [Telegram bot for Kyrgyz morphological analysis](https://github.com/sasha-kir/kyrgyz_parser) by [@sasha-kir](https://github.com/sasha-kir) based on [Apertium data for Kyrgyz](https://github.com/apertium/apertium-kir/)

<a name="demos"></a>
## Online Demos
* [Cyrillic-to-Latin online converter](https://www.transliteration.kpr.eu/ky/) based on [this resource](https://www.qyrgyz.com/post/kakoy-budet-kyrgyzskaya-latinitsa).

<a name="misc"></a>
## Miscellaneous
* Kyrgyz NLP bibliography: [kyrgyznlp.github.io](https://kyrgyznlp.github.io)
* [Turkic Interlingua](https://github.com/turkic-interlingua) community and [SIGTURK](https://github.com/sigturk/) (ACL Turkic languages special interest group)
* A useful [Apertium](https://wiki.apertium.org/wiki/Kyrgyz)'s list of tools and other resources
* Online dictionaries and other useful resources on [el-sozduk.kg](https://el-sozduk.kg/)
* [Turkic languages-related resources](http://ddi.itu.edu.tr/en/toolsandresources) compiled by Dr. Gülşen Eryiğit and her team at Istanbul Technical University 

## Contributions to this list <a name="contributions"></a>

[@golden-ratio](https://github.com/golden-ratio)
