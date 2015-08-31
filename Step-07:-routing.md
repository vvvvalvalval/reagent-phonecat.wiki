Although we are technically writing a Single Page App, we want to give our users the experience of having several pages across which they can navigate. What's more, we have the requirement that the page the users is currently seeing is reflected the URL, to leverage the browsers navigational features (i.e the view stays the same when you reload the tab, you can use the history, etc.). This is a classic requirement of SPAs, which is called ***routing***.

## How does routing work ?

There are 2 aspects to it:

1. Our application must have some 'navigational state', e.g state that says 'this is the page we're currently viewing'
2. This navigational state is kept in sync with the URL of the browser tab.

Let's start with part 1.

## Having multiple pages

There will be 2 'pages' in our app:
- a 'phones list' page, which we've already done.
- a 'phone details' page.

First, let's update our state atom to account for navigational state:

```clojure
(defonce state
  (rg/atom {:phones []
            :search ""
            :order-prop :name
            
            :navigation {:page :phones ;; can be any one of #{:phones :phone}
                         :params {}}
            }))

(def navigational-state (rg/cursor state [:navigation]))
```

While we were at it, we put it in a cursor.

We define each of our pages with a Reagent component. We'll put what we wrote in the previous step inside a `<phones-list-page>` component, and we'll make a minimalistic `<phone-page>` component for the phone page: 

```clojure
(require '[bidi.bidi :as b :include-macros true]) 

(defn <phones-list-page> []
  (let [{:keys [phones search]} @state]
    [:div.row
     [:div.col-md-2
      [<search-cpnt> search]
      [:br]
      "Sort by:"
      [<order-prop-select>]]
     [:div.col-md-8 [<phones-list> phones search @order-prop-state]]
     ]))

;; ...

(defn <phone-page> [phone]
  [:div "TBD: detail view for " [:span (:id phone)]])
```

We'll change our `<top-cpnt>` to contain some 'branching' (a.k.a *routing*) logic over the navigational state to decide which page to display:

```clojure
(defn- find-phone-by-id [phones phone-id]
  (->> phones (filter #(= (:id %) phone-id)) first))

(defn <top-cpnt> []
  (let [{:keys [page params]} @navigational-state]
    [:div.container-fluid
     (case page
       :phones [<phones-list-page>]
       :phone (let [phone-id (:phone-id params)
                    phone (find-phone-by-id (:phones @state) phone-id)]
                [<phone-page> phone])
       [:div "This page does not exist"]
       )]))
```

As you can see, we've defined a little helper function to find the phone data from the phone id.

If you've got a REPL going, feel free to use it to change the value of `navigational-state` manually: 

```clojure
(in-ns 'reagent-phonecat.core)
(reset! navigational-state {:current-page :phone :params {:phone-id "motorola-xoom"}}) ;; go to phone page
(reset! navigational-state {:current-page :phones :params {}}) ;; ... and back again
```

Feeling the power of the REPL is always good for our spirits. Now that we know it works, we're ready for the second part.

## Syncing with the URL

Watching the URL of the current page for changes and parsing it is not fun, so we're going to use librairies for this.

We'll use the [bidi](https://github.com/juxt/bidi) library to convert the URL hash as a raw string to a data structure, and the other way round. Here's how it's done with bidi:

```clojure
;; we declare the routes with a tree-ish data structure which leaves identify our pages
(def routes 
  ["/phones" {"" :phones
              ["/" :phone-id] :phone}])

;; then we leverage bidi functions to match against this data structure
(defn url-to-nav [routes path]
  (let [{:keys [handler route-params]} (b/match-route routes path)]
    {:page handler :params route-params}))

(defn nav-to-url [routes {:keys [page params]}]
  (apply b/path-for routes page (->> params seq flatten)))

(comment ;; examples
  (url-to-nav routes "/phones")
  => {:page :phones :params nil}
  (nav-to-url routes {:page :phones})
  => "/phones" 
  
  (url-to-nav routes "/phones/motorola-xoom")
  => {:page :phone :params {:phone-id "motorola-xoom"}}
  (nav-to-url routes {:page :phone :params {:phone-id "motorola-xoom"}})
  => "/phones/motorola-xoom"
  )
```

This **bidi**rectional conversion to and from raw strings will allow us to programmatically navigate through our app in terms of data structures, which is quite useful.

Now we'll use the Google Closure library to watch and set the URL, thanks to its wrapper to HTML5 History API:

```clojure
(ns reagent-phonecat.core
  (:import [goog History])  
  (:require [reagent.core :as rg]
            [clojure.string :as str]
            [ajax.core :as ajx]
            [bidi.bidi :as b :include-macros true]
            [goog.events :as events]
            [goog.history.EventType :as EventType])
    )

;; [...]


(defonce h (History.))

(defn navigate-to! [routes nav]
  (.setToken h (nav-to-url routes nav)))

(defn hook-browser-navigation! "Listen to navigation events and updates the application state accordingly."
  [routes]
  (doto h
    (events/listen
      EventType/NAVIGATE
      (fn [event]
        (let [path (.-token event)
              {:keys [page params] :as nav} (url-to-nav routes path)]
          (if page
            (reset! navigational-state nav)
            (do
              (.warn js/console (str "No route matches token " path ", redirecting to /phones"))
              (navigate-to! routes {:page :phones}))
            ))
        ))
    (.setEnabled true)))

;; [...]

(defn init! []
  (load-phones! state)
  (hook-browser-navigation! routes)
  (mount-root))
```

Similarly to `state`, our `History` object must be defined using `defonce`.