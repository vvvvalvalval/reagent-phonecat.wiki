Our application works as is, but it's not very robust:
* It does not handle errors e.g when fetching data from the serve
* Because we didn't have any proper way of managing asynchrony, we complected data-fetching and state management in the `load-page-data!` function, which is not pure for that matter. That's not very Clojuresque.

In typical JavaScript applications, these concerns are adressed through the use of promises. We'll see how we can deal with this using the `core.async` library, which is currently more popular than promises in the Clojure community.

## Asynchronous control flow

If you don't know how core.async works, I recommend watching this [webinar](http://go.cognitect.com/core_async_webinar_recording).

We'll change our data-fetching and routing logic to work with `core.async` channels. For now, we'll keep ignoring the possibility of errors.

We'll use the `=channel-name=` naming convention to name core.async channels. 

As a first step, we'll define a small wrapper for `cljs-ajax` which returns a channel instead of working with callbacks :

```clojure
(ns reagent-phonecat.core
  (:require-macros [cljs.core.async.macros :refer [go go-loop]]])
  (:require [reagent.core :as rg]
            ;; ...
            [cljs.core.async :as a])
    )

(defn ajax-call "Accept a cljs-ajax request map, and returns a channel which will contain the response."
  [{:keys [method uri] :as opts}]
  (let [=resp= (a/chan)]
    (ajx/ajax-request (assoc opts
                        :handler (fn [[ok r :as data]]
                                   (if ok
                                     (a/put! =resp= r)
                                     (prn "AJAX Error" {:error r :request opts})
                                     ))
                        ))
    =resp=))

(def ajax-defaults "Basic options for the response format"
  {:format (ajx/json-request-format)
   :response-format (ajx/json-response-format {:keywords? true})})
``` 

Now let's use it to fetch the data of the various pages : 

```clojure
(defn fetch-phones-list []
  (ajax-call (assoc ajax-defaults 
               :method :get :uri "/phones/phones.json")))

(defn fetch-phone-details [phone-id]
  (ajax-call (assoc ajax-defaults
               :method :get :uri (str "/phones/" phone-id ".json"))))
```

What's nice with these functions is that they just fetch the data and put it in a channel, without altering your application state. 

Now we'll change our `load-page-data!` function to not have side-effects, but instead return a *function* that modifies the state (e.g with `clojure.core/swap!`) : 

```clojure
(defmulti load-page-data "Loads data for a page and returns a function with which to swap! the application state"
  (fn [page params] page))

(defmethod load-page-data :phones
  [_ _] (go
          (let [phones (a/<! (fetch-phones-list))]
            #(assoc % :phones phones)
            )))

(defmethod load-page-data :phone
  [_ {:keys [phone-id]}] (go
                           (let [phone-details (a/<! (fetch-phone-details phone-id))]
                             #(assoc-in % [:phone-by-id phone-id] phone-details))))

```

Since the function no longer has side effects, we renamed it from `load-page-data!` to `load-page-data`.

Now we'll change our routing logic. Our new requirements are : 
* If no route matches the new requested path, the path change is aborted, and we roll back to the previous path.
* When a new path is requested, we'll fetch the data for the new page, *wait* until we receive it, then change our application state.

We'll see that core.async communication primitives lets us write this logic in a very staighforward way : 

```clojure
(def h (History.))

(defn navigate-to! [routes nav]
  (.setToken h (nav-to-url routes nav)))

(def =path-changes= "A channel which will output the new value of the path when the URL changes"
  (a/chan (a/sliding-buffer 1) (comp (map (fn [event] (.-token event))) (dedupe))))

(defn hook-browser-navigation! "Watches the path in the URL and puts change events to the =path-changes= channel."
  []
  (doto h
    (events/listen
      EventType/NAVIGATE (fn [event] (a/put! =path-changes= event)))
    (.setEnabled true)))
  
(defn listen-to-paths-changes! "Listen to changes in the path, resolving the new page and fetching its data, or falling back to last page if an error occurred"
  [routes]
  (go (loop [last-path "/phones"] ;; the last page for which routing was successful, we'll fall back to it if something goes wrong.
        (when-let [next-path (a/<! =path-changes=)]
          (let [{:keys [page params] :as nav} (url-to-nav routes next-path)
                new-last-path (cond
                                (nil? page) (do (.replaceToken h last-path) ;; route does not exist, fall back to last page
                                                last-path)
                                :else (let [change-data (a/<! (load-page-data page params))]
                                        (swap! state change-data)
                                        (reset! navigational-state nav) ;; success, the data has loaded, we can set the navigational state to its new value
                                        next-path)
                                )]
            (recur new-last-path)
            )))))

;; ...

(defn init! []
  (hook-browser-navigation!)
  (listen-to-paths-changes! routes)
  (mount-root))

```

Let's debrief:

