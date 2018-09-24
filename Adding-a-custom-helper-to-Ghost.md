# Adding a custom helper to your Ghost blog

Here are the steps required to register a custom Handlerbars helper in your Ghost blog.

> Note that this is all based on my experience and some blog posts that I read and NOT on official documentation. Please be careful, always create backups and use any of these information at your own risk.

> This tutorial is here only to show you how to setup a custom helper. On creating custom helpers, please read [my blog post on the subject]().

1. Navigate to the [_core/server/helpers_](https://github.com/TryGhost/Ghost/tree/master/core/server/helpers) folder. Copy the helper file into this folder.
2. Navigate back to the [_core_](https://github.com/TryGhost/Ghost/tree/master/core) folder to install all the dependencies your custom helper might use. Ghost uses yarn, so you'll have to issue _yarn add packagename_ command, while in this folder.
3. Navigate back to the [_core/server/helpers_](https://github.com/TryGhost/Ghost/tree/master/core/server/helpers) folder and open the [_index.js_](https://github.com/TryGhost/Ghost/blob/master/core/server/helpers/index.js) file in this folder. This is where you have to register the helper. If you look at the file structure, you can probably guess the couple of lines you need to add yourself.
4. First, you have to require the helper file in the [_index.js_](https://github.com/TryGhost/Ghost/blob/master/core/server/helpers/index.js). Simply add it to the first section of the file like this: _coreHelpers.top = require('./top');_ Be sure to correctly reference the file that you have copied into this folder in step 1.
5. In the next section of the file, register the helper inside the _registerAllCoreHelpers()_ function. If the helper is a synchronous helper, use the _registerThemeHelper()_ function. If the helper is an asynchronous helper, use the _registerAsyncThemeHelper()_ function. The first parameter is the name of the helper, the second parameter is the object that you assigned the module in step 4.

When you're done, you can use the newly registered helper in your theme file. However, Ghost still doesn't recognize your helper as a valid helper when activating the theme. So you have to do one of the following:
* Edit your theme, but comment out the lines with your custom helper before uploading or activate the theme. Then inside the production environment, comment out the selected lines again.
* Edit gscan to recognize the helper. Go to your node_modules folder and find gscan. Inside the [_libs/specs/v1.js_](https://github.com/TryGhost/gscan/blob/master/lib/specs/v1.js) file you'll find the declaration of the _knownHelpers_ array somewhere at the beginning of the file. Simply add your helper's name to the array and you're done.

> Note that the modifications you make to both Ghost core and the downloaded gscan module might be overridden when you do an update. I suggest you create your own fork of Ghost, modify the files inside that and then publish from your fork (in case there are updates, you can simply merge those into your fork without losing your changes).