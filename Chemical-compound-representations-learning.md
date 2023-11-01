Notes for chemical compound annotations

# Reading materials
## [InChi Wiki](https://en.wikipedia.org/wiki/International_Chemical_Identifier)
HIGHLIGHT: The InChIKey currently consists of three parts separated by hyphens, of 14, 10 and one character(s), respectively, like XXXXXXXXXXXXXX-YYYYYYYYFV-P. The first 14 characters result from a SHA-256 hash of the connectivity information (the main layer and /q sublayer of the charge layer) of the InChI. The second part consists of 10 characters resulting from a hash of the remaining layers of the InChI, a single character indicating the kind of InChIKey (S for standard and N for nonstandard), and a character indicating the version of InChI used (currently A for version 1.) Finally, the single character at the end indicates the [protonation](https://en.wikipedia.org/wiki/Protonation) of the core parent structure, corresponding to the /p sublayer of the charge layer (N for no protonation, O, P, ... if protons should be added and M, L, ... if they should be removed.)

**quick search can be done with the first 14 characters**


# Aromaticity and InChi (InChi Key)
Compounds with different aromaticity annotation have same InChi keys. 
- SMILES 1: Clc1ccc(C(NC(Cc2cc(O)nc3ccccc32)C(N4CC(CCC4)C5NCCCOC5)=O)=O)cc1
- SMILES 2: ClC1=CC=C(C(NC(C(N2CCCC(C3COCCCN3)C2)=O)CC4=CC(O)=NC5=CC=CC=C45)=O)C=C1
- InChi Key: KTSBUSCSUVBNPW-UHFFFAOYSA-N
- InChi 1: InChI=1S/C29H33ClN4O4/c30-22-10-8-19(9-11-22)28(36)33-25(15-21-16-27(35)32-24-7-2-1-6-23(21)24)29(37)34-13-3-5-20(17-34)26-18-38-14-4-12-31-26/h1-2,6-11,16,20,25-26,31H,3-5,12-15,17-18H2,(H,32,35)(H,33,36)
- InChi 2: InChI=1S/C29H33ClN4O4/c30-22-10-8-19(9-11-22)28(36)33-25(15-21-16-27(35)32-24-7-2-1-6-23(21)24)29(37)34-13-3-5-20(17-34)26-18-38-14-4-12-31-26/h1-2,6-11,16,20,25-26,31H,3-5,12-15,17-18H2,(H,32,35)(H,33,36)

![smiles1](https://github.com/Ohyeon5/scratch/assets/37698036/a219a1fa-4999-4eec-8920-f6f175cd67e7)
![smiles2](https://github.com/Ohyeon5/scratch/assets/37698036/2120044d-31cd-4af0-8d6b-24bf1911b494)

## Reference
> https://depth-first.com/articles/2020/02/10/a-comprehensive-treatment-of-aromaticity-in-the-smiles-language/

