We'll make our highly-functional app more friendly by adding images, links and CSS styling.

Most of the changes are on the `phone-item` component:

```clojure
(defn phone-item "An phone item component"
  [{:keys [name snippet id imageUrl] :as phone}]
  (let [phone-page-href (str "#/phones/" id)]
    [:li {:class "thumbnail"}
     [:a.thumb {:href phone-page-href} [:img {:src imageUrl}]]
     [:a {:href phone-page-href} name]
     [:p snippet]]))
```

- As we've already seen, Reagent lets us declare HTML attributes as plain Clojure maps
- There is also a shorthand notation for CSS classes and ids, e.g `[:div#my-id.my-class]`
- The link of the phone points to a page that does not exist yet.
