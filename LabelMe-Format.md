# LabelMe Format

LabelMe outputs/reads from a directory of images. Each image has a json file that accompanies it that stores
labels and annotations. For example, a directory might look like the following:

```
* image1.png
* image1.json
* image2.png
* image2.json
* image3.png
* image3.json
```

# JSON Objects

The structure of each JSON object that accompanies the image is the following:

```json
{
    "version": "4.5.0",
    "flags": "",
    "shapes": {
        "label": "my_lovely_box",
        "points": [
            [160, 120],
            [210, 190],
            [100,30],
            [32, 70]
        ],
        "shape_type": "polygon",
        "group_id": null,
        "flags": {}
    },
    "imagePath": "./image.jpeg",
    "imageData": "base64String",
    "imageHeight": 330,
    "imageWidth": 450
}
```

## Attribute Descriptions

* version:
    * Gives an information about Labelme version.
* flags:
  * ?
* shapes:
  * label:
    * Contains string label
  * points:
    * Array of points which contains x and y
  * shape_type:
    * Defines type of shape you made on image.
  * group_id:
    * Every label group has their unique color. This is for specifying label group. 
  * flags:
    * ?
* imagePath:
  * File path of image
* imageData:
  * Base64 encoded image
* imageHeight:
  * Pixel height of image
* imageWidth:
  * Pixel width of image
