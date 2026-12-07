# MGAL📊: A Multi-Granularity Multi-Language Long-Text Benchmark (AR/ZH/EN/FR/RU/ES)

## Overview

MGAL is a long-text benchmark built from official United Nations documents, spanning **six granularities** of tasks — word-level QA, sentence-level cloze, paragraph filling, document summarization, and cross-lingual translation — each paired across **six languages**: Arabic (AR), Chinese (ZH), English (EN), French (FR), Russian (RU), and Spanish (ES).


<p align="center">
  <img src="./overview.png" alt="MGAL Overview" width="100%">
</p>
<p align="center"><em>Overview of MGAL: (a) multilingual long-context documents, (b) multi-task suite, (c) granularity-aware tasks, and (d) evaluation & analysis.</em></p>

## Dataset Structure

| Task | Granularity | #Samples | Files |
|---|---|---|---|
| Single-Hop QA | word | 420 per language | `word/word_single_qa_{LANG}.jsonl` |
| Multi-Hop QA | word | 420 per language | `word/word_multi_qa_{LANG}.jsonl` |
| Cloze (completion) | sentence | 420 (AR subset: 412) | `sentence/` |
| Paragraph Filling | paragraph | 412 | `paragraph/` |
| Summarization | document | 420 | `document/` |
| Translation | pairwise | 420 (30 directed pairs) | `translation/` |

## Data Access

The full dataset is hosted on Google Drive: **[Download here](GOOGLE_DRIVE_LINK)**

(After downloading, the `sentence` archive is split into parts — merge them with `cat` before `gunzip`; the other archives decompress directly. All files are UTF-8 JSONL.)

## License

For research use. Source documents are official United Nations records.

## Citation

If you find MGAL useful in your research, please cite our paper:

```bibtex
@InProceedings{pmlr-v306-li26ib,
  title     = {{MGAL}: A Multilingual Granularity-Aware Long-Context Benchmark},
  author    = {Li, Chunhan and Xu, Chenglin and Zhang, Zongyang and Liu, Jiale and Rao, Zhuoxi and Jia, Xudong and He, Junxiu and Yang, Menglin and Gong, Wenjuan and Liu, Zhengzhe and Qin, Chengwei},
  booktitle = {Proceedings of the 43rd International Conference on Machine Learning},
  pages     = {71619--71657},
  year      = {2026},
  editor    = {Zhang, Tong and Dudik, Miroslav and Jaggi, Martin and Agarwal, Alekh and Li, Sharon and Schuurmans, Dale and Zhu, Jerry and Berkenkamp, Felix and Dong, Hanze and Bietti, Alberto},
  volume    = {306},
  series    = {Proceedings of Machine Learning Research},
  month     = {06--11 Jul},
  publisher = {PMLR},
  pdf       = {https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26ib/li26ib.pdf},
  url       = {https://proceedings.mlr.press/v306/li26ib.html}
}
```
