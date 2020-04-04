# Elements
In this page is explained how to use each element in the json file that defines the form. Each of these elements can be added to the elements array mentioned in the [Home Page](https://github.com/mleitao27/react-native-json-forms/wiki/Home).
## Core Elements (SurveyJS compatible)
### Boolean
```json
{
    "type": "boolean",
    "name": "boolean title",
    "labelTrue": "Yes",
    "labelFalse": "No"
}
```
### Checkbox
```json
{
    "type": "checkbox",
    "name": "checkbox title",
    "choices": [
        "item1",
        "item2",
        "item3",
        ...
    ]
}
```
### Dropdown
```json
{
    "type": "dropdown",
    "name": "dropdown title",
    "choices": [
        "item1",
        "item2",
        "item3",
        ...
    ]
}
```
### Expression
```json
{
    "type": "expression",
    "name": "expression title",
    "commentText": "Other (describe)"
}
```
### File
```json
{
    "type": "file",
    "name": "file title",
    "maxSize": 0
}
```
### Html
```json
{
    "type": "html",
    "name": "html title"
}
```
### Image
```json
{
    "type": "image",
    "name": "image title",
    "imageLink": "https://surveyjs.io/Content/Images/examples/image-picker/lion.jpg"
}
```
### Image Picker
```json
{
    "type": "imagepicker",
    "name": "question7",
    "choices": [
        {
            "value": "lion",
            "imageLink": "https://surveyjs.io/Content/Images/examples/image-picker/lion.jpg"
        },
        {
            "value": "giraffe",
            "imageLink": "https://surveyjs.io/Content/Images/examples/image-picker/giraffe.jpg"
        },
        ...
    ]
}
```
### Matrix Dropdown
```json
{
    "type": "dropdown",
    "name": "question4",
    "choices": [
        "item1",
        "item2",
        "item3",
        ...
    ]
}
```
### Matrix Dynamic
```json
{
    "type": "matrixdynamic",
    "name": "question15",
    "columns": [
        {
            "name": "Column 1"
        },
        {
            "name": "Column 2"
        },
        ...
    ],
    "choices": [
        1,
        2,
        3,
        ...
    ]
}
```
### Matrix
```json

```
### Multiple Text
```json

```
### Panel Dynamic
```json

```
### Panel
```json

```
### Radio
```json

```
### Rating
```json

```
### Text
```json

```
## Extra Elements
### Date Picker
```json

```
### Range
```json

```
### Time Picker
```json

```