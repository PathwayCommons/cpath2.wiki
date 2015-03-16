## Goal ##
Convert and import more pathway data into PC2.

## Details ##
  * list and prioritize new pathway data sources.
  * build and run a cPath2 instance using all previous and selected new data sources.
  * decide on which data to include into next PC2 release.
  * [promised](https://drive.google.com/file/d/0B4o7lCvbgJ1zd0lCY2dDSzc4UnpXMl9HRVR6TEVIbHFack9F/view?usp=sharing) (see the 1st year);
  * [Arman's list](https://docs.google.com/spreadsheets/d/1Vs-LNlE6mjhwtzNfeSvn7KBqbofSkzKWYs_KflN00m4/edit?usp=sharing) (GSoC projects), plus translated KEGG hsa`*` files;
  * [issue #193](https://code.google.com/p/pathway-commons/issues/detail?id=#193) (fix, if possible in the original data);
  * create one ticket per data source on the issue tracker;
  * convince data providers to release the BioPAX data officially (we'd share our code, consult, etc.; update: we've already added about the benefits of exporting BioPAX for data providers to [our F.A.Q.](http://pathwaycommons.org/#faq));

We've got the following (all - human data only):
  1. CTD,
  1. RECON 2,
  1. Small Molecule Pathway Database,
  1. miRTarBase,
  1. DrugBank,
  1. Navicell,
  1. IntAct Complex (human data are already in PC2 v5, v6; there is a special option in the new psimi-converter to generate Complexes instead of MIs),
  1. MSigDB (in fact only TRANSFAC)
  1. We'd also try KEGG (converted to BioPAX by Andreas D., Clemens W., BioModels),
  1. PharmGKB?
  1. SPIKE?

Communicate with providers of selected data to figure out how data distribution and maintenance will work.
See: "What are the benefits of exporting BioPAX formatted data for data providers?" question in our FAQ at http://www.pathwaycommons.org/about/

See [the PC2 v7 test instance](http://pathwaycommons.baderlab.org/) (mid December 2014).
This includes, in addition to PC2 v6 data, the following: CTD, RECON\_X, miRTarBase, DrugBank, !MSigDB (TRANSFAC), KEGG (`*.hsa` files),

End: January 2015.
