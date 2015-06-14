# Step 0: basic app setup

## Launching the development environment

We'll begin this first step by barely using Reagent at all.

Run this command:
    git checkout -f step-0

Now to start a local server, run:

    lein figwheel

This uses the Figwheel Leiningen plugin to start a build process that:
 * compiles your ClojureScript files into JavaScript output,
 * starts a local Clojure web server to serve the appropriate files, 
 * watch your source files for changes, 
 * and start a ClojureScript REPL.

If everything went well, you can now navigate to [http://localhost:3447](http://localhost:3447) to see the running application. You should see a white page with a minimalistic "Nothing here yet!" message on it.

Now go back to your terminal, where you should now see a ClojureScript REPL prompt:

    cljs.user=>

Let's try and use the ClojureScript REPL to print a message in the browser console. Type in:
    
    (println "Can you read me?")
Now go back to your browser tab, and open the browser console. You should your message as a log in the console.

## Source code overview

In order to provide you with a productive development environment, this initial project setup is quite big, and you're not at all expected to understand all of it. Let's do a quick tour of the parts that are most relevant to you:

* `project.clj` : this file centralizes the project configuration, including dependencies, environment, profiles, build, etc. In this tutorial, we're only interested in the dependencies. You can see the `:dependencies` clause declares dependencies to the Clojure language, a handful of Clojure libraries to set up the web server, and some client-side dependencies (the BootStrap CSS library, the React Javascript library, and Reagent, which is a ClojureScript library).
* `src/clj/reagent_phonecat/handler.clj` : among other things, this namespaces defines the content of the (single!) HTML page that will be served for our app. Note that instead of HTML markup, it is coded with [Hiccup](https://github.com/weavejester/hiccup), a Clojure templating DSL which from which inspired Reagent.
* `src/cljs/reagent_phonecat/core.cljs` : this is our ClojureScript source code, and this is where we'll be coding for the rest of this tutorial. 