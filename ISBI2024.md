![image](https://github.com/ImagingDataCommons/IDC-Tutorials/releases/download/rsna2023/2023RSNA-DLL-IDC_header.png)

# National Cancer Institute Imaging Data Commons (IDC) as a resource to support transparency, reproducibility, and scalability in imaging AI

## Presenters
* Andrey Fedorov, PhD - Brigham and Women's Hospital / Harvard Medical School, Boston, USA
* Daniela Schacherer, MS - Fraunhofer MEVIS, Bremen, Germany

## Tutorial Date & Time
Thursday, May 30, 2024 13:00-14:30 Athens time

## Pre-course instructions

This session will include a mix of presentation mechanisms, including slide presentations, live demonstrations of the IDC website and related software, and Python notebooks using [Google Colaboratory](https://colab.research.google.com/) (Google Colab).

For the best educational experience, you must bring your own laptop computer, since the components that will be demonstrated are not optimized for tablet or smartphone devices. If you choose to experiment with the Python notebooks, you will also need a Google account (even if temporary) to access Colab.

## About IDC

[NCI Imaging Data Commons (IDC)](https://imaging.datacommons.cancer.gov) is a cloud-based environment containing publicly available cancer imaging data co-located with analysis and exploration tools and resources. IDC is a node within the broader [NCI Cancer Research Data Commons (CRDC)](https://datacommons.cancer.gov) infrastructure that provides secure access to a large, comprehensive, and expanding collection of cancer research data.

If this is the first time you hear about IDC, here are some highlights about what it has to offer:

* **>60 TB**: IDC contains radiology, brightfield (H&E) and fluorescence slide microscopy images, along with image-derived data (annotations, segmentations, quantitative measurements) and accompanying clinical data
* **free**: all of the data in IDC is publicly available: no registration, no access requests
* **commercial-friendly**: >95% of the data in IDC is covered by the permissive CC-BY license, which allows commercial reuse (small subset of data is covered by the CC-NC license); each file in IDC is tagged with the license to make it easier for you to understand and follow the rules
* **cloud-based**: all of the data in IDC is available from both Google and AWS public buckets: fast and free to download, no out-of-cloud egress fees
* **harmonized**: all of the images and image-derived data in IDC is harmonized into standard DICOM representation
  
You can learn more from our recent _RadioGraphics_ paper here:
> Fedorov, A., Longabaugh, W. J. R., Pot, D., Clunie, D. A., Pieper, S. D., Gibbs, D. L., Bridge, C., Herrmann, M. D., Homeyer, A., Lewis, R., Aerts, H. J. W., Krishnaswamy, D., Thiriveedhi, V. K., Ciausu, C., Schacherer, D. P., Bontempi, D., Pihl, T., Wagner, U., Farahani, K., Kim, E. & Kikinis, R. National Cancer Institute Imaging Data Commons: Toward Transparency, Reproducibility, and Scalability in Imaging Artificial Intelligence. RadioGraphics (2023). doi:[10.1148/rg.230180](https://doi.org/10.1148/rg.230180)

## Tutorial program

### 1. Introduction to IDC 

* [Presentation slides](https://docs.google.com/presentation/d/1yWIlXG_06RZaUftwhceNsgBmUmdiVqIfE2Uh4iYcSME/edit?usp=sharing) (slides will be shared publicly following the tutorial)

### 2. Hands-on demonstration of the IDC Portal

* IDC Portal: https://portal.imaging.datacommons.cancer.gov/explore/

### 3. Hands-on demonstration of the 3D Slicer IDC Browser extension

* SlicerIDCBrowser extension: https://github.com/ImagingDataCommons/SlicerIDCBrowser

### 4. Hands-on: Basics of interacting with IDC from Python

* [Getting started with IDC](https://github.com/ImagingDataCommons/IDC-Tutorials/blob/master/notebooks/getting_started/part2_searching_basics.ipynb) notebook
  * _Our new python package [`idc-index`](https://github.com/ImagingDataCommons/idc-index) makes basic IDC metadata searchable without requiring Google credentials!_

### 5. Hands-on: [Experimenting with MedSAM on real medical images](https://github.com/ImagingDataCommons/IDC-Tutorials/blob/master/notebooks/analysis/MedSAM_with_IDC.ipynb) notebook

### 6. Introduction to working with slide microscopy data in IDC

* [Presentation slides](https://docs.google.com/presentation/d/1Nw-NkuIPaAjjvJxXG6sdA_IabUBl7LZjquvTPZfPT_Y/edit?usp=sharing) (slides will be shared publicly following the tutorial)

### 7. Hands-on: [Experimenting with AI inference on slide microscopy data in IDC](https://github.com/ImagingDataCommons/IDC-Tutorials/blob/master/notebooks/labs/idc_isbi2024.ipynb) notebook

## Other relevant materials to explore on your own

* [IDC User Forum](https://discourse.canceridc.dev) is the place to ask any questions related to IDC, get help from IDC developers, and meet other IDC users!
* [Getting started with IDC](https://github.com/ImagingDataCommons/IDC-Tutorials/tree/master/notebooks/getting_started) tutorial series: unlike the notebook above, these notebooks rely on Google BigQuery; all of the prerequisites are free
* [Advanced topics](https://github.com/ImagingDataCommons/IDC-Tutorials/tree/master/notebooks/advanced_topics) tutorials: here you can learn how to search and combine clinical data with imaging metadata
* [Viewers deployment](https://github.com/ImagingDataCommons/IDC-Tutorials/tree/master/notebooks/viewers_deployment) tutorials: learn how to host your own instances of OHIF and Slim viewers and use them to visualize your own private data in Google Cloud
* [IDC Zenodo community](https://zenodo.org/communities/nci-idc): direct submissions of data to IDC are deposited to Zenodo to archive, provide citation, and generate the DOI to provide visibility and credit to the submitters
* [IDC publications](https://learn.canceridc.dev/publications): curated list of peer-reviewed manuscripts and preprints by the IDC team and external groups that utilized IDC in their research
* [MHub](https://mhub.ai/): a platform for Deep Learning models in medical imaging curated into a standardized and easy-to-use format. MHub-curated models are ready to be applied to the data in IDC in its native DICOM representation, and are accompanied by publicly available sample images. 
   * [How to use MHub with IDC](https://github.com/ImagingDataCommons/IDC-Tutorials/blob/master/notebooks/labs/idc_mhub_miccai23.ipynb) notebook

## Acknowledgments and disclaimers

* This project has been funded in whole or in part with Federal funds from the NCI, NIH, under task order no. HHSN26110071 under contract no. HHSN261201500003l.
* Free cloud hosting and out of cloud egress of IDC data are supported through the partnership with the respective public datasets programs of Google and Amazon Web Services.
* We are grateful to the Advanced Cyberinfrastructure Coordination Ecosystem (ACCESS) for the JetStream2 credits allocation.
* The views presented do not necessarily reflect the views or policies of the Department of Health and Human Services, nor does mention of trade names, commercial products, or organizations imply endorsement by the U.S. Government.


If you use IDC in your research, please give credits to IDC by citing the following publication:

> Fedorov, A., Longabaugh, W. J. R., Pot, D., Clunie, D. A., Pieper, S. D., Gibbs, D. L., Bridge, C., Herrmann, M. D., Homeyer, A., Lewis, R., Aerts, H. J. W., Krishnaswamy, D., Thiriveedhi, V. K., Ciausu, C., Schacherer, D. P., Bontempi, D., Pihl, T., Wagner, U., Farahani, K., Kim, E. & Kikinis, R. National Cancer Institute Imaging Data Commons: Toward Transparency, Reproducibility, and Scalability in Imaging Artificial Intelligence. RadioGraphics (2023). doi:[10.1148/rg.230180](https://doi.org/10.1148/rg.230180)
