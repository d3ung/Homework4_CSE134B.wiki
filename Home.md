### What is Gulp?
[Gulp](http://gulpjs.com/) is a task runner used to automate certain tasks to simplify both the development and building process. The code for these tasks can be found in the `gulp` folder in the project's root directory.

### Installation of node modules
Do the following steps in order:

1. If you don't have it, download and install Node.js in order to use `npm` [(documentation)](https://docs.npmjs.com/).
2. Go to the project's root directory.
3. In console, enter `npm install --global gulp` to install gulp globally.
4. In console, enter `npm install` to locally install the dependencies used to build the app (these dependencies are listed in [`package.json`](https://docs.npmjs.com/files/package.json) in the root directory).
  * Since the dependencies are installed _locally_, a new directory `node_modules` will be automatically created in the project's root directory. **Make sure you don't push this directory to github**!

### Gulp Tasks
To run a task, enter `gulp <task_name>` in the console.

| Task name             | Summary of task                                                   |                                                                
|-----------------------|-------------------------------------------------------------------|
| `clean`               | Remove `bundle` if it exists (doesn't do anything if you're currently in `bundle`).              |
| `concat:js`           | Concat all js files into `bundle.js` and move into `bundle`.      |
| `concat:css`          | Concat all css files into `bundle.css` and move into `bundle`.    |
| `minify:js`           | Minify `bundle.js`. If it doesn't exist then run `concat:js` first. |
| `minify:css`          | Minify `bundle.css`. If it doesn't exist then run `concat:css` first. |

### TODO
* remove extraneous jquery js files if any
* move relevant jquery-ui files into proper directories instead of root directory (its current place)
* make sure `concat:js` includes the above mentioned changes
* add concat:html and minify:html tasks
* add a task for image spriting (see [gulp.spritesmith](https://www.npmjs.com/package/gulp.spritesmith))
  * resize all images to the same size if necessary to make sprite sheets smaller and more organized
