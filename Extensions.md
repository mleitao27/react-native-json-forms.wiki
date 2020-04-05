# Extensions
Extensibility mechanisms allow users to add custom form elements.
## Usage
1 - Add the element to the element's array in the JSON file containing the form description. The **type** of the element must start with "ext:" followed by the element's name. The element can have as much props as wanted/necessary.
```
{
    "type": "ext:elementxyz",
    "prop1": "foo",
    "prop2": "bar",
     ...
}
```
2 - Create the JavaScript file imported as FormExtension in the parent component (as shown in [Home Page](https://github.com/mleitao27/react-native-json-forms/wiki/Home) example). This file must contain an array (**ext**) with all the new elements that the user want to introduce with the extension. The components with the element logic must be imported (**ElementXYZ**). Each array position must contain a **type** field with the element's identifier used in the JSON file and a **component** field that the points to the actual component.
```
import ElementXYZ from './ElementXYZ';

const ext = [
    {
        type: 'ext:elementxyz',
        component: ElementXYZ
    }
];

export default ext;
```