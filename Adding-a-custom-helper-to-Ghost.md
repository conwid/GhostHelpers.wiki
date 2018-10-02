# Adding a custom helper to your Ghost blog

Here are the steps required to register a custom Handlerbars helper in your Ghost blog.

> Note that this is all based on my experience and some blog posts that I read and NOT on official documentation. Please be careful, always create backups and use any of these information at your own risk.

> This tutorial is here only to show you how to setup a custom helper. On creating custom helpers, please read [my blog post on the subject]().

1. Navigate to the [_core/server/helpers_](https://github.com/TryGhost/Ghost/tree/master/core/server/helpers) folder. Copy the helper file into this folder.
2. Navigate back to the Ghost root folder to install all the dependencies your custom helper might use. Ghost uses yarn, so you'll have to issue _yarn add packagename_ command, while in this folder.
3. Navigate back to the [_core/server/helpers_](https://github.com/TryGhost/Ghost/tree/master/core/server/helpers) folder and open the [_index.js_](https://github.com/TryGhost/Ghost/blob/master/core/server/helpers/index.js) file in this folder. This is where you have to register the helper. If you look at the file structure, you can probably guess the couple of lines you need to add yourself.
4. First, you have to require the helper file in the [_index.js_](https://github.com/TryGhost/Ghost/blob/master/core/server/helpers/index.js). Simply add it to the first section of the file like this: _coreHelpers.top = require('./top');_ Be sure to correctly reference the file that you have copied into this folder in step 1.
5. In the next section of the file, register the helper inside the _registerAllCoreHelpers()_ function. If the helper is a synchronous helper, use the _registerThemeHelper()_ function. If the helper is an asynchronous helper, use the _registerAsyncThemeHelper()_ function. The first parameter is the name of the helper, the second parameter is the object that you assigned the module in step 4.
6. You're not done yet &mdash; you have to make Ghost aware of this new helper, otherwise you might get an error message whenever Ghost is started up that says that your templates contain invalid helpers. Go to your node_modules folder and find gscan (this is the component that is responsible for validating the themes). Inside the [_libs/specs/v1.js_](https://github.com/TryGhost/gscan/blob/master/lib/specs/v1.js) file you'll find the declaration of the _knownHelpers_ array somewhere at the beginning of the file. Simply add your helper's name to the array and you're done.

> Note that the modifications you make to both Ghost core and the downloaded gscan module might be overridden when you do an update. I suggest you create your own fork of Ghost, modify the files inside that and then publish from your fork (in case there are updates, you can simply merge those into your fork without losing your changes). You can use [patch-package](https://www.npmjs.com/package/patch-package) to modify gscan automatically on deploys.