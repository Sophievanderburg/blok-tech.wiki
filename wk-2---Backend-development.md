# Week 2 -  research templating engines

| Pug           | Ejs           | Handlebars  |
| ------------- |-------------| -----------|
| ![Picture of wireframe](https://github.com/Sophievanderburg/blok-tech/wiki/images/wk2_be_syntaxpug.png)  | ![Picture of wireframe](https://github.com/Sophievanderburg/blok-tech/wiki/images/wk2_be_syntaxejs.png) | ![Picture of wireframe](https://github.com/Sophievanderburg/blok-tech/wiki/images/wk2_be_syntaxhbs.png) |
| // comment    | <%# comment %>| {{!- - comment - -}}|
|include partials/head.pug | <%- include('partials/footer') %>      | {{> myPartial }} |
|app.get('/', function (req, res) {res.render('index', { info })})|,, |,,|

I chose **ejs** for several reasons:
* The syntax of ejs is the most clear to me.
* I found more articles about ejs than the other two. From this I conclude that I can find more solutions for ejs problems than for the other two engines.
* The people I work with, use ejs. So when we work together this will be easier, because we use the same engine.

## Used sources
**Pug**
- https://www.linkedin.com/pulse/pugjs-basics-sondra-coffin/
- https://codingshala.com/pug-tutorial/

**EJS**
- https://medium.com/@atingenkay/getting-started-with-ejs-28fe4a693e53
- https://www.digitalocean.com/community/tutorials/how-to-use-ejs-to-template-your-node-application
- https://stackoverflow.com/questions/53025160/how-ejs-template-is-loaded-on-browser-how-frontend-interact-with-backend
- https://www.youtube.com/watch?v=RgAseumFyg8

**Handlebars**
- https://handlebarsjs.com/installation/
- https://www.geeksforgeeks.org/how-to-setup-handlebars-view-engine-in-node-js/