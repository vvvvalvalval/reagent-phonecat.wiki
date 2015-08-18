Sometimes, it really only makes sense to have some state be local to a component, not global. We'll see how to make Reagent components which have local state, by adding a feature to the phone detail page: the ability to change the main picture.

### Stateful components in React and Reagents

Reagent wraps React, and in React all components can be stateful out of the box. In React, you make a stateful component by implementing some [lifecycle methods](https://facebook.github.io/react/docs/component-specs.html).

Reagent strives to make using React less tedious by hiding most of the lifecycle boilerplate from you. In Reagent, you make a stateful by writing not a rendering function, but a function returning a rendering function. The local state is simply locals of the outer function, over which the inner function closes. The general recipe is this:

```clojure 
(def my-stateful-component [x y]
  (let [local-state (r/atom ...)]
    (do-some-initialization-stuff-with local-state)
    (fn rendering-fn []
      [:div {:on-some-event #(manipulate! local-state)}
       [:div (content-using-value-of @local-state)]])))
```

You can find more examples of this on the [project page of Reagent](https://reagent-project.github.io/), and [here](https://github.com/Day8/re-frame/wiki/Creating-Reagent-Components#form-2--a-function-returning-a-function) as well.

### First try

Using the method described above, let's give some local state to our `phone-detail-cpnt`:

(defn phone-detail-cpnt [phone]
  (let [{:keys [images]} phone
        local-state (rg/atom {:main-image (first images)})]
    (fn [phone]
      (let [{:keys [images name description availability additionalFeatures]
             ;; ....
             } phone]
    [:div
     [:img.phone {:src (:main-image @local-state)}]
     [:h1 name]
     [:p description]

     [:ul.phone-thumbs
      (for [img images]
        [:li [:img {:src img :on-click #(swap! local-state assoc :main-image img)}]])]
     
     ;; ...
     ]))))

If you go to [some phone page](http://localhost:3000/#/phones/droid-2-global-by-motorola), you can click on the images and see how the main image changes.

Mission accomplished, you say? Not so fast! There's a subtle bug here. Try the following procedure:

1. go to the page of some phone, e.g [http://localhost:3000/#/phones/droid-2-global-by-motorola](http://localhost:3000/#/phones/droid-2-global-by-motorola)
2. then manually change the URL of your tab to that of another phone, e.g [http://localhost:3000/#/phones/droid-pro-by-motorola](http://localhost:3000/#/phones/droid-pro-by-motorola)

Notice anything? *The main picture does not change when you go from one page to the other.* In other words, the local state of the first page is still effective in the second page.