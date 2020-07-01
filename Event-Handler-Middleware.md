While the message pump provided by discljord is far from mandatory, and the signature of event handlers is also not required to match exactly that documented in the message pump, discljord does provide additional support for event handlers in this style in the form of middleware, which allows users to wrap event handlers with common behavior.

Middleware consist of functions similar to the following:
```clojure
(fn [handler]
  (fn [event-type event-data & more]
    (apply handler event-type event-data more)))
```

Each middleware is permitted to call the handler zero or more times, and with any event types or event data desired. This can allow filtering, additional processing of the data, or even emitting events besides those from discord.

Discljord includes a few middlewares by default, including ones to concatenate multiple handlers together into one, to filter out some events, to map a function over the data in events, to filter out messages sent by bots, and to apply transducers to the stream of events, but more middleware can be written in your application to tend to your bot's particular requirements.

Notable is that middleware compose quite nicely with the dispatch handler provided in `discljord.events/dispatch-handlers`. For example, the following might be an example handlers data structure in a bot with a normal command structure.

```clojure
(alias 'mdw 'discljord.events.middleware)
(alias 'e 'discljord.events)

(def command-middleware (comp
                          (mdw/filter has-guild-prefix)
                          (mdw/map strip-guild-prefix)))

(def handlers
  {:message-create [(command-middleware handle-command)
                    ((mdw/filter (complement has-guild-prefix))
                     process-non-command-message)]
   :message-reaction-create [handle-reaction]})

;; ...
;; in the bot start code
;; ...
(e/message-pump! events-ch (mdw/ignore-bot-messages (partial e/dispatch-handlers #'handlers)))
```

The benefit of this style of handling is that command parsing and processing can be separated out from detecting if a command was sent (which is usually done via the prefix handling).