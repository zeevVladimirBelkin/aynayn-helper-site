# Full Sanskrit sandhi index

`sanskrit-sandhi-full.json.gz` contains an AynAyn index of 609,219 unique Devanagari spellings and their Sanskrit sandhi analyses. The JSON records alternative splits and their counts and includes separate Vedic and classical ranking models. The export converts the source forms to Devanagari, extracts annotated word and compound divisions, and consolidates recurring analyses across the sources.

This derived dataset is distributed under [Creative Commons Attribution-ShareAlike 4.0 International](LICENSE-CC-BY-SA-4.0.txt). The sources below identify the original authors and the licenses of their contributions.

- Oliver Hellwig, *Digital Corpus of Sanskrit* (2010–2024), CC BY 4.0. The full index uses the DCS CoNLL-U annotations at commit `04e0778` packaged in the [DCS CoNLL-U archive v1.0.0](https://github.com/tokushige-koyasan/dcs-corpus/releases/tag/v1.0.0). [Original DCS annotations](https://github.com/OliverHellwig/sanskrit/tree/04e0778d3dc971030229179e25eea043d06ff397/dcs/data/conllu/files)
- Oliver Hellwig, Heinrich Hettrich, Ashutosh Modi and Manfred Pinkal, *Morpho-lexical analysis of the Rigveda*, CC BY 4.0. [Rigveda annotations](https://github.com/sanskrit-texts/rigveda/tree/master/morpho-lexical)
- Salvatore Scarlata, Elia Ackermann, Oliver Hellwig, Erica Biagetti, Paul Widmer and Sven Sellmer, *UD Sanskrit Vedic r2.18*, CC BY-SA 4.0. [UD Sanskrit Vedic](https://github.com/UniversalDependencies/UD_Sanskrit-Vedic/tree/r2.18)
- Puneet Dwivedi, Daniel Zeman and Erica Biagetti, *UD Sanskrit UFAL r2.18*, CC BY-SA 4.0. [UD Sanskrit UFAL](https://github.com/UniversalDependencies/UD_Sanskrit-UFAL/tree/r2.18)

The classical ranking model also uses the first five sections of the DCS *Hitopadeśa* annotations at commit `8aeed5a`. The reviewed forms from Ṛgveda 1.1.1 were checked against its DCS annotation and the GRETIL Padapāṭha. [Hitopadeśa annotations](https://github.com/OliverHellwig/sanskrit/tree/8aeed5a1343d0e48b64eb32af8c00e8c6eb29359/dcs/data/conllu/files/Hitopade%C5%9Ba) · [Ṛgveda annotation](https://github.com/OliverHellwig/sanskrit/blob/8aeed5a1343d0e48b64eb32af8c00e8c6eb29359/dcs/data/conllu/files/%E1%B9%9Agveda/%E1%B9%9Agveda-0000-%E1%B9%9AV%2C%201%2C%201-9981.conllu) · [GRETIL Padapāṭha](https://gretil.sub.uni-goettingen.de/gretil/1_sanskr/1_veda/1_sam/1_rv/rvpp_01u.htm)

[CC BY 4.0 license text](LICENSE-CC-BY-4.0.txt)
