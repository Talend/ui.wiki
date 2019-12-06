# Setup development environment

## Install tools

1. Go to the website
2. Download the nodeJS installer
3. Install it

| Tool | Website |
|---|---|
| NodeJS | https://nodejs.org/en/ |
| Git | https://git-scm.com/ |
| VSCode | https://code.visualstudio.com/ |

## Clone the repo

1. Open a terminal
2. Go to the wanted folder (example: `cd ./Document/workspace`)
3. Execute `git clone https://github.com/jsomsanith-tlnd/design-system.git`

## IDE

1. Open VSCode
2. Type `CMD + o` (open project), and select the `design-system` folder you just cloned

## Install dependencies

We need to install and build the code
1. Open a terminal in VSCode ``CMD + Shift + ` ``
2. Type `npm install` to install all needed dependencies

## Guide

### Run local 

1. Open a terminal in VSCode ``CMD + Shift + ` ``
2. To run the storybook: `npm run storybook`. The guideline is now served on http://localhost:6006/ 

### Create a new page

1. In `design-system > src > stories`, create a new folder with the name of your new component
2. Copy the `template` file into this folder
3. Rename it `<Component>.stories.mdx`
4. Follow to TODOs in the template

### Add an image

1. Create (if not already created), an `image` folder in your component folder
2. Drop your image in this folder
3. In `<Component>.stories.mdx` file, at the top, add 
```javascript
// change the var name
import myImageVarName from './images/<image_file_name>';
```
4. In the page, insert the following line where you want to add the image
```javascript
<img src={myImageVarName} alt="Insert alt text" />

// full width
<img src={myImageVarName} alt="Insert alt text" className="full" class="full" />
```

### Layout

You can insert layouts composed of rows and cols.

```javascript
import Layout from '../../src/Layout';

<Layout.Row>
	<Layout.Col centered="horizontal">
		<img src={firstImage} alt="My first image" />
	</Layout.Col>
	<Layout.Col>
		<img src={secondImage} alt="My second image" />
	</Layout.Col>
</Layout.Row>
```

You can center a col content with the `centered` attribute. It can have 3 values :
* horizontal
* vertival
* all