* the `listen-to-paths-changes!` starts a local process which listens for changes in the path
* the `hook-browser-navigation!` now only puts navigation events in the `=path-changes=` channel
* While fetching the data, we're *not* handling the new path changes. They are enqueued in `=path-changes=`. This can help us avoid concurrency issues, i.e 2 page changes interfering.
* Because `=path-changes=` uses a sliding buffer of size 1, if the user quickly changes the URL, we're always handling the most recent value.
* note that we have removed the `watch-nav-changes!` function.

We don't *have* to have these requirements on routing, but this lets us appreciate the power CSPs with core.async.

## Error management

Now let's start dealing with failure.

JavaScript (and ClojureScript) provides [Errors](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Error) to deal with failure, but they're essentially a synchronous mechanism, and they fall short when we want to do asynchronous control flow. This is why, for example, Promises implementation tend to provide *ad hoc* error management functionality like `.catch` and `.finally` methods.

What's very cool with CSPs is that they enable to write synchronous code which does asynchronous things. As a consequence, it's fairly easy to combine core.async with native Errors : 

* When something goes wrong, we catch or create an Error, and put in the channel we're writing to
* When reading from a channel, we inspect what comes out, and if it's an error we throw it

First we'll write some macro sugar to make the above more comfortable : 

**`src/clj/reagent_phonecat/core.clj`**:
```clojure
(ns reagent-phonecat.core)

(defmacro <? "Version of <! which throws Error that come out of the channel."
  [c]
  `(reagent-phonecat.core/throw-err (cljs.core.async/<! ~c)))

(defmacro err-or "If body throws an exception, catch it and return it" 
  [& body]
  `(try 
     ~@body
     (catch js/Error e# e#)))

(defmacro go-safe "'Safe' version of cljs.core.async/go which catches and returns exception which are thrown in its body"
  [& body]
  `(cljs.core.async.macros/go (reagent-phonecat.core/err-or ~@body)))
```

**`src/cljs/reagent_phonecat/core.cljs`**:
```clojure 
(defn throw-err "Accept a value and returns it, unless it is an Error, in which case it throws it."
  [v]
  (if (instance? js/Error v) (throw v) v))
```

Now let's use this to make our application code more robust. First, we'll redefine our data-fetching logic :

```clojure
(ns reagent-phonecat.core
  ;; ...
  (:require-macros [cljs.core.async.macros :refer [go go-loop]]
                   [reagent-phonecat.core :refer [<? go-safe spy]])
  ;; ...
  )

 ;; ... redefining ajax-call to account for errors:

(defn ajax-call "Accept a cljs-ajax request map, and returns a channel which will contain the response, or an Error if the response is an error."
  [{:keys [method uri] :as opts}]
  (let [=resp= (a/chan)]
    (ajx/ajax-request (assoc opts
                        :handler (fn [[ok r :as data]]
                                   (if ok
                                     (a/put! =resp= r)

                                     ;; HERE
                                     (a/put! =resp= (ex-info "AJAX error" {:request opts :response r}))
                                     ))
                        ))
    =resp=))

;; ... and load-page-data as well:

(defmulti load-page-data "Loads data for a page and returns a function with which to swap! the application state"
  (fn [page params] page))

(defmethod load-page-data :phones
  [_ _] (go-safe ;; LOOK HERE we use `go-safe` instead of `go`, and `<?` instead of `<!`
          (let [phones (<? (fetch-phones-list))]
            #(assoc % :phones phones)
            )))

(defmethod load-page-data :phone
  [_ {:keys [phone-id]}] (go-safe
                           (let [phone-details (<? (fetch-phone-details phone-id))]
                             #(assoc-in % [:phone-by-id phone-id] phone-details))))

```

Now all that's left to do is to catch and handle the Error in the routing logic :

```clojure
(defn listen-to-paths-changes! "Listen to changes in the path, resolving the new page and fetching its data, or falling back to last page if an error occurred"
  [routes]
  (go (loop [last-path "/phones"] ;; the last page for which routing was successful, we'll fall back to it if something goes wrong.
        (when-let [next-path (a/<! =path-changes=)]
          (let [{:keys [page params] :as nav} (url-to-nav routes next-path)
                new-last-path (cond
                                (nil? page) (do (.replaceToken h last-path) ;; route does not exist, fall back to last page
                                                last-path)
                                :else (try ;; LOOK HERE now we can use a try-catch
                                        (let [change-data (<? (load-page-data page params))] ;; LOOK HERE we use <? instead of <!
                                          (swap! state change-data)
                                          (reset! navigational-state nav) ;; success, the data has loaded, we can set the navigational state to its new value
                                          next-path)
                                        (catch js/Object err ;; an error occurred, abort page change
                                          (do (.replaceToken h last-path) ;; route does not exist, fall back to last page
                                              last-path)))
                                )]
            (recur new-last-path)
            )))))

```