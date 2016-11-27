# Welcome to the eos wiki!

Here you can find some additional information of things that are not mentioned in the front-page [README.md](https://github.com/patrikhuber/eos).

Some example fitting results on the HELEN database, created with the `fit-model` example app:

| []() |  |  |
| :---: | :---: | :---: |
| <img src="https://github.com/patrikhuber/eos/wiki/images/helen-fitting-results/296961468_1.png" alt="HELEN fitting result" width="250px"> | <img src="https://github.com/patrikhuber/eos/wiki/images/helen-fitting-results/2978322154_1.png" alt="HELEN fitting result" width="250px"> | <img src="https://github.com/patrikhuber/eos/wiki/images/helen-fitting-results/2983130985_1.png" alt="HELEN fitting result" width="250px"> |
| <img src="https://github.com/patrikhuber/eos/wiki/images/helen-fitting-results/2985256877_1.png" alt="HELEN fitting result" width="250px"> | <img src="https://github.com/patrikhuber/eos/wiki/images/helen-fitting-results/2986046144_1.png" alt="HELEN fitting result" width="250px"> | <img src="https://github.com/patrikhuber/eos/wiki/images/helen-fitting-results/3051765471_2.png" alt="HELEN fitting result" width="250px"> |


### Using the library with the Basel Face Model (BFM)

If you want to use the [Basel Face Model](http://faces.cs.unibas.ch/bfm/main.php?nav=1-0&id=basel_face_model) with eos, you can convert it to the cereal format that eos uses using the following steps:

* Run [share/convert_bfm2009_to_raw_binary.m](https://github.com/patrikhuber/eos/blob/master/share/convert_bfm2009_to_raw_binary.m) in Matlab to convert the BFM Matlab file to a binary blob
* Run [utils/bfm-binary-to-cereal](https://github.com/patrikhuber/eos/blob/master/utils/bfm-binary-to-cereal.cpp) to convert this binary blob into the eos cereal model format.

### Using the edge fitting with Canny edges

To be added.