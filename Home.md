# react-native-json-forms
## Description
Tool to create forms in React Native from a JSON file containing the form description. This tool is compatible with forms created using [SurveyJS](https://surveyjs.io/) but contains some extra features and also allows extensions. Information about the elements can be found in the [Elements Page](https://github.com/mleitao27/react-native-json-forms/wiki/Elements) and information about extensions is in the [ExtensionsPage](https://github.com/mleitao27/react-native-json-forms/wiki/Extensions).
## Installation
```
$ npm install --save react-native-json-forms
```
## Usage
Bellow there is an example of usage of the **Form** component imported from the package. The **FormScreen** can be any application screen used as a parent component.
```javascript
// Import stuff from react and react-native
import React from 'react';
import { View } from 'react-native';
// Import the component from the package
import Form from 'react-native-json-forms';

// Import JSON file with the form
import data from './data.json';
// Import JS file with the extension
import FormExtension from './FormExtension';

// Parent component
const FormScreen = props => {
    // Handle form answer data
    const onSubmit = (data) => {
        console.log(data);
    };
    // Render component
    return (
        <View>
            <Form json={data} extension={FormExtension} onSubmit={onSubmit} />
        </View>
    );
};

export default FormScreen;
```
### Props
**json:**  passes a JSON file containing the description of the form structure and details.  
**extension:**  passes a JavaScript file containing the description of the extension elements that the user wants to implement.
**onSubmit:**  passes a function that receives an JavaScript object as argument containing the answer to the form.