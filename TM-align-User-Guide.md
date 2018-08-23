TM-align User Guide
==================
<!--- TOC START -->
Table of Contents
-----------------
- [Summary](#Summary)
- [Utilities](#Utilities)
  - [pdb2xyz](#pdb2xyz)
  - [xyz_sfetch](#xyz_sfetch)
- [License](#License)
- [Citation](#Citation)
<!--- TOC END -->

Summary
-------
[TM-align](https://zhanglab.ccmb.med.umich.edu/TM-align/) is pairwise protein structure alignment program. This C++ version implements a number of additional options not available in the original Fortran version, including the [fTM-align](http://yanglab.nankai.edu.cn/mTM-align/) algorithm (the ``-fast`` option), pairwise alignments between a large number of files (the ``-dir``, ``-dir1``, ``-dir2``, and ``-suffix`` option), alignment for each chain in multi-chain PDB files (the ``-ter``, and ``-split`` option), alternative input and output format (the ``-infmt1``, ``-infmt2``, and ``outfmt`` option), alignment for RNA/DNA, and emulation of [TM-score](https://zhanglab.ccmb.med.umich.edu/TM-score/) program. A full list of options are available by
```bash
TMalign -h
```

Utilities
---------
This package also comes with utility programs for converting and manipulating xyz format file specific for this TM-align package. They are:

### pdb2xyz
### xyz_sfetch

License
-------
This is a re-implementation of TM-align algorithm in C/C++. The code was
written by Jianyi Yang and later updated by Jianjie Wu at The Yang Zhang
lab, Department of Computational Medicine and Bioinformatics, University of
Michigan, 100 Washtenaw Avenue, Ann Arbor, MI 48109-2218. Please report bugs
and questions to zhng@umich.edu

DISCLAIMER: 
    Permission to use, copy, modify, and distribute this program for
    any purpose, with or without fee, is hereby granted, provided that
    the notices on the head, the reference information, and this
    copyright notice appear in all copies or substantial portions of
    the Software. It is provided "as is" without express or implied warranty.

Citation
--------
If you find TM-align useful in your research, please cite the first paper. Additionally, if you use "-fast" option for fast TM-align calculation, please cite the second paper.

1. Yang Zhang and Jeffrey Skolnick. "TM-align: a protein structure alignment algorithm based on the TM-score." Nucleic acids research 33.7 (2005): 2302-2309.
2. Runze Dong, Shuo Pan, Zhenling Peng, Yang Zhang, and Jianyi Yang. "mTM-align: a server for fast protein structure database search and multiple protein structure alignment." Nucleic acids research (2018).