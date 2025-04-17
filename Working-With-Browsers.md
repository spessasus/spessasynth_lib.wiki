# Working with browsers

Since `spessasynth_lib` is a npm package, you need to do two things to make it work with browsers:
1. Bundle the code
2. Copy the processor

## Copying the processor
Well, that's straightforward.
Copy the `worklet_processor.min.js` from `spessasynth_lib/synthetizer/worklet_processor.min.js` to the destination
where the browsers can see it.
Make sure that the path set in `audioWorklet.addModule()` works correctly in the minified file!

## Bundling the code

> [!TIP]
> If you've worked with bundlers before, you can omit reading this.

For that, you will need a bundler like `webpack` or `esbuild`. For simplicity, I recommend the latter.
```shell
npm install esbuild -D
```

### Preparing the code
Example file (named `main.js` in this example)
```js
import {Synthetizer} from "spessasynth_lib";

console.log("yay, we have imported", Synthetizer);
```

### Bundling and minification
```shell
esbuild main.js --bundle --minify --sourcemap=linked --format=esm --platform=browser --outfile=main.min.js
```
This will produce an output file called `main.min.js` and `main.min.js.map` for debugging. Make sure to exclude the latter from production builds!

### Linking to HTMl
Link the minified file to your HTML script.

```html
<script src='main.min.js' type='module'></script>
```

That's it! It will work after that.
Make sure to run the esbuild command every time you make changes.