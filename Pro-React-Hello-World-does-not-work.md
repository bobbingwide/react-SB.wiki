In order to get the **Hello World** example ( Chapter 1- Getting Started, pages 4-9 ) you have to

- Update the `package.json` file to use the latest versions of the `react`, `webpack` and `babel` packages.
- Update the `webpack.config.js` file
- Make minor changes to the `App.js` file 

For the first two, extract the code from https://github.com/pro-react/react-app-boilerplate.

For the source code you now need to import render from react-dom.
```
import React, { Component } from 'react';
import {render} from 'react-dom';

class Hello extends Component {
	render() {
		return (
			<h1>Hello Worldy</h1>
		);
	}
}

render( <Hello />, document.getElementById( 'root' ) ) ;
```

The examples in Chapters 2 and 3 were already correct.




