Let's keep improving our phones list by enabling our users to order the phones by some property. This is similar to what we did in the previous step, but we're going to do it differently, using another feature of Reagent: cursors.

First, we'll add an `:order-prop` property to our state atom:

    (def state "Reagent atom that holds our global application state." 
      (rg/atom {:phones hardcoded-phones-data
                :search ""
                :order-prop :name
                }))

However, when manipulating this `:order-prop` property, we won't interact with `state` directly, but with a *cursor* of `state`:

    (def order-prop-state (rg/cursor state [:order-prop]))

Reagent cursors are like a view of a small part of an atom; they have the same programming interface as atoms, but manipulating them will only affect the underlying atom on a limited scope. Thus,

    @order-prop-state
    ;; yields the same result as
    (get-in @state [:order-prop])

    (reset! order-prop-state :age)
    ;; is equivalent to 
    (swap! state assoc :order-prop :age)

What's nice when dealing with a cursor is that you don't have to know, or care, about the structure of the whole state atom, only the part that's of interest to you at the moment. This enables you to limit the responsibility of your components, and gives you the flexibility to change the structure of the state atom.
