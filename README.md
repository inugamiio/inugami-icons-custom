# inugami-icons

[![NPM Version](https://img.shields.io/npm/v/inugami-icons.svg)](https://www.npmjs.com/package/inugami-icons)
[![License: GPLv3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)


## 📦 Installation


```bash
# resolve dependencies
yarn install 

# extract and generate icons from SVG file
yarn extract

# compile your icon libary
ng build custom-icons

# package your library
cd dist/custom-icons
npm pack
mv custom-icons-*.tgz custom-icons.tgz

# publish 
cd ../..
npm publish dist/custom-icons/custom-icons.tgz --access public 

```

## 🔧 Register your icon library in your project

```typescript
import {INUGAMI_DEFAULT_ICONS, InugamiIconsUtils} from 'inugami-icons';
import {CUSTOM_ICONS} from 'custom-icons';

// DEFAULT INUGAMI ICONS
InugamiIconsUtils.register(INUGAMI_DEFAULT_ICONS);
// YOURS ICONS
InugamiIconsUtils.register(CUSTOM_ICONS);

export const appConfig: ApplicationConfig = {
}
```

Now you can use your icons library in your angular html template: 
```html
<inu-icon icon="my-custom-icon" [size]="3"></inu-icon>
```

https://inugami.io/showcase/icons
