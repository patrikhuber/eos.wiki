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

In the `fit-model` app, the edge fitting is just used to fit the occluding face contour to the ibug contour landmarks. However, the edge fitting is very general, and can be used to fit to edges from an edge detector (e.g. Canny edges). In fact this is how it is used in the original paper.

To achieve this in eos, the `fitting::find_occluding_edge_correspondences()` function just has to be called with a list of edges, instead of the landmarks. For example like so:

```
Mat edge_image;
double canny_thresh = 150.0;
cv::Canny(image, edge_image, canny_thresh*0.4, canny_thresh);
vector<cv::Point> image_edges;
cv::findNonZero(edge_image, image_edges);
vector<Eigen::Vector2f> image_edges_; // Need to convert these points to Eigen::Vector2f
std::for_each(begin(image_edges), end(image_edges), [&image_edges_](auto&& p) { image_edges_.push_back({ p.x, p.y }); });
auto mesh = morphable_model.get_mean();
auto edge_correspondences = fitting::find_occluding_edge_correspondences(mesh, edge_topology, rendering_params, image_edges_);
```

This will return a list of edge correspondences that can then be added to the landmark correspondences in the subsequent fitting.