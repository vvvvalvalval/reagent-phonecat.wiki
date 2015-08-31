In this step, we'll make the detailed phone page. This will be an occasion to practice templating and data-loading a little more.

(*Note*: I've merged in the Step 9 of the original tutorial, which introduced a dedicated AngularJS feature (filters) which functionality is trivial to obtain in Reagent since you have all the expressivity of ClojureScript to describe your views.)

## Fetching the phone detail data

Our HTTP server now serves phones detail data at `GET /phones/<phone-id>.json`, for instance:
```json
{
    "additionalFeatures": "Front Facing 1.3MP Camera", 
    "android": {
        "os": "Android 2.2", 
        "ui": "Dell Stage"
    }, 
    "availability": [
        "T-Mobile"
    ], 
    "battery": {
        "standbyTime": "", 
        "talkTime": "", 
        "type": "Lithium Ion (Li-Ion) (2780 mAH)"
    }, 
    "camera": {
        "features": [
            "Flash", 
            "Video"
        ], 
        "primary": "5.0 megapixels"
    }, 
    "connectivity": {
        "bluetooth": "Bluetooth 2.1", 
        "cell": "T-mobile HSPA+ @ 2100/1900/AWS/850 MHz", 
        "gps": true, 
        "infrared": false, 
        "wifi": "802.11 b/g"
    }, 
    "description": "Introducing Dell\u2122 Streak 7. Share photos, videos and movies together. It\u2019s small enough to carry around, big enough to gather around. Android\u2122 2.2-based tablet with over-the-air upgrade capability for future OS releases.  A vibrant 7-inch, multitouch display with full Adobe\u00ae Flash 10.1 pre-installed.  Includes a 1.3 MP front-facing camera for face-to-face chats on popular services such as Qik or Skype.  16 GB of internal storage, plus Wi-Fi, Bluetooth and built-in GPS keeps you in touch with the world around you.  Connect on your terms. Save with 2-year contract or flexibility with prepaid pay-as-you-go plans", 
    "display": {
        "screenResolution": "WVGA (800 x 480)", 
        "screenSize": "7.0 inches", 
        "touchScreen": true
    }, 
    "hardware": {
        "accelerometer": true, 
        "audioJack": "3.5mm", 
        "cpu": "nVidia Tegra T20", 
        "fmRadio": false, 
        "physicalKeyboard": false, 
        "usb": "USB 2.0"
    }, 
    "id": "dell-streak-7", 
    "images": [
        "img/phones/dell-streak-7.0.jpg", 
        "img/phones/dell-streak-7.1.jpg", 
        "img/phones/dell-streak-7.2.jpg", 
        "img/phones/dell-streak-7.3.jpg", 
        "img/phones/dell-streak-7.4.jpg"
    ], 
    "name": "Dell Streak 7", 
    "sizeAndWeight": {
        "dimensions": [
            "199.9 mm (w)", 
            "119.8 mm (h)", 
            "12.4 mm (d)"
        ], 
        "weight": "450.0 grams"
    }, 
    "storage": {
        "flash": "16000MB", 
        "ram": "512MB"
    }
}
```

So we know how to fetch the data, but where are we going to store it? In a classical AngularJS app, you would store it as view-local state, i.e in the controller. This would be equivalent of having local state in our `<phone-page>` component.

We *could* do that, but currently the general mindset of the Reagent community really advocates putting all the state in one place, and avoid local state, which is harder to keep in sync.

So instead, our global `state` atom is going to host a collection into which we'll store phone details whenever we need them. You should think of it as a local view of your database.

```clojure
(defonce state
  (rg/atom {:phones []
            :search ""
            :order-prop :name
            
            :phone-by-id {}
            
            :navigation {:page :phones ;; can be any one of #{:phones :phone}
                         :params {}}
            }))
```

Let's write the function to load the phone details, nothing new here:

```clojure
(defn load-phone-details! "Fetches the list of phones from the server and updates the state atom with it" 
  [state phone-id]
  (ajx/GET (str "/phones/" phone-id ".json")
           {:handler (fn [phone-data] (swap! state assoc-in [:phone-by-id phone-id] phone-data))
            :error-handler (fn [details] 
                             (.warn js/console (str "Failed to fetch phone data: " details)))
            :response-format :json, :keywords? true}))
```

When does this function get called? We could call it as a side-effect of our `<phone-page>` function, but this is far from ideal, since a rendering function may be called a lot of times. In the next step, we'll introduce *stateful components*, which notably lend themselves to have an initialisation phase. 

It is a possibility, but an interesting alternative is to simply watch page changes in the state and load the data accordingly. We'll just use `clojure.core/add-watch` on our navigational state:

```clojure
(defmulti load-page-data! (fn [page params] page))

(defn watch-nav-changes! []
  (add-watch navigational-state ::watch-nav-changes
             (fn [_ _ _ {:keys [page params]}] (load-page-data! page params))
             ))

(defmethod load-page-data! :phones 
  [_ _] (load-phones! state))

(defmethod load-page-data! :phone 
  [_ {:keys [phone-id]}] (load-phone-details! state phone-id))
```

We've used a multi method in order to dispatch on pages in an extensible way.

Now let's actually write the view for this phone page: 

```clojure
(declare ;; here we declare our components to define their in an order that feels natural.  
  <top-cpnt>
    <phones-list-page>
      ;; ...
    <phone-page>
      <phone-detail-cpnt>
        <phone-spec-cpnt>
        checkmark)

;; ...

(defn <phone-item> "An phone item component"
  [{:keys [name snippet id imageUrl] :as phone}]
  (let [phone-page-href (str "#/phones/" id)]
    [:li {:class "thumbnail"}
     [:a.thumb {:href phone-page-href} [:img {:src imageUrl}]]
     [:a {:href phone-page-href} name]
     [:p snippet]]))


(defn <phone-page> [phone-id]
  (let [phone-cursor (rg/cursor state [:phone-by-id phone-id])
        phone @phone-cursor]
    (cond 
      phone [<phone-detail-cpnt> phone] 
      :not-loaded-yet [:div])))

(defn <phone-detail-cpnt> [phone]
  (let [{:keys [images name description availability additionalFeatures]
         {:keys [ram flash]} :storage
         {:keys [type talkTime standbyTime]} :battery
         {:keys [cell wifi bluetooth infrared gps]} :connectivity
         {:keys [os ui]} :android
         {:keys [dimensions weight]} :sizeAndWeight
         {:keys [screenSize screenResolution touchScreen]} :display
         {:keys [cpu usb audioJack fmRadio accelerometer]} :hardware
         {:keys [primary features]} :camera
         } phone]
    [:div
     [:img.phone {:src (first images)}]
     [:h1 name]
     [:p description]

     [:ul.phone-thumbs
      (for [img images]
        ^{:key img} [:li [:img {:src img}]])]
     
     [:ul.specs
      [<phone-spec-cpnt> "Availability and Networks" [(cons "Availability" availability)]]
      [<phone-spec-cpnt> "Battery" [["Type" type] ["Talk Time" talkTime] ["Standby time (max)" standbyTime]]]
      [<phone-spec-cpnt> "Storage and Memory" [["RAM" ram] ["Internal Storage" flash]]]
      [<phone-spec-cpnt> "Connectivity" [["Network Support" cell] ["WiFi" wifi] ["Bluetooth" bluetooth] ["Infrared" (checkmark infrared)] ["GPS" (checkmark gps)]]]
      [<phone-spec-cpnt> "Android" [["OS Version" os] ["UI" ui]]]
      [<phone-spec-cpnt> "Size and Weight" [(cons "Dimensions" dimensions) ["Weight" weight]]]
      [<phone-spec-cpnt> "Display" [["Screen size" screenSize] ["Screen resolution" screenResolution] ["Touch screen" (checkmark touchScreen)]]]
      [<phone-spec-cpnt> "Hardware" [["CPU" cpu] ["USB" usb] ["Audio / headphone jack" audioJack] ["FM Radio" (checkmark fmRadio)] ["Accelerometer" (checkmark accelerometer)]]]
      [<phone-spec-cpnt> "Camera" [["Primary" primary] ["Features" (str/join ", " features)]]]
      [:li
       [:span "Additional Features"]
       [:dd additionalFeatures]]
      ]
     ]))

(defn <phone-spec-cpnt> [title kvs]
  [:li
   [:span title]
   [:dl (->> kvs (mapcat (fn [[t & ds]]
                           [^{:key t} [:dt t] (for [d ds] ^{:key d} [:dd d])]
                           )))]])

(defn checkmark [input] (if input \u2713 \u2718))
```

Here we have a `<phone-detail-cpnt>` component that accepts a phone data structure and returns the view for it, wrapped by a `<phone-page>` component that controls whether the phone has yet been loaded. `<phone-spec-component>` helps us keep the code concise by factoring out some of the DOM.