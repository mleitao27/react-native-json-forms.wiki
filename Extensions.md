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
2 - Create the file imported 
